# odoox

A JSON-RPC client for talking to Odoo from EZ.

```ez
use "odoox"

client = Odoo()
client.url = "https://mycompany.odoo.com"
client.db = "mycompany"
client.email = "admin@mycompany.com"
client.pass = "secret"            # or an Odoo API key

session = client.login()

rows = session.read("res.partner", ["name", "email"])
    .condition("id=87429")
    .OR("id=8129")
    .limit(10)
    .exec()
```

## Install

```
ez install odoox
```

Depends on `httpx`. Windows only, same as `httpx` — it goes through WinHTTP.

## Why `/jsonrpc` and not the web session

Odoo also exposes a browser-facing session API (`/web/session/authenticate`,
cookie-based). odoox's default is the classic `/jsonrpc` endpoint instead:
`login` on the `common` service returns a `uid`, and every later call
carries `db, uid, pass` on the `object` service's `execute_kw`. No cookie
jar, no session expiring mid-script — the same approach `odoorpc` and
Odoo's own XML-RPC examples use. Transport is `httpx`, so you get real
status codes and real errors instead of a silently-200 response.

If your host blocks `/jsonrpc`, [`client.loginWeb()`](#web-session-login) uses
the cookie-based API instead.

> **Odoo versions.** `/jsonrpc` and XML-RPC are Odoo's classic external API.
> Newer Odoo releases are moving external access to a different endpoint, so
> check the external-API page of the Odoo documentation for the version you
> run. odoox targets the classic API.

## Login

```ez
client = Odoo()
client.url = "https://mycompany.odoo.com"
client.db = "mycompany"
client.email = "admin@mycompany.com"
client.pass = "secret"

session = client.login()   # throws AuthenticationError if the credentials are wrong
```

`client.url` must be set before `login()`, and `db`/`email`/`pass` must
all be set — otherwise `login()` throws before touching the network
(`OdooxError` for a missing/invalid url, `AuthenticationError` for missing
credentials). A trailing slash on `url` is stripped automatically. If Odoo
itself rejects the credentials (`login` returns `false`), you get
`AuthenticationError` naming the email and database, so you're not left
guessing which of url/db/email/pass was wrong.

**API keys.** Accounts with two-factor authentication can't log in with a
password over the external API. Create an API key in Odoo (user preferences →
Account Security) and put the key in `client.pass`.

**https.** The password travels in every request body, so a plain `http://`
url is refused unless the host is `localhost` / `127.0.0.1`. For a trusted
network (a LAN test server), opt in:

```ez
client.allowInsecure()
```

`client.isLoggedIn()` tells you whether there is a usable login.

```ez
client.version()   # { "server_version": "17.0", ... } -- needs no login
```

### Logout

```ez
session.logout()
```

Drops the `uid`, `pass` and web cookie this session's client was holding, so
they don't keep sitting in memory once you're done. For a web session it also
asks Odoo to destroy the session (best effort — it never throws). Because the
credentials live on the `Odoo()` client, this ends the login for **every**
session built from that client. Any further call fails with
`AuthenticationError` until `login()` runs again.

### Web-session login

```ez
session = client.loginWeb()
```

Authenticates through `/web/session/authenticate` and keeps the `session_id`
cookie. Later calls go to `/web/dataset/call_kw/<model>/<method>` with that
cookie, and the password is not sent again. Everything else — queries,
retries, errors — works the same. Calling `login()` afterwards switches back
to `/jsonrpc` and discards the cookie.

### Timeout, retries and backoff

```ez
client.withTimeout(60000)   # override the default 30s request timeout (ms)
client.withRetries(3)       # retry read-only calls up to 3 times
client.withBackoff(500)     # wait 500ms, then 1000ms, then 1500ms between tries
```

All three are chainable, validate their argument, and can be set before or
after `login()` — they live on the `Odoo` client and apply to every call made
through any `Session` it produces. The backoff defaults to 200ms; `0` retries
immediately.

**What is retried.** Only *read-only* methods: `read`, `search`, `search_read`,
`search_count`, `fields_get`, `name_search`, `name_get`, `default_get`,
`onchange`, `read_group`, `exists`, plus `login` and `version`. Only for failures
a replay could fix:

| failure | retried |
|---|---|
| `ServerError` (Postgres down, deadlock, wrong db) | yes |
| connection refused, DNS failure, timeout (`TransportError`) | yes |
| HTTP 5xx / 429 (`HttpError`) | yes |
| HTTP 4xx, a non-JSON-RPC answer (`ProtocolError`) | no |
| `AccessDeniedError`, `ValidationError`, `ModelNotFoundError`, any other `RpcError` | no — Odoo answered, your call was wrong |

`create`, `write`, `unlink`, `copy` and anything routed through
`session.call(...)` are **never** retried, `withRetries(...)` or not: if a
`create` gets a transport failure after Odoo has already committed the row but
before the response makes it back, there's no way to tell that apart from
"never reached the server" — and replaying it would duplicate the record.
Handle retrying a mutating call yourself, with your own idempotency check.

## Reading

```ez
session.read("res.partner")                          # all fields
session.read("res.partner", ["name", "email"])        # only these fields
session.read("res.partner", nil)                      # same as no field list — explicit
```

`.read()` returns a `ReadQuery` and runs Odoo's `search_read` (`searchRead()` is
the same call under a clearer name). Nothing hits the network until `.exec()`.

```ez
rows = session.read("res.partner", ["name", "email"])
    .condition("id=87429")
    .OR("id=8129")
    .limit(10)
    .offset(0)
    .orderBy("name asc")
    .exec()

one = session.read("res.partner").condition("email='a@b.com'").first()
n   = session.read("res.partner").condition("active=true").count()
```

`ReadQuery` chain methods:

| method | does |
|---|---|
| `.condition(expr)` | AND another condition onto the domain |
| `.OR(expr)` | OR another condition onto the domain |
| `.limit(n)` | cap the number of rows (`n` must be a whole number ≥ 1) |
| `.noLimit()` | opt out of the default cap below — an intentionally unbounded query |
| `.offset(n)` | skip the first `n` rows |
| `.orderBy(spec)` | e.g. `"name asc"` |
| `.withContext(ctx)` | merge extra context into this query only |
| `.includeArchived()` | shorthand for `.withContext({ "active_test": false })` |
| `.exec()` | run the query, returns a list of row maps |
| `.first()` | the first row map or `nil`; does not change the query |
| `.count()` | how many rows match, via `search_count` (no row data fetched) |
| `.all(batchSize=500)` | page through every matching row automatically |

Any `.exec()` without an explicit `.limit(...)` or `.noLimit()` is capped
at 1000 rows — a query against a big table won't silently try to pull
every row over the wire just because you forgot a limit.

```ez
allActive = session.read("res.partner").condition("active=true").all()
allActive = session.read("res.partner").all(200)   # custom batch size, default 500
```

`.all()` pages through `search_read` in batches. It ignores `.limit()`, starts
at `.offset()`, and orders by `.orderBy()` — or by `id` when none is set, so a
table that changes between pages can't reshuffle rows across batches. A batch
size that is not a whole number ≥ 1 throws `OdooxError`. The query itself is not
modified, so it can be reused.

### Conditions

`.condition("field=value")` parses into an Odoo domain triple —
`"id=87429"` becomes `["id", "=", 87429]`.

| operator | means |
|---|---|
| `=` | equals |
| `!=`, `<>` | not equals |
| `>`, `>=`, `<`, `<=` | comparison |
| `=?` | equals, unless the value is unset |
| `in`, `not in` | membership against a list |
| `like`, `ilike`, `not like`, `not ilike` | pattern match (`ilike` case-insensitive) |
| `=like`, `=ilike` | exact-pattern variants |
| `child_of`, `parent_of` | hierarchy lookups |

```ez
session.read("res.partner").condition("id in [87429, 8129, 12]").exec()
session.read("res.partner").condition("name not in ['Acme', 'Beta']").exec()
session.read("res.partner").condition("name ilike 'acme%'").exec()
```

The text is scanned left to right and the **first** operator wins, so an operator
word inside the value is just text: `name='Cash in hand'` is
`["name", "=", "Cash in hand"]`. Word operators only match as whole,
space-separated words (case-insensitive), so a field like `average_in_stock` is
never mistaken for `in`.

Values are auto-typed: `87429` → int, `12.5` → float, `'Bob'` or `"Bob"` →
string (quotes stripped), `true` / `false` / `nil` → themselves, anything
else (including `1.2.3`) is left as a string. For `in` / `not in` /
`child_of` / `parent_of`, the value is parsed as a list — `[1, 2, 3]`,
`('a', 'b')`, or a bare `1, 2, 3` all work, and a single bare value with no
brackets becomes a one-item list. A condition with no field, no operator or no
value throws `ConditionError` (use `''` for an empty string).

#### Structured conditions — for any value you didn't write yourself

Parsing a string is fine for literals in your own code. For a value that comes
from a user or a file, pass the pieces separately; the value is **never
parsed**, so any text is safe:

```ez
session.read("res.partner").condition("name", "ilike", userInput).exec()
session.read("res.partner").condition("id", "in", [1, 2, 3]).exec()
session.read("res.partner").condition(["state", "!=", "done"]).exec()   # ready-made triple
```

An unknown operator, or a triple that isn't `[field, operator, value]`, throws
`ConditionError`. All three spellings work on `.condition(...)` and `.OR(...)`
of every query type; `session.search` and `session.count` take the string or
ready-made-triple form.

#### AND / OR

`.condition(...)` combines with whatever's already there using **AND**.
`.OR(...)` combines using **OR** — so `.condition(a).OR(b)` means
`a OR b`, and `.condition(a).condition(b).OR(c)` means `(a AND b) OR c`:

```ez
vips = session.read("res.partner")
    .condition("country_id=233")
    .condition("active=true")
    .OR("vip=true")
    .exec()
```

Chains read left to right: `.condition(a).OR(b).condition(c)` is
`(a OR b) AND c`. This mirrors how Odoo domains actually evaluate (prefix
notation, implicit AND between leftover terms).

The same `.condition(...)` / `.OR(...)` chaining is available on
`ReadQuery`, `WriteQuery`, `DeleteQuery`, and `CountQuery`.

## Context

Odoo's `context` dict (`lang`, `tz`, `active_test`, `allowed_company_ids`,
...) can be set at two levels:

```ez
# session-wide: applies to every call made through this session
session.withContext({ "lang": "en_US" })

# per-query: merged over the session's default, wins on key conflicts
archived = session.read("res.partner")
    .withContext({ "active_test": false })
    .condition("id=87429")
    .exec()

# shorthand for the common case of including archived (active=false) rows
archived = session.read("res.partner").includeArchived().condition("id=87429").exec()
```

`WriteQuery`, `DeleteQuery`, and `CountQuery` all have `.withContext(...)`
/ `.includeArchived()` too — the context applies everywhere that query
touches the network, so a condition can match archived rows too.

## Writing

```ez
session.write("res.partner")
    .value("name", "Updated Name")
    .value("email", "new@b.com")
    .condition("id=87429")
    .exec()
```

Odoo's `write` takes record ids, not a domain, so `.condition(...)` here
runs a `search()` first and then `write()`s whatever matched — two RPC
calls under one chain. If you already have ids, skip the search:

```ez
session.write("res.partner").value("name", "x").ids([87429, 8129]).exec()
```

`WriteQuery` chain methods:

| method | does |
|---|---|
| `.value(field, val)` | set a field to write; call as many times as needed |
| `.condition(expr)` | AND a condition onto the search domain |
| `.OR(expr)` | OR a condition onto the search domain |
| `.ids([...])` | write directly to known ids (a bare id works too), skipping the search |
| `.maxRows(n)` | safety rail — see below |
| `.withContext(ctx)` | context for both the search and the write |
| `.includeArchived()` | shorthand for `.withContext({ "active_test": false })` |
| `.exec()` | run it — returns `false` if nothing matched, else the write result |

`.exec()` throws `OdooxError` if called with no `.value(...)` at all, and
throws if called with neither `.condition(...)` nor `.ids(...)` — a write
with no target would otherwise silently hit every row.

### `maxRows` — a guard on bulk changes

A condition is resolved *before* the change, and `id>0` matches everything. Put a
ceiling on what a write or delete may touch:

```ez
session.write("res.partner").value("active", false).condition("country_id=233").maxRows(50).exec()
```

If more than 50 records match, `TooManyRowsError` is thrown — carrying
`.count` and `.limit` — and **nothing is written**.

## Creating

```ez
newId = session.create("res.partner", { "name": "New Co" })      # -> new id
session.create("res.partner", { "name": "New Co" }, { "lang": "fr_FR" })  # with context
```

`create()` also accepts a list of maps for a batch insert in one RPC call,
same as Odoo's own `create()` does:

```ez
ids = session.create("res.partner", [{ "name": "A" }, { "name": "B" }])   # -> [idA, idB]
```

Anything other than a map or a non-empty list of maps throws `OdooxError`.

## Deleting

```ez
session.unlink("res.partner", [87429])                            # -> true
session.unlink("res.partner", 87429)                              # a bare id is fine
session.unlink("res.partner", [87429], { "lang": "fr_FR" })        # with context
```

For deleting by condition instead of known ids, `session.delete(modelName)`
returns a `DeleteQuery` — mirrors `write()`: resolves the domain with a
`search()` first, then `unlink()`s whatever matched.

```ez
session.delete("res.partner").condition("active=false").exec()
session.delete("res.partner").condition("country_id=233").OR("vip=false").maxRows(100).exec()

# already have ids? skip the search
session.delete("res.partner").ids([87429, 8129]).exec()
```

`DeleteQuery` chain methods: `.condition(expr)`, `.OR(expr)`, `.ids([...])`,
`.maxRows(n)`, `.withContext(ctx)`, `.includeArchived()` and `.exec()` — returns
`false` if nothing matched, else the unlink result.

`.exec()` throws `OdooxError` if called with neither `.condition(...)` nor
`.ids(...)` — a delete with no target would otherwise silently wipe every
row.

## Raw search

```ez
session.search("res.partner", "country_id=233")   # -> [id, id, ...]
session.search("res.partner")                      # -> every id, up to the default limit
session.search("res.partner", nil, nil, 500, 100)   # limit, offset
session.search("res.partner", "active=true", nil, nil, 0, "name asc")   # + order
```

`session.search(modelName, conditionExpr=nil, context=nil, limit=nil,
offset=0, order=nil)` — ids only, no row data. Bounded by the same default limit
as `ReadQuery` unless you pass an explicit one.

## Counting

```ez
session.count("res.partner")                # -> total rows
session.count("res.partner", "active=true") # -> filtered count, single condition
```

For a compound domain use `session.countQuery(modelName)` (or
`.read(...).count()`), which chains `.condition(...)` / `.OR(...)` and calls
`search_count` — it never fetches row data.

```ez
session.countQuery("res.partner")
    .condition("active=true")
    .OR("country_id=233")
    .exec()
```

## Inspecting a model

```ez
fields = session.inspect("res.partner")
# { "name": { "type": "char", "string": "Name", "required": true, ... }, ... }

fields = session.inspect("res.partner", ["type", "string"])   # fewer attributes
```

Wraps `fields_get`. With no attribute list, defaults to
`["string", "type", "required", "readonly", "relation", "help", "selection"]`.

## Other lookups

```ez
session.nameSearch("res.partner", "acme")
# -> [[id, displayName], ...], same shape Odoo's own name_search returns
session.nameSearch("res.partner", "acme", [["active", "=", true]], "ilike", 20)
# term, extra domain args, operator, limit

session.copy("res.partner", 87429)                       # duplicate as-is -> new id
session.copy("res.partner", 87429, { "name": "Copy" })   # duplicate with overrides

session.defaultGet("res.partner", ["name", "country_id"])
# -> the default values Odoo would prefill on a new record's form
```

## Onchange

```ez
session.onchange("res.partner", { "name": "Acme" }, "name", { "name": "1" })
```

Wraps Odoo's `onchange` RPC: given a partial values map and the field
that just changed, returns `{ "value": {...}, "warning": {...} }` the way
a form view would react to that edit. `ids` defaults to `[]` (a new,
unsaved record) — pass existing ids as a fifth argument to onchange
against a real record instead.

## Attachments and binary fields

```ez
attId = session.uploadAttachment("invoice.pdf", base64Data)
attId = session.uploadAttachment("invoice.pdf", base64Data, "account.move", 42, "application/pdf")
# -> new ir.attachment id

data = session.readBinary("ir.attachment", attId, "datas")   # -> base64 string or nil
```

`uploadAttachment` wraps `create("ir.attachment", ...)`. odoox doesn't
encode the file for you — `base64Data` must already be base64-encoded
before you pass it in. `readBinary` is a small convenience for pulling a
single binary field; it works on any model with a binary field.

## Generic passthrough

For anything that isn't plain CRUD — workflow buttons, `action_*` methods,
`message_post`, custom model methods:

```ez
session.call("res.partner", "action_archive", [[87429]])
session.call("sale.order", "action_confirm", [[12]], { "context": { "lang": "fr_FR" } })
```

Passthrough calls are never auto-retried — see
[Timeout, retries and backoff](#timeout-retries-and-backoff).

## `res.users` group management

`groups_id` is a many2many, so a plain `write()` would replace the
*entire* list. These helpers use Odoo's x2many link/unlink commands
instead, so adding or removing a group never disturbs the groups already
there. `userId` defaults to the currently logged-in user when omitted.

```ez
session.addGroup(80)                 # add group 80 to the current user
session.addGroup([80, 12])           # add several at once
session.addGroup(80, 47)             # add group 80 to user id 47

session.removeGroup(80)              # remove group 80, keep the rest
session.removeGroup([80, 12], 47)    # remove several from user id 47

session.setGroups([80, 12])          # *replace* the entire group list

session.getGroups()                  # -> [80, 12, 1, ...] raw ids
session.getGroups(47)                # -> raw ids for user id 47

session.getGroupDetails()            # -> [{ id, name, category_id }, ...]
session.getGroupDetails(47, ["name"]) # fewer fields
```

`groupIds` can be passed bare (`80`), as a numeric string (`"80"`), or as a
list (`[80, 12]`). Anything else throws `OdooxError`.

## Errors

Every failure is a typed exception under `OdooxError`, so you catch what
you actually expect instead of parsing message text:

```ez
use "odoox/errors.ez"

try {
    session.read("res.user").exec()
}
catch (AuthenticationError e) { out "log in again: " + e.message }
catch (AccessDeniedError e)   { out "not allowed: " + e.message }
catch (ModelNotFoundError e)  { out "no such model: " + e.message }
catch (RecordNotFoundError e) { out "that record is gone: " + e.message }
catch (ValidationError e)     { out "rejected: " + e.message }
catch (ServerError e)         { out "Odoo's database is unhappy: " + e.message }
catch (RpcError e)            { out e.where() + " failed: " + e.message }
catch (HttpError e)           { out "HTTP " + str(e.status) + " from " + e.url }
catch (TransportError e)      { out "could not reach Odoo: " + e.message }
catch (OdooxError e)          { out "odoox misuse: " + e.message }
```

```
OdooxError
├─ AuthenticationError     bad/missing credentials, not logged in, expired session
├─ ConditionError          a condition odoox cannot parse  (.expression)
├─ TooManyRowsError        a write/delete exceeded maxRows (.count, .limit)
├─ TransportError          no usable answer  (.url, .cause, .retryable)
│  ├─ HttpError            non-2xx status    (.status, .body)
│  └─ ProtocolError        2xx but not JSON-RPC -- usually a wrong URL (.body)
└─ RpcError                Odoo answered with an error
   ├─ AccessDeniedError
   ├─ ModelNotFoundError
   ├─ RecordNotFoundError
   ├─ ValidationError
   └─ ServerError
```

Every subclass extends the one above it, so `catch (RpcError e)` also catches
`AccessDeniedError`, `ModelNotFoundError`, `RecordNotFoundError`,
`ValidationError` and `ServerError`; `catch (TransportError e)` also catches
`HttpError` and `ProtocolError`; and `catch (OdooxError e)` catches everything
odoox throws.

| type | when |
|---|---|
| `AuthenticationError` | `login()` — missing config or rejected credentials; a call after `logout()` or before `login()`; Odoo reporting an expired session |
| `ConditionError` | an empty condition, or one with no field, operator or value; an unknown operator in the structured form |
| `TooManyRowsError` | `maxRows(n)` would have been exceeded; nothing was changed |
| `TransportError` | connection refused, DNS failure, TLS, timeout — the request never produced an answer. `.cause` is the underlying exception |
| `HttpError` | a non-2xx status with no JSON-RPC error in the body. 5xx and 429 are `retryable` |
| `ProtocolError` | a 2xx answer that is not JSON-RPC (an HTML login page, a wrong URL), or a body with neither `result` nor `error`; or a web login that returned no cookie |
| `ServerError` | Postgres / connection-layer failure — wrong `db` name, database down, deadlock, cancelled query. Retried for read-only calls |
| `AccessDeniedError` | `odoo.exceptions.AccessError`, or a message starting "Access Denied" |
| `ModelNotFoundError` | "Object X doesn't exist" — wrong model name, e.g. `res.user` instead of `res.users` |
| `RecordNotFoundError` | `odoo.exceptions.MissingError` — the record id was deleted or never existed |
| `ValidationError` | `ValidationError` / `UserError`, or a database constraint (unique, not-null, foreign key) |
| `RpcError` | anything else `execute_kw` returned as an error |
| `OdooxError` | misuse of the library itself — a wrong argument type, `write()` with no `.value(...)`, and so on. The message names the call and the bad value |

Every `RpcError` carries `.service`, `.method`, `.modelName`, `.code`,
`.odooException` (Odoo's Python exception class, when it sent one) and `.debug`
(Odoo's server-side traceback, when it sent one — good for a bug report, not for
an end user). `.where()` returns `"res.partner.execute_kw"`.

Classification reads Odoo's `error.data.name` (the Python exception's class
path) when present, and falls back to matching the message text Odoo
itself uses ("Access Denied", "doesn't exist", `database "name" ... does
not exist`) when it isn't. A response odoox doesn't recognize still throws — as
a plain `RpcError` rather than something more specific — so nothing is silently
swallowed. A database `IntegrityError` is a `ValidationError`, not a
`ServerError`: your data was wrong, and replaying it won't help.

## Testing without a live Odoo

`session.odoo.http` is a plain `httpx` `Http` client, so swap its
transport for a fake one the same way you would for any `httpx` consumer:

```ez
client.http = client.http.useTransport(fn(request) {
    give { "ok": true, "status": 200, "headers": "", "body": myFakeJsonRpcResponse }
})
```

The request map carries `path` (`/jsonrpc`, or `/web/dataset/call_kw/...` in web
mode), `headers` and `body` (JSON text). `test.ez` is a full example — 170+
checks covering parsing, retries, every error class, paging, the `maxRows` guard
and web mode — and never touches the network:

```
ez test.ez
```

## Changelog

### 0.2.0
**Fixed**
- `withRetries()` did nothing for the default `/jsonrpc` mode: the retry gate
  checked the RPC method (`execute_kw`) instead of the Odoo method, so no call
  was ever retried. Read-only calls are now retried as documented.
- Retries also fired for `AccessDeniedError`, `ValidationError` and other errors
  that a replay can't fix. Only `ServerError` and retryable transport failures
  are retried now, with a backoff between attempts.
- The condition parser took the first operator in a fixed list order, not the
  leftmost one, so `name='Cash in hand'` and `note='I like it'` were misparsed.
- `.all(0)` looped forever; `.all()` and `.first()` permanently changed the
  query; `.all()` copied the whole result on every page.
- `login()` after `loginWeb()` kept using the stale cookie; `logout()` left the
  cookie in place.
- A database `IntegrityError` was classified as a (retryable) `ServerError`.
- The test suite was out of date and aborted on its first line.

**Added**
- Structured conditions: `.condition(field, op, value)` and `.condition([f, op, v])`.
- `.maxRows(n)` on `write()`/`delete()`; `ReadQuery.count()`; `searchRead()`;
  `client.version()`, `client.isLoggedIn()`, `client.withBackoff(ms)`.
- Operators `<>` and `=?`; case-insensitive operator words.
- New exceptions: `TransportError`, `HttpError`, `ProtocolError`,
  `ConditionError`, `TooManyRowsError`, `RecordNotFoundError`. `RpcError` now
  carries `.modelName`, `.code` and `.debug`.
- Argument validation on every public call, with errors that name the call and
  the bad value.
- Web-session mode is documented and tested.

**Changed (may break)**
- Network failures are now `TransportError` / `HttpError` / `ProtocolError`
  (all `OdooxError`s), not a bare `httpx` exception.
- A plain `http://` url is refused unless the host is localhost; call
  `client.allowInsecure()` to opt in.
- A call made while logged out throws `AuthenticationError` before any request.
- `.limit(0)` and negative offsets now throw instead of being sent to Odoo.
- A condition with no value (`"name="`) throws `ConditionError`.
- The unused `csv` dependency was dropped.

## License

MIT
