# odoox

A JSON-RPC client for talking to Odoo from EZ.

```ez
use "odoox"

client = Odoo()
client.url = "https://mycompany.odoo.com"
client.db = "mycompany"
client.email = "admin@mycompany.com"
client.pass = "secret"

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
cookie-based). odoox talks to the classic `/jsonrpc` endpoint instead:
`login` on the `common` service returns a `uid`, and every later call
carries `db, uid, pass` on the `object` service's `execute_kw`. No cookie
jar, no session expiring mid-script — the same approach `odoorpc` and
Odoo's own XML-RPC examples use. Transport is `httpx`, so you get real
status codes and real errors instead of a silently-200 response.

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
all be set — otherwise `login()` throws `OdooxError` before touching the
network. A trailing slash on `url` is stripped automatically. If Odoo
itself rejects the credentials (`login` returns `false`), you get
`AuthenticationError` naming the email and database, so you're not left
guessing which of url/db/email/pass was wrong.

```ez
session.logout()
```

Drops the `uid` and `pass` this session's client was holding, so they
don't keep sitting in memory once you're done. Any further call through
this session (or any other session sharing the same `Odoo()` client)
fails until `login()` runs again.

### Timeout and retries

```ez
client.withTimeout(60000)   # override the default 30s request timeout (ms)
client.withRetries(3)       # retry up to 3 times on infra-layer failures
```

Both are chainable and can be set before or after `login()` — they live
on the `Odoo` client and apply to every call made through any `Session`
it produces. Retries happen immediately with no backoff delay.

Retries are only automatic for read-only methods (`read`, `search`,
`search_read`, `search_count`, `fields_get`, `name_search`, `default_get`,
`onchange`) — those are safe to blindly replay because they can't leave a
side effect behind. `create`, `write`, `unlink`, `copy`, and anything
routed through `session.call(...)` are never retried automatically,
`withRetries(...)` or not: if a `create` gets a transport failure after
Odoo has already committed the row but before the response makes it
back, there's no way to tell that apart from "never reached the server"
— and blindly replaying it would duplicate the record. Handle retrying a
mutating call yourself, with your own idempotency check, if you need one.

A retry fires on either a `ServerError` (Odoo answered with an
infra-layer error — wrong `db` name, Postgres down) or a raw transport
exception (connection refused, DNS failure, timeout, a raw non-2xx). It
never fires for `AccessDeniedError`, `ValidationError`, or a plain
`RpcError` — those mean Odoo answered and your call itself was wrong, so
retrying would just fail the same way again.

## Reading

```ez
session.read("res.partner")                          # all fields
session.read("res.partner", ["name", "email"])        # only these fields
session.read("res.partner", nil)                      # same as no field list — explicit
```

`.read()` returns a `ReadQuery`. Nothing hits the network until `.exec()`.

```ez
rows = session.read("res.partner", ["name", "email"])
    .condition("id=87429")
    .OR("id=8129")
    .limit(10)
    .offset(0)
    .orderBy("name asc")
    .exec()

one = session.read("res.partner").condition("email='a@b.com'").first()
```

`ReadQuery` chain methods:

| method | does |
|---|---|
| `.condition(expr)` | AND another condition onto the domain |
| `.OR(expr)` | OR another condition onto the domain |
| `.limit(n)` | cap the number of rows |
| `.noLimit()` | opt out of the default cap below — an intentionally unbounded query |
| `.offset(n)` | skip the first `n` rows |
| `.orderBy(spec)` | e.g. `"name asc"` |
| `.withContext(ctx)` | merge extra context into this query only |
| `.includeArchived()` | shorthand for `.withContext({ "active_test": false })` |
| `.exec()` | run the query, returns a list of row maps |
| `.first()` | run with `limit(1)`, returns the first row map or `nil` |
| `.all(batchSize=500)` | page through every matching row automatically |

Any `.exec()` without an explicit `.limit(...)` or `.noLimit()` is capped
at 1000 rows — a query against a big table won't silently try to pull
every row over the wire just because you forgot a limit. Set it
explicitly, opt out with `.noLimit()`, or use `.all()` below if you
actually want everything:

```ez
allActive = session.read("res.partner").condition("active=true").all()
allActive = session.read("res.partner").all(200)   # custom batch size, default 500
```

`.all()` pages through `search_read` in batches rather than making one
unbounded call, so it doesn't ask Odoo for the entire table in one shot.

### Conditions

`.condition("field=value")` parses into an Odoo domain triple —
`"id=87429"` becomes `["id", "=", 87429]`.

| operator | means |
|---|---|
| `=` | equals |
| `!=` | not equals |
| `>`, `>=`, `<`, `<=` | comparison |
| `in`, `not in` | membership against a list |
| `like`, `ilike`, `not like`, `not ilike` | pattern match (`ilike` case-insensitive) |
| `=like`, `=ilike` | exact-pattern variants |
| `child_of`, `parent_of` | hierarchy lookups |

```ez
session.read("res.partner").condition("id in [87429, 8129, 12]").exec()
session.read("res.partner").condition("name not in ['Acme', 'Beta']").exec()
session.read("res.partner").condition("name ilike 'acme%'").exec()
```

Values are auto-typed: `87429` → int, `12.5` → float, `'Bob'` or `"Bob"` →
string (quotes stripped), `true` / `false` / `nil` → themselves, anything
else is left as a string. For `in` / `not in` / `child_of` / `parent_of`,
the value is parsed as a list — `[1, 2, 3]`, `('a', 'b')`, or a bare
`1, 2, 3` all work, and a single bare value with no brackets becomes a
one-item list.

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

This mirrors how Odoo domains actually evaluate (prefix notation, implicit
AND between leftover terms), rather than an AND-list with OR bolted on.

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

# shorthand for the common case of including archived (active=false) rows,
# which Odoo excludes by default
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
| `.ids([...])` | write directly to known ids, skipping the search |
| `.withContext(ctx)` | context for both the search and the write |
| `.includeArchived()` | shorthand for `.withContext({ "active_test": false })` |
| `.exec()` | run it — returns `false` if nothing matched, else the write result |

`.exec()` throws `OdooxError` if called with no `.value(...)` at all, and
throws if called with neither `.condition(...)` nor `.ids(...)` — a write
with no target would otherwise silently hit every row.

`write`/`unlink`/`create`/`copy` are never auto-retried on failure, even
with `client.withRetries(...)` set — see
[Timeout and retries](#timeout-and-retries).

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

## Deleting

```ez
session.unlink("res.partner", [87429])                            # -> true
session.unlink("res.partner", [87429], { "lang": "fr_FR" })        # with context
```

For deleting by condition instead of known ids, `session.delete(modelName)`
returns a `DeleteQuery` — mirrors `write()`: resolves the domain with a
`search()` first, then `unlink()`s whatever matched.

```ez
session.delete("res.partner").condition("active=false").exec()
session.delete("res.partner").condition("country_id=233").OR("vip=false").exec()

# already have ids? skip the search
session.delete("res.partner").ids([87429, 8129]).exec()
```

`DeleteQuery` chain methods:

| method | does |
|---|---|
| `.condition(expr)` | AND a condition onto the search domain |
| `.OR(expr)` | OR a condition onto the search domain |
| `.ids([...])` | delete directly by known ids, skipping the search |
| `.withContext(ctx)` | context for both the search and the delete |
| `.includeArchived()` | shorthand for `.withContext({ "active_test": false })` |
| `.exec()` | run it — returns `false` if nothing matched, else the unlink result |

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
offset=0, order=nil)` — ids only, no row data. Useful when you don't need
what `.read(...).exec()` would also fetch: checking existence, or
resolving ids to hand to `write()`/`unlink()` yourself. Bounded by the
same default limit as `ReadQuery` unless you pass an explicit one.

## Counting

```ez
session.count("res.partner")                # -> total rows
session.count("res.partner", "active=true") # -> filtered count, single condition
```

For a compound domain — anything that needs `.condition(...)` chained
with `.OR(...)` — use `session.countQuery(modelName)` instead, which
returns a `CountQuery`:

```ez
session.countQuery("res.partner")
    .condition("active=true")
    .OR("country_id=233")
    .exec()
```

`CountQuery` chain methods:

| method | does |
|---|---|
| `.condition(expr)` | AND a condition onto the domain |
| `.OR(expr)` | OR a condition onto the domain |
| `.withContext(ctx)` | context for this count |
| `.includeArchived()` | shorthand for `.withContext({ "active_test": false })` |
| `.exec()` | run it — returns the row count |

`CountQuery` calls `search_count` directly — it never fetches row data,
unlike falling back to `.read(...).exec()` and taking `len()`.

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
against a real record instead. `fieldsSpec` mirrors the onchange spec a
view arch would send: a map of field name to trigger spec (commonly just
`"1"` per field you care about).

## Attachments and binary fields

```ez
attId = session.uploadAttachment("invoice.pdf", base64Data)
attId = session.uploadAttachment("invoice.pdf", base64Data, "account.move", 42, "application/pdf")
# -> new ir.attachment id

data = session.readBinary("ir.attachment", attId, "datas")   # -> base64 string or nil
```

`uploadAttachment` wraps `create("ir.attachment", ...)`. odoox doesn't
encode the file for you — `base64Data` must already be base64-encoded
before you pass it in. `readBinary` is a small convenience over `.read()`
for pulling a single binary field; it works on any model with a binary
field, not just `ir.attachment`.

## Generic passthrough

For anything that isn't plain CRUD — workflow buttons, `action_*` methods,
`message_post`, custom model methods:

```ez
session.call("res.partner", "action_archive", [[87429]])
session.call("sale.order", "action_confirm", [[12]], { "context": { "lang": "fr_FR" } })
```

Passthrough calls are never auto-retried — see
[Timeout and retries](#timeout-and-retries).

## `res.users` group management

`groups_id` is a many2many, so a plain `write()` would replace the
*entire* list. These helpers use Odoo's x2many link/unlink commands
instead, so adding or removing a group never disturbs the groups already
there. `userId` defaults to the currently logged-in user
(`session.odoo.uid`) when omitted.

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
session.getGroupDetails(47)          # for user id 47
session.getGroupDetails(47, ["name"]) # fewer fields
```

`groupIds` can be passed bare (`80`) or as a list (`[80, 12]`) — a bare
value is wrapped into a one-item list automatically.

## Errors

Every failure is a typed exception under `OdooxError`, so you catch what
you actually expect instead of parsing message text:

```ez
use "odoox/errors.ez"

try {
    session.read("res.user").exec()
}
catch (AuthenticationError e) { out "bad credentials: " + e.message }
catch (AccessDeniedError e)   { out "not allowed: " + e.message }
catch (ModelNotFoundError e)  { out "no such model: " + e.message }
catch (ValidationError e)     { out "rejected: " + e.message }
catch (ServerError e)         { out "infra problem, auto-retried for read-only calls: " + e.message }
catch (RpcError e)            { out e.service + "." + e.method + " failed: " + e.message }
catch (OdooxError e)          { out "odoox misuse: " + e.message }
```

| type | when |
|---|---|
| `AuthenticationError` | `login()` — missing config, or Odoo rejected the credentials |
| `ServerError` | psycopg2 / connection-layer failure — wrong `db` name, Postgres down, unreachable. Not your call being wrong; auto-retried for read-only calls (see [Timeout and retries](#timeout-and-retries)) |
| `AccessDeniedError` | `odoo.exceptions.AccessError`, or a message starting "Access Denied" |
| `ModelNotFoundError` | "Object X doesn't exist" — wrong model name, e.g. `res.user` instead of `res.users` |
| `ValidationError` | `odoo.exceptions.ValidationError` / `UserError` — a business-logic rejection |
| `RpcError` | anything else `object.execute_kw` returned as an error; carries `.service`, `.method`, `.odooException` (Odoo's Python exception class name, when it sent one) |
| `OdooxError` | misuse of the library itself — missing `.value(...)` before `write().exec()`, an unparsable `.condition(...)`, etc. |

Every subclass extends the one above it in that table, so
`catch (RpcError e)` also catches `AccessDeniedError`, `ModelNotFoundError`,
`ValidationError`, and `ServerError`, and `catch (OdooxError e)` catches
everything odoox throws.

Classification reads Odoo's `error.data.name` (the Python exception's class
path) when present, and falls back to matching the message text Odoo
itself uses ("Access Denied", "doesn't exist", `database "name" ... does
not exist`) when it isn't. A response odoox doesn't recognize still
throws — as a plain `RpcError` rather than something more specific — so
nothing is silently swallowed.

A transport failure (DNS, TLS, timeout) throws from `httpx` underneath,
not from `odoox` — see the `httpx` README for that shape. It's still
caught and retried internally for read-only calls, per
[Timeout and retries](#timeout-and-retries); it only surfaces to you
uncaught once retries (if any) are exhausted.

## Testing without a live Odoo

`session.odoo.http` is a plain `httpx` `Http` client, so swap its
transport for a fake one the same way you would for any `httpx` consumer:

```ez
client.http = client.http.useTransport(fn(request) {
    give { "ok": true, "status": 200, "headers": "", "body": myFakeJsonRpcResponse }
})
```

See `test.ez` for a full example that never touches the network.

## License

MIT