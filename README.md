# Library Management API

A REST API for a lending library, written in Go with PostgreSQL: authors, books, members, loans and reporting, with JWT authentication and role-based access control.

Built on the standard library (`net/http`) and `pgx/v5`, with the data model doing much of the enforcing — a book cannot have two open loans, a due date cannot precede its loan date, and a loan cannot be returned before it was taken out.

## Roles

| Role | Can do |
| --- | --- |
| `member` | Borrow books, view their own loans |
| `librarian` | Manage the catalogue and loans, run reports |
| `admin` | Everything, including member management |

Role checks are applied per route through `middleware.Protect(handler, roles...)`, so a new endpoint has to state who may reach it.

## Endpoints

| Method | Path | Access |
| --- | --- | --- |
| GET | `/health` | public |
| POST | `/auth/register` | public (always creates a `member`) |
| POST | `/auth/login` | public |
| GET | `/auth/me` | authenticated |
| POST | `/authors` | admin, librarian |
| GET | `/authors`, `/authors/{id}`, `/authors/{id}/books` | authenticated |
| POST | `/books` | admin, librarian |
| GET | `/books`, `/books/{id}` | authenticated |
| GET | `/books/{id}/borrowers` | admin, librarian |
| POST | `/members` | admin, librarian |
| GET | `/members`, `/members/{id}/loans` | admin, librarian |
| POST | `/loans` | member |
| GET | `/loans`, `/loans/{id}` | admin, librarian |
| PATCH | `/loans/{id}` | admin, librarian (marks a loan returned) |
| GET | `/reports/top-authors` | admin, librarian |
| GET | `/reports/authors-with-more-than` | admin, librarian |
| GET | `/reports/books-never-borrowed` | admin, librarian |

## Data model

Six tables: `authors`, `books`, `book_authors` (many-to-many join), `members`, `loans` and `users`.

Loans carry most of the invariants:

```sql
CONSTRAINT chk_loans_due_date CHECK (due_date > loan_date),
CONSTRAINT chk_loans_return_date CHECK (return_date IS NULL OR return_date >= loan_date)
```

and this partial unique index guarantees that a single book cannot be on loan to two people at once:

```sql
CREATE UNIQUE INDEX idx_one_active_per_book ON loans(book_id) WHERE return_date IS NULL;
```

Foreign keys use `ON DELETE RESTRICT` for loans, so a book or member with borrowing history cannot be deleted out from under the records. Partial indexes on open loans keep overdue and active-loan lookups cheap as the table grows.

## Authentication

`POST /auth/register` hardcodes `role = 'member'` and rejects any body that tries to supply a role of its own. Staff accounts cannot be self-registered: they are provisioned out of band by generating a bcrypt hash and inserting the row directly.

```bash
go run ./cmd/hashpw 'your-password'   # prints a bcrypt hash to insert into users
```

Tokens are stateless and signed with `HS256` using `JWT_SECRET`, with a 24-hour lifetime. Claims carry `UserID`, `MemberID` (nullable), `Role`, `iat` and `exp`. There is no session store and no refresh-token table, so a 24-hour window was chosen to balance not logging staff out mid-shift against the inability to revoke a token early.

The `users` and `members` tables are linked rather than merged: `members.user_id` is a nullable unique reference, so a person can exist as a library member before or without holding login credentials. Registration inserts both rows in one transaction, and `GetUserByEmail` / `GetUserByID` `LEFT JOIN` the member row so `MemberID` is populated on login.

## Running it

Requires Go 1.26+ and PostgreSQL.

```bash
git clone https://github.com/rambey-coder/library_api.git
cd library_api
```

Create a `.env` file:

```env
DB_URL=postgres://user:password@localhost:5432/library_api?sslmode=disable
JWT_SECRET=your-signing-secret
```

Apply the migrations in order (plain SQL, no migration tool):

```bash
for f in internal/migration/*.up.sql; do psql "$DB_URL" -f "$f"; done
```

Run it:

```bash
go run .
# or, with live reload via air
air
```

The server listens on `:8082`. Requests pass through `Recover(RequestID(Logging(Timeout(5s)(mux))))`, and error responses include a request ID for tracing.

## Tests

```bash
go test -race -count=1 ./...
```

The suite covers validation, the auth middleware, the service layer, and repository integration tests that run against a real PostgreSQL instance (set `TEST_DB_URL` to a disposable database).

## Layout

```
main.go                     wiring, routes, middleware chain
cmd/hashpw/                 bcrypt hash generator for staff accounts
cmd/scratch/                scratch space
internal/apperror/          typed errors and HTTP mapping
internal/db/                pgx pool
internal/handler/           request parsing and responses
internal/middleware/        auth, role gate, request ID, logging, timeout, recover
internal/migration/         SQL migrations, up and down
internal/model/             domain types, claims, request/response shapes
internal/repository/        SQL and transactions
internal/service/           business rules
internal/validation/        request validation
```

## Known limitations

Members created by staff through `POST /members` get a `members` row but no `users` credentials row, so they cannot log in until that is addressed. The two options are to drop `POST /members` in favour of self-registration, or to have it create a `users` row with a generated temporary password inside the same transaction. This is documented in `NOTES.md` rather than half-implemented.
