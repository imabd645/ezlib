# browser

Playwright-style Chromium automation for EZ over CDP.

```ez
use "browser"
```

**Version:** 0.1.1

## Quick Start

```ez
use "browser"

browser = await Browser.launch({"headless": true})
context = await browser.newContext()
page = await context.newPage()

await page.goto("https://example.com")
out await page.title()

await page.locator("input[name=q]").fill("EZ language")
await page.locator("input[name=q]").press("Enter")
links = await page.evaluate("document.querySelectorAll('a').length")
await page.screenshot({"path": "example.png"})

await browser.close()
```

## Selectors

Locators accept CSS plus:

```ez
"#id"
".class"
"xpath=//button[@type='submit']"
"text=Send"
"text=/log in to snapchat/i"
"role=button[name=/send/i]"
"input:has-text('Search')"
"button:text-is('Send')"
"testid=submit"
"id=search"
```

## Errors

`BrowserError`, `LaunchError`, `CDPError`, `NavigationError`, `BrowserTimeoutError`, `ElementNotFoundError`, `EvaluationError`, `TargetClosedError`.

---

## Browser

```ez
browser = await Browser.launch(options = nil)
browser = await Browser.connect(endpoint, options = nil)
```

### `Browser.launch(options)`

| Option | Default | Description |
| --- | --- | --- |
| `executablePath` | auto | Chrome/Chromium/Edge executable |
| `headless` | `true` | `false` opens a visible window |
| `headlessMode` | `"new"` | `"new"` or `"old"` |
| `userDataDir` | temporary | Persistent profile directory (kept after close) |
| `viewport` | `{"width":1280,"height":720}` | Initial viewport |
| `args` | `nil` | Extra browser arguments |
| `userAgent` | `nil` | User-Agent override |
| `noSandbox` | `false` | Add `--no-sandbox` |
| `timeoutMs` | `15000` | Launch timeout |
| `connectTimeoutMs` | `10000` | CDP connect timeout |
| `defaultTimeout` | `30000` | Default action timeout |
| `defaultNavigationTimeout` | `defaultTimeout` | Default navigation timeout |

### Browser methods

| Method | Description |
| --- | --- |
| `newContext(options = nil)` | Create an isolated context |
| `defaultContext(options = nil)` | Use the persistent profile's default context |
| `newPage()` | Create a context and page |
| `pages()` | Open pages |
| `contexts()` | Created contexts |
| `version()` | Browser version info dictionary |
| `wsEndpoint()` | CDP WebSocket endpoint |
| `executablePathValue()` | Browser executable path |
| `isConnected()` | Connection status |
| `disconnect()` | Close CDP connection only |
| `close()` | Close the browser |

---

## BrowserContext

```ez
context = await browser.newContext({
    "viewport": {"width": 1440, "height": 900},
    "defaultTimeout": 10000,
    "proxyServer": "http://127.0.0.1:8080"
})
```

| Method | Description |
| --- | --- |
| `newPage()` | Open a page |
| `pages()` | Open pages in this context |
| `addInitScript(script)` | Run JS before every document |
| `grantPermissions(permissions, origin = "")` | Grant browser permissions |
| `cookies(timeout = nil)` | Read context cookies |
| `setCookie(cookie, timeout = nil)` | Set one cookie |
| `clearCookies(timeout = nil)` | Clear context cookies |
| `setDefaultTimeout(ms)` | Set default timeout |
| `setDefaultNavigationTimeout(ms)` | Set default navigation timeout |
| `close()` | Close pages and context |

---

## Page

### Navigation

| Method | Description |
| --- | --- |
| `goto(url, options = nil)` | Navigate. Options: `waitUntil` (`"load"`, `"domcontentloaded"`, `"networkidle"`, `"commit"`), `timeoutMs` |
| `setContent(html, options = nil)` | Replace document HTML |
| `url()` | Current URL |
| `title()` | Page title |
| `content()` | HTML source |
| `reload(options = nil)` | Reload |
| `goBack(options = nil)` | Go back |
| `goForward(options = nil)` | Go forward |
| `waitForLoadState(state = "load", timeoutOrOptions = nil)` | Wait for load state |
| `waitForTimeout(ms)` | Sleep |
| `waitForFunction(expression, arg = nil, options = nil)` | Wait for JS expression truthy |
| `waitForURL(pattern, options = nil)` | Wait for URL match |
| `waitForSelector(selector, options = nil)` | Wait for selector; returns `ElementHandle` or `nil` |

### JavaScript

| Method | Description |
| --- | --- |
| `evaluate(expression, timeoutOrOptions = nil)` | Run JS and return value |
| `evaluateFunction(fnSource, arg = nil, timeoutOrOptions = nil)` | Call JS function with argument |

```ez
count = await page.evaluate("document.querySelectorAll('li').length")
data = await page.evaluateFunction("function(x) { return {v: x}; }", 42)
```

### DOM actions

| Method | Description |
| --- | --- |
| `locator(selector)` | Create a lazy auto-waiting locator |
| `click(selector, options = nil)` | Click element |
| `dblclick(selector, options = nil)` | Double-click element |
| `hover(selector, options = nil)` | Hover element |
| `fill(selector, value, options = nil)` | Set input value |
| `type(selector, text, options = nil)` | Type text |
| `press(selector, key, options = nil)` | Press key or chord |
| `check(selector, options = nil)` / `uncheck(selector, options = nil)` | Checkbox/radio |
| `selectOption(selector, values, options = nil)` | Select option(s) |
| `textContent(selector, timeout = nil)` | `textContent` |
| `innerText(selector, timeout = nil)` | `innerText` |
| `innerHTML(selector, timeout = nil)` | `innerHTML` |
| `inputValue(selector, timeout = nil)` | Input value |
| `getAttribute(selector, name, timeout = nil)` | Attribute value |
| `setInputFiles(selector, files, timeout = nil)` | Attach file(s) to file input |
| `dollar(selector, timeout = nil)` | Immediate query, returns `ElementHandle` or `nil` |

### Events and dialogs

```ez
page.on("console", |m| { out m["type"] + ": " + m["text"] })
page.on("pageerror", |e| { out e["message"] })
page.on("load", |p| { })
page.onDialog(|d| {
    out d.type + ": " + d.message
    give true
})
```

| Method | Description |
| --- | --- |
| `on(event, handler)` | Console, pageerror, load, domcontentloaded, framenavigated, or raw CDP event |
| `onDialog(handler)` | Handle alert/confirm/prompt; return bool, string, or dict |
| `consoleMessages()` | Captured console messages |
| `pageErrors()` | Captured page errors |
| `dialogs()` | Captured dialogs |

### Scripts, viewport, UA

| Method | Description |
| --- | --- |
| `addScriptTag(options)` | `{"url"}`, `{"content"}`, or `{"path"}` |
| `addStyleTag(options)` | `{"url"}`, `{"content"}`, or `{"path"}` |
| `setViewportSize(width, height)` | Set viewport |
| `viewportSize()` | Current viewport |
| `setUserAgent(userAgent, acceptLanguage = "en-US", platform = "Win32")` | Set UA |
| `setDefaultTimeout(ms)` | Default action timeout |
| `setDefaultNavigationTimeout(ms)` | Default navigation timeout |

### Screenshots, PDF, cookies, close

```ez
await page.screenshot({"path": "out.png", "fullPage": true})
await page.pdf({"path": "page.pdf"})
```

| Method | Description |
| --- | --- |
| `screenshot(options = nil)` | Returns image bytes. Options: `path`, `fullPage`, `format`, `quality`, `clip` |
| `pdf(options = nil)` | Returns PDF bytes. Options: `path`, `landscape`, `printBackground`, `scale`, margins, templates |
| `cookies(timeout = nil)` | Page cookies |
| `setCookie(cookie, timeout = nil)` | Set cookie |
| `clearCookies(timeout = nil)` | Clear cookies |
| `session` | Low-level `CdpSession` (`command`, `sendNoWait`, `on`) |
| `close()` | Close page |

---

## Locator

```ez
loc = page.locator("button[type=submit]")
await loc.click()
```

| Method | Description |
| --- | --- |
| `first()` / `last()` / `nth(i)` | Narrow matches |
| `count()` | Match count |
| `click(options)` / `dblclick(options)` / `hover(options)` | Mouse actions |
| `fill(value, options)` / `type(text, options)` / `press(key, options)` | Input actions |
| `check(options)` / `uncheck(options)` | Checkbox/radio |
| `selectOption(values, options)` | Select option(s) |
| `textContent(t)` / `innerText(t)` / `innerHTML(t)` | Read content |
| `inputValue(t)` / `getAttribute(name, t)` | Read input/attribute |
| `isVisible()` / `isChecked()` / `isEnabled()` | State checks |
| `boundingBox()` | Position and size |
| `allTextContents()` | Text of all matches |
| `waitFor(options)` | Wait for state (`visible`, `attached`, `hidden`, `detached`) |
| `elementHandle(timeout)` | Return `ElementHandle` |
| `setInputFiles(files, timeout)` | Attach file(s) |
| `evaluate(fnSource, arg = nil, timeout)` | Run JS on element |
| `screenshot(options)` | Screenshot element |

## ElementHandle

Live element reference returned by `waitForSelector`, `dollar`, or `elementHandle`.
Supports `textContent`, `innerText`, `innerHTML`, `inputValue`, `getAttribute`,
`isVisible`, `isChecked`, `isEnabled`, `boundingBox`, `click`, `dblclick`, `hover`,
`fill`, `focus`, `type`, `press`, `selectOption`, `check`, `uncheck`, `evaluate`,
`screenshot`, `setInputFiles`, and `dispose`.

## Keyboard and Mouse

```ez
await page.keyboard.press("Control+A")
await page.keyboard.type("hello", {"delay": 50})
await page.mouse.click(100, 200)
await page.mouse.wheel(0, 400)
```

`page.keyboard`: `press(key, options)`, `down(key)`, `up(key)`, `type(text, options)`,
`insertText(text)`.

`page.mouse`: `move(x, y, options)`, `down(button, clickCount)`, `up(button, clickCount)`,
`click(x, y, options)`, `dblclick(x, y, options)`, `wheel(deltaX, deltaY, options)`.

## Dialog

Fields: `type`, `message`, `defaultPrompt`, `accepted`, `promptText`.
Methods: `accept(promptText = nil)`, `dismiss()`, `isHandled()`.

## Short Examples

### Fill and submit a form

```ez
use "browser"
b = await Browser.launch({"headless": true})
p = await b.newPage()
await p.goto("https://example.com/login")
await p.locator("input[name=user]").fill("alice")
await p.locator("input[name=pass]").fill("secret")
await p.locator("button[type=submit]").click()
out await p.url()
await b.close()
```

### Persistent profile

```ez
use "browser"
b = await Browser.launch({"headless": false, "userDataDir": "profile"})
ctx = await b.defaultContext()
p = await ctx.newPage()
await p.goto("https://example.com")
await b.close()
```

### Connect to existing browser

```ez
use "browser"
b = await Browser.connect("http://127.0.0.1:9222")
p = await b.newPage()
await p.goto("https://example.com")
await b.disconnect()
```
