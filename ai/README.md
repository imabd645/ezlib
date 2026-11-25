# ai

AI provider clients for EZ. One consistent interface over OpenAI, DeepSeek,
Anthropic and Gemini, built on [`httpx`](https://github.com/imabd645/EZ) so a
bad API key looks like a 401, not a mystery.

```ez
use "ai"

bot = OpenAI(apiKey)
out bot.ask("Say hi in five words")
```

## Install

```
ez install ai
```

Depends on `httpx`, which goes through WinHTTP — Windows only.

## Why this exists

EZ's built-in `http_post` returns a body and nothing else, so a client built
directly on it can't tell a rate limit from a timeout from a real API error —
every failure looks like a string that didn't parse the way you expected.

`httpx` fixes that at the transport level with real status codes and a
`Response` object. This package is the AI layer on top of it: one class per
provider, all sharing a common base, so switching providers is a constructor
call, not a rewrite.

## Providers

| Class | Default model | Auth |
|---|---|---|
| `OpenAI(apiKey, mdl = "gpt-4o-mini")` | `gpt-4o-mini` | Bearer header |
| `DeepSeek(apiKey, mdl = "deepseek-chat")` | `deepseek-chat` | Bearer header |
| `Anthropic(apiKey, mdl = "claude-3-5-sonnet-20241022")` | `claude-3-5-sonnet-20241022` | `x-api-key` header |
| `Gemini(apiKey, mdl = "gemini-2.5-flash")` | `gemini-2.5-flash` | key in URL |

All four expose the same interface, so this works no matter which one `bot`
is:

```ez
out bot.ask("What's the capital of Australia?")
```

`OpenAI` and `DeepSeek` share an internal `OpenAICompatible` base — DeepSeek's
API mirrors OpenAI's on purpose, so only the endpoint and default model
differ. Anthropic and Gemini each implement the interface directly, since
their request and response shapes don't match OpenAI's.

## System prompts

```ez
claude = Anthropic(apiKey).withSystem("Answer in one sentence.")
out claude.ask("Why is the sky blue?")
```

`withSystem`, `withModel` and `withTimeout` all return the instance, so they
chain:

```ez
bot = OpenAI(apiKey).withModel("gpt-4o").withSystem("Be terse.").withTimeout(15000)
```

Anthropic also has `withMaxTokens(n)` (default `4096`), since it's the one
provider that requires that field on every request.

## Multi-turn conversations

`Chat` wraps any provider and keeps the back-and-forth for you:

```ez
chat = Chat(DeepSeek(apiKey))
out chat.send("My name is Abdullah")
out chat.send("What's my name?")   # remembers the first message
```

`chat.withSystem(prompt)` sets the system prompt on the wrapped provider, and
`chat.reset()` clears the history without creating a new client.

Because every provider translates the same `{role, content}` shape into its
own wire format internally, a `Chat` doesn't care which provider it's
wrapping — the same code drives an OpenAI, Anthropic or Gemini conversation.

## Error handling

Every failure — a bad key, a rate limit, a malformed response, the request
never reaching the provider at all — throws a typed exception from
`errors.ez` rather than returning `nil`. Catch the specific kind you can
handle, or `AiError` for everything:

```ez
try {
    out bot.ask(prompt)
}
catch (AuthenticationError e) { out "bad key for " + e.provider + ": " + e.message }
catch (RateLimitError e)      { out "slow down: " + e.message }
catch (AiError e)             { out "some other " + e.provider + " failure: " + e.message }
```

| Exception | When |
|---|---|
| `TransportError` | The request never got a response — DNS, TLS, a timed-out connection |
| `AuthenticationError` | 401 / 403 — the key is missing, wrong, or revoked |
| `RateLimitError` | 429 — over the account's rate or quota limit |
| `InvalidRequestError` | 400 / 404 / 422 — the request itself was rejected |
| `ServerError` | 5xx (or Anthropic's 529 "overloaded") — the provider's own infrastructure |
| `ApiError` | Any other non-2xx response |
| `ResponseParseError` | A 2xx response that wasn't valid JSON, or didn't have the shape this provider promises |

All seven extend `AiError`, which extends EZ's built-in `Exception`, so
`e.message` always works even if you only catch the base type. `AiError` and
`ApiError`/`AuthenticationError`/etc. also carry `e.provider` (and, where
relevant, `e.status`) if you want to branch on more than the exception type.

Unlike `httpx`'s own JSON-RPC-style transport, every one of these providers
is a real REST API, so classification is driven by the actual HTTP status
code `httpx` hands back — not by guessing from the response body.

## Writing a custom provider

Every provider is an `AiProvider` subclass. To add one, override `chat()`
(and `name()`, used in error messages):

```ez
model MyProvider extends AiProvider {
    init(apiKey, mdl = "my-default-model") {
        super(apiKey, mdl)
        self.http.withBearer(apiKey)
    }

    task name() { give "MyProvider" }

    task chat(messages) {
        response = self.request("https://api.example.com/chat", { "messages": messages })
        when response.ok == false { raiseFromResponse(response, self.name()) }
        give response.jsonOr(nil)["reply"]
    }
}
```

`self.request(url, body)` (inherited, not `hidden`) POSTs JSON through
`self.http` — already carrying a timeout and `Content-Type:
application/json` — and turns a transport-level failure into a
`TransportError`. `raiseFromResponse()` (from `errors.ez`) turns a non-2xx
response into the right typed exception by status code. Add whatever auth
header or query param your provider needs in `init`, same as the built-in
providers do. `ask()` and `Chat` work on any `AiProvider` subclass
automatically, since both are built on `chat()`.

## License

MIT