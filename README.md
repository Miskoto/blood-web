# blood-web

**English** · [Русский](README.ru.md)

The pieces a web app needs on top of [Blood](https://github.com/anomalyco/blood)'s own `http` server, each safe by default:

- JSON bodies checked against a JSON Schema;
- file uploads;
- HTML pages from Mustache templates;
- protection against cross-site request forgery;
- security headers;
- static files that cannot leave their folder;
- sessions in signed cookies, password hashing, rate limits;
- an allow-list of host names and redirects that stay on the site;
- mail from templates, with links that point only at the site and one-time tokens for them.

It builds on three libraries, [blood-jsonschema](https://github.com/Miskoto/blood-jsonschema), [blood-multipart](https://github.com/Miskoto/blood-multipart) and [blood-mustache](https://github.com/Miskoto/blood-mustache), on [blood-smtp](https://github.com/Miskoto/blood-smtp) for mail, and on Blood's own `ratelimit` and Argon2.

The idea: the rules for a request live in a schema and a template, which a person or an AI can write and read. The handler only sees requests that already passed every check, and every refusal is an answer ready to send.

> **Status: 0.1, pre-alpha.** `http` comes from Blood, whose TLS and cryptography its authors mark as unaudited and not for production.

## Install

```blood
Package {
    name: "app"
    caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
    deps: [
        Dep { name: "web", source: .Git { url: "https://github.com/Miskoto/blood-web.git", tag: "v0.1.2", path: "web" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "jsonschema", source: .Git { url: "https://github.com/Miskoto/blood-jsonschema.git", tag: "v0.1.0", path: "jsonschema" }, caps: [] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

Then run `blood pkg lock`. The `grants` give Blood's `schedule`, `tls` and `tls.io` the access `http` needs. Add `multipart` and `mustache` the same way if you call them directly. For mail, add blood-smtp too:

```blood
        Dep { name: "smtp", source: .Git { url: "https://github.com/Miskoto/blood-smtp.git", tag: "v0.1.0", path: "smtp" }, caps: [] }
        Dep { name: "smtp.net", source: .Git { url: "https://github.com/Miskoto/blood-smtp.git", tag: "v0.1.0", path: "smtp/net" }, caps: [.Clock, .Fs, .Net, .Random] }
```

## A handler

```blood
pub layer Site(move views: web.Views, move schema: jsonschema.Schema): http.App {
    fn routes(mut b: http.RouterBuilder) fails { http.RouteConflict } {
        b.add(.Get, "/", 0)?
        b.add(.Post, "/api/notes", 1)?
    }

    fn handle(mut req: http.Request) -> http.Response {
        // 404, 405, and 403 for a cross-site POST, before any handler code runs.
        if web.precheck(req) is .Some(answer) { return answer }
        try {
            match req.route_id() {
                0 => views.page("layout", page_data()),
                _ => {
                    // 415, 400 or 422 come back as answers; `note` passed the schema.
                    let note = web.typed_body<Note>(req, schema)?
                    web.secure(http.Response.json(201, note))
                }
            }
        } catch {
            http.Answered { answer } => answer,
        }
    }
}
```

A body that breaks the schema gets this answer, with nothing written by hand:

```
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json

{"title":"Unprocessable Content","status":422,"detail":"the body does not match its schema",
 "errors":[{"instance":"/title","keyword":"#/properties/title/minLength","message":"shorter than 1 characters"},
           {"instance":"/admin","keyword":"#/additionalProperties","message":"property `admin` is not allowed"}],
 "truncated":false}
```

[`example/`](example) is a whole site with a page, a form that takes a file and a JSON API: `blood run example.main`, then open http://localhost:8080/.

## A letter with a reset link

```blood
fn mailer() -> web.Mailer needs { std.sys.Env } {
    web.Mailer {
        from: smtp.Address.named("Shop", "shop@example.com"),
        base_url: "https://shop.example.com",                  // links are built on this, never on Host
        server: smtp.net.Server { host: "smtp.example.com" },  // 587, STARTTLS
        config: smtp.Config {
            helo_name: "shop.example.com",
            auth: .Some(smtp.Credentials { user: "shop@example.com", password: std.sys.Env.var("SMTP_PASSWORD") ?? "" }),
        },
    }
}

/// `views` holds `reset.txt` and `reset.html`: `Reset your password: {{link}}`.
fn reset_letter(mailer: web.Mailer, views: web.Views, tokens: web.Tokens, user_id: str, email: str, password_hash: str, now_secs: i64) -> smtp.Message needs { std.sys.Random, std.sys.Clock } fails { web.MailError } {
    let scope = web.TokenScope { purpose: "reset", subject: user_id.clone(), state: password_hash.clone() }
    let link = mailer.link("/reset/${user_id}/${tokens.make(scope, now_secs)}") ?? ""
    let data = std.json.Value.parse("{\"link\": ${std.json.encode(link)}}") ?? std.json.Value.Null
    mailer.letter(views, "reset", data, smtp.Address.new(email), "Password reset")?
}
```

Send it with `mailer.send(letter)?`. When the link is opened, `tokens.check(token, scope, now_secs)` with the user's current password hash says whether it may still be used. After the password changes it may not.

## API

| | |
|---|---|
| `json_body(req, schema) -> std.json.Value` | The body as JSON the schema accepts. |
| `typed_body<T>(req, schema) -> T` | The same, then decoded as `T`. |
| `upload(req, limits = multipart.Limits {}) -> Vec<multipart.Part>` | A `multipart/form-data` body within limits. Use `part.safe_filename()` before saving a file. |
| `Views.new(files: [(name, source)]) -> Views` | Compiles every template at start-up. Each can include the others as partials: `{{>header}}`. |
| `views.page(name, data, status = 200) -> http.Response` | An HTML page with the `secure` headers. |
| `views.render(name, data) -> str` | The HTML alone. |
| `static_file(req, root, rel, options = http.FileOptions {}) -> http.Response` | A file under `root` for a catch-all route (`/static/*path`), through `http.serve_file`: ranges, `ETag`, `304`, symlinks refused. Anything `safe_segments` refuses is a `404`. |
| `safe_join(root, rel) -> Option<str>` | The path under `root` that a URL path names, or `None`. The only way to build a file path from a URL by hand. |
| `precheck(req, policy = OriginPolicy {}) -> Option<http.Response>` | `404`/`405` for an unmatched request, then the cross-origin check. |
| `OriginPolicy { trusted, hosts }` | `trusted`: origins that may always send changing requests. `hosts`: if not empty, the only `Host` values answered; any other is a `400`. |
| `redirect(target, fallback = "/") -> http.Response` | A `303` to `target` if it is a path on this site, otherwise to `fallback`. For `next=` and `return_to=`. |
| `hsts(response, max_age_secs = 63072000)` | Adds `Strict-Transport-Security`. Only for a site served over HTTPS. |
| `Sessions.new(secret)` | Sessions signed with `secret`, at least 32 random bytes kept out of the code. |
| `sessions.start(data, now_secs) -> str` | The `Set-Cookie` value for a new session holding `data` (a user id, say). Start a new one at every login. |
| `sessions.read(req, now_secs) -> Option<str>` | The session's data, or `None`: no cookie, a forged one, or one past its time. |
| `sessions.end() -> str` / `with_cookie(response, set_cookie)` | The `Set-Cookie` value that ends it; adding one to a response. |
| `hash_password(password) -> str` | Argon2id with a random salt, as a PHC string. Store this. |
| `verify_password(password, stored) -> bool` / `needs_rehash(stored)` | Checks in constant time; tells when a stored hash is cheaper than today's cost. |
| `Throttle.per_minute(n, burst)` / `throttle.check(key, now_ns) -> Option<http.Response>` | A rate limit per key (an account, a token); a `429` with `Retry-After` when it is spent. |
| `Mailer { from, base_url, server, config }` | How the site sends mail. `base_url` (`https://example.com`) is the only base for links in letters. |
| `mailer.letter(views, template, data, to, subject) -> smtp.Message` | A letter from `<template>.txt` and, if there is one, `<template>.html`. Fails with `MailError` before anything is sent. |
| `mailer.link(path) -> Option<str>` | `base_url` + `path`, if `path` is a path on this site. |
| `mailer.send(message) -> smtp.Report` | Delivers through blood-smtp: TLS before any password, one deadline. |
| `Tokens.new(secret)`, `tokens.make(TokenScope { purpose, subject, state }, now_secs, max_age_secs = 3600) -> str`, `tokens.check(token, scope, now_secs) -> bool` | Signed one-time tokens for links in letters: reset a password, confirm an address. |
| `cross_origin_refusal(req, policy) -> Option<http.Response>` | The cross-origin check alone. |
| `secure(response) -> http.Response` | Adds the security headers the response does not set itself. |
| `problem(status, detail) -> http.Response` | An RFC 9457 `application/problem+json` answer. |
| `refuse(status, detail)` | Stops a handler with `problem`. |

`json_body`, `typed_body`, `upload` and `refuse` fail with `http.Answered`, so one `catch` at the end of a handler sends every refusal.

### What is answered when

| | Status |
|---|---|
| `Content-Type` not `application/json` or `+json` (JSON) or `multipart/form-data` (upload) | `415` |
| Body not UTF-8, not JSON, or with a key repeated in an object | `400` |
| Upload malformed or ambiguous (see blood-multipart) | `400` |
| Upload past a limit | `413` |
| JSON that breaks the schema, with `errors` listing each violation | `422` |
| JSON the schema accepts but `T` cannot hold | `422` |
| A request that could change something, from another site | `403` |
| A `Host` not in `OriginPolicy.hosts`, when that list is set | `400` |
| A key past its rate limit, with `Retry-After` | `429` |
| A page that does not exist or does not render. The body says only that, so nothing about the template leaks | `500` |

## Safe by default

- **Cross-site request forgery is stopped without tokens.** This is the algorithm of Go 1.25's `CrossOriginProtection`:
  - `GET`, `HEAD` and `OPTIONS` pass;
  - any other method passes only if `Sec-Fetch-Site` is `same-origin` or `none`;
  - without that header, it passes only if `Origin` names the same host as `Host`;
  - a request with neither header passes too: it is not from a browser, so there are no cookies to abuse;
  - origins listed in `OriginPolicy { trusted: ["https://admin.example.com"] }` always pass.
- **Security headers on every answer** from `secure`, `page`, `problem` and `precheck`, each only if the app did not set it:
  - `Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self'`;
  - `X-Content-Type-Options: nosniff`;
  - `X-Frame-Options: DENY`;
  - `Referrer-Policy: strict-origin-when-cross-origin`;
  - `Cross-Origin-Opener-Policy: same-origin`.
- **A URL cannot reach a file outside its folder.** `/images/../../index.php` is the classic: a CDN or a framework tidies the path, and the app hands out its own source. `safe_join` and `static_file` refuse such a path rather than tidy it, the way Go's `filepath.IsLocal` and Werkzeug's `safe_join` do. A path is cut into segments, decoded once, and each one has to be a plain name. Refused:
  - `.`, `..` and empty segments;
  - `\`, `:` (drives, NTFS streams such as `a.php::$DATA`) and `;` (`..;/` on Tomcat);
  - control bytes and NUL;
  - escapes that are malformed or not UTF-8 (overlong `%c0%af`), and a `%` left after one decode (`%252e%252e%252f`);
  - a trailing `.` or space, which Windows drops;
  - Windows device names.

  The tests try 64 known ways out, and a fuzz test builds random ones. Blood's router already refuses `..` and `%2F` in a request path. It hands parameters on still encoded, though, so decoding one twice by hand would bring `../` back. What is not covered yet: a symlink inside the folder swapped while a request is being served. Closing that needs `open_at` in Blood's `std`, as Go 1.24's `os.Root` has; `http.serve_file` documents the same limit.
- **Sessions cannot be forged or kept past their time.** The cookie holds the data and its expiry, signed with keyed BLAKE3 (`http.Cookie.sign`) and compared in constant time. It is named `__Host-session`, so a browser takes it only with `Secure`, `Path=/` and no `Domain`, and a sibling subdomain cannot plant one. `HttpOnly` and `SameSite=Lax` are set. A secret shorter than 32 bytes is refused at start-up. One limit to know: ending a session clears the browser's cookie, but a copy someone stole stays valid until it expires, as with every cookie that is not stored on the server. Keep `max_age_secs` short where that matters.
- **Passwords are hashed with Argon2id** at the cost OWASP recommends (19 MiB, 2 passes). Passwords over 1 KiB are refused, so a login form cannot be used to tie up the server. A stored hash is read with its cost bounded, so someone who can edit the user table cannot make every login hash a gigabyte.
- **Rate limits per key** stop password guessing and floods. At most 100,000 keys are tracked by default, so a stream of new keys cannot fill memory.
- **Only your host names, only your redirects.** With `OriginPolicy.hosts` set, a request for any other `Host` is refused, as Django's `ALLOWED_HOSTS` does: a link built from `Host`, in a password-reset mail for instance, cannot be pointed at another site. `redirect` sends `//evil.example`, `/\evil.example`, `https://...`, `javascript:` and anything with a control byte to the fallback, as Django's `url_has_allowed_host_and_scheme` does.
- **Links in letters cannot be pointed elsewhere.** A password-reset link built from the request's `Host` goes wherever an attacker's `Host` says, and the victim's token goes with it. Links come from `Mailer.base_url` only, which must be just `http(s)://host[:port]`, and `link` takes only a path on the site.
- **Link tokens work once.** `tokens.make(TokenScope { purpose: "reset", subject: user_id, state: password_hash }, now)` signs the purpose, the user, the expiry and the state that using the token changes. Once the password changes, the same token no longer checks, as with Django's password-reset tokens. A token made for one purpose does not work for another, the state never appears in it, and every field is length-prefixed so none can slide into the next.
- **Letters cannot inject headers.** blood-smtp refuses line breaks in subjects and names and anything but a plain address, and `letter` checks the whole message before it returns. The HTML part is escaped like a page; the text part shows data as it is.
- **Pages are escaped.** `{{x}}` is safe in text and in attributes quoted either way. Every render has limits on output size and work, so neither a template nor request data can make one run for ever.
- **A schema rules the body.** The validator never fetches anything, runs every pattern in linear time and fails closed at its depth and step limits. It compares numbers exactly.
- **Uploads have limits:** 10 MiB a file and 32 MiB a body by default. The server's own body limit applies first. Ambiguous bodies are refused, and so are file names that disagree.
- **Nothing in a request traps.** A trap in a Blood handler stops the whole server. The three libraries underneath are fuzzed for that, and the glue here only maps their errors to answers.

## Tests

```sh
blood pkg lock
blood test web         # 32 tests, end to end through http.call, no socket; native (needs LLVM on PATH)
blood test example     # the example site
```

Every check above was mutation-tested: switching it off makes a test fail. The example was also run live and checked with `curl`.

## Where the rules come from

Not from a list of holes. Each part copies what an established framework does by default, and the tests check the result:

| Here | Taken from |
|---|---|
| Cross-site check | Go 1.25 `http.CrossOriginProtection` |
| Paths from URLs | Go `filepath.IsLocal`, Werkzeug `safe_join` |
| Allowed hosts, safe redirects | Django `ALLOWED_HOSTS`, `url_has_allowed_host_and_scheme` |
| Security headers | helmet (Express), Django `SecurityMiddleware` |
| Signed cookie sessions | Rails and Flask cookie sessions, the `__Host-` prefix of RFC 6265bis |
| Passwords | OWASP Password Storage Cheat Sheet (Argon2id) |
| Reset and confirmation tokens | Django `PasswordResetTokenGenerator` |
| Links in mail from configuration, not `Host` | Django `SITE_URL` practice, the password-reset poisoning reports |
| Problem answers | RFC 9457 |

Not yet: sending mail in the background (`send` runs in the handler, so a slow mail server holds that request up to `server.timeout_ms`), sessions stored on the server (to end a stolen one at once), and streaming uploads past the server's body limit. Client addresses: Blood's `http` does not yet hand a handler the peer address, so a per-address limit needs a proxy you trust to pass it in a header.

## License

MIT, see [LICENSE](LICENSE).
