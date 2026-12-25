# http

An HTTP client for GlowLang: GET, POST, PUT, PATCH and DELETE requests with headers and timeouts,
built on the runtime's `http.request`. (To *serve* HTTP, use the built-in `http.listen`,
`http.accept`, `http.read` and `http.send` — see the
[HTTP server example](https://github.com/anshumali19/GlowLang-examples/tree/main/http_server).)

## Installation

```bash
gdu install http
```

## Usage

Start the linked example server in another terminal. Save the listing
as `app.glow` in the directory where you installed the client and run
`glowlang run app.glow`. Expect `200 Hello from a GlowLang blueprint`.
The server has no `/items` route, so the last request returns 404.

```glow
use "http"

let client = HttpClient()
client.set_header("Accept", "text/plain")
let response = client.get("http://localhost:8080/hello")

when response.ok:
    show response.status, response.body
otherwise:
    show "Request failed:", response.status, response.error
end

# One-line helpers
let page = http_get("http://localhost:8080/")
let created = http_post_json("http://localhost:8080/items", {"name": "lamp"})
show page.status, created.status   # 200 404
```

`URLBuilder(base).path("find").param("q", "a b").build()` makes a URL with an encoded query; `param`
needs GlowLang 1.14 or newer.

A response has `status`, `body`, `headers`, `ok` (status 200–299) and `error` (set when the
request could not be made). On a transport error the status is zero.
An HTTP 404 has a response body and sets `ok` to false.
