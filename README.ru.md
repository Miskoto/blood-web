# blood-web

[English](README.md) · **Русский**

То, что нужно веб-приложению поверх встроенного HTTP-сервера `http` из [Blood](https://github.com/anomalyco/blood). Всё безопасно по умолчанию:

- JSON-тела, проверенные по JSON Schema;
- загрузка файлов;
- HTML-страницы из шаблонов Mustache;
- защита от подделки межсайтовых запросов (CSRF);
- заголовки безопасности;
- статические файлы, которые не выпускают за пределы своей папки;
- сессии в подписанных cookie, хэширование паролей, лимиты частоты запросов;
- белый список имён хоста и редиректы, которые не уводят с сайта;
- письма из шаблонов, со ссылками только на свой сайт и одноразовыми токенами для них, с отправкой в фоне;
- сессии на сервере, которые можно завершить сразу;
- адрес клиента от вашего прокси, для лимитов по адресу.

Набор стоит на трёх библиотеках, [blood-jsonschema](https://github.com/Miskoto/blood-jsonschema), [blood-multipart](https://github.com/Miskoto/blood-multipart) и [blood-mustache](https://github.com/Miskoto/blood-mustache), на [blood-smtp](https://github.com/Miskoto/blood-smtp) для почты, а также на `ratelimit` и Argon2 из самого Blood.

Идея такая: правила для запроса живут в схеме и шаблоне, которые может написать и прочитать человек или ИИ. Обработчик видит только запросы, прошедшие все проверки, а каждый отказ — уже готовый ответ.

> **Статус: 0.1, pre-alpha.** `http` берётся из Blood, а его TLS и криптографию авторы называют непроверенными и не для продакшена.

## Установка

```blood
Package {
    name: "app"
    caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
    deps: [
        Dep { name: "web", source: .Git { url: "https://github.com/Miskoto/blood-web.git", tag: "v0.1.3", path: "web" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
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

Затем выполните `blood pkg lock`. `grants` дают пакетам Blood `schedule`, `tls` и `tls.io` тот доступ, который нужен `http`. `multipart` и `mustache` подключайте так же, если вызываете их напрямую. Для почты добавьте ещё blood-smtp:

```blood
        Dep { name: "smtp", source: .Git { url: "https://github.com/Miskoto/blood-smtp.git", tag: "v0.1.0", path: "smtp" }, caps: [] }
        Dep { name: "smtp.net", source: .Git { url: "https://github.com/Miskoto/blood-smtp.git", tag: "v0.1.0", path: "smtp/net" }, caps: [.Clock, .Fs, .Net, .Random] }
```

## Обработчик

```blood
pub layer Site(move views: web.Views, move schema: jsonschema.Schema): http.App {
    fn routes(mut b: http.RouterBuilder) fails { http.RouteConflict } {
        b.add(.Get, "/", 0)?
        b.add(.Post, "/api/notes", 1)?
    }

    fn handle(mut req: http.Request) -> http.Response {
        // 404, 405 и 403 на межсайтовый POST — до любого кода обработчика.
        if web.precheck(req) is .Some(answer) { return answer }
        try {
            match req.route_id() {
                0 => views.page("layout", page_data()),
                _ => {
                    // 415, 400 или 422 возвращаются готовыми ответами; `note` прошла схему.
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

На тело, нарушающее схему, приходит такой ответ, и ничего не нужно писать руками:

```
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json

{"title":"Unprocessable Content","status":422,"detail":"the body does not match its schema",
 "errors":[{"instance":"/title","keyword":"#/properties/title/minLength","message":"shorter than 1 characters"},
           {"instance":"/admin","keyword":"#/additionalProperties","message":"property `admin` is not allowed"}],
 "truncated":false}
```

В [`example/`](example) — целый сайт: страница, форма с загрузкой файла и JSON API. Запуск: `blood run example.main`, затем откройте http://localhost:8080/.

## Письмо со ссылкой для сброса пароля

```blood
fn mailer() -> web.Mailer needs { std.sys.Env } {
    web.Mailer {
        from: smtp.Address.named("Shop", "shop@example.com"),
        base_url: "https://shop.example.com",                  // ссылки строятся отсюда, а не из Host
        server: smtp.net.Server { host: "smtp.example.com" },  // 587, STARTTLS
        config: smtp.Config {
            helo_name: "shop.example.com",
            auth: .Some(smtp.Credentials { user: "shop@example.com", password: std.sys.Env.var("SMTP_PASSWORD") ?? "" }),
        },
    }
}

/// В `views` есть `reset.txt` и `reset.html`: `Reset your password: {{link}}`.
fn reset_letter(mailer: web.Mailer, views: web.Views, tokens: web.Tokens, user_id: str, email: str, password_hash: str, now_secs: i64) -> smtp.Message needs { std.sys.Random, std.sys.Clock } fails { web.MailError } {
    let scope = web.TokenScope { purpose: "reset", subject: user_id.clone(), state: password_hash.clone() }
    let link = mailer.link("/reset/${user_id}/${tokens.make(scope, now_secs)}") ?? ""
    let data = std.json.Value.parse("{\"link\": ${std.json.encode(link)}}") ?? std.json.Value.Null
    mailer.letter(views, "reset", data, smtp.Address.new(email), "Password reset")?
}
```

Отправка — `mailer.send(letter)?`. Когда ссылку открывают, `tokens.check(token, scope, now_secs)` с текущим хэшем пароля пользователя говорит, годится ли она ещё. После смены пароля — уже нет.

## Сессии, почта и лимиты в одном сервере

`SessionStore`, `Outbox` и `Throttle` общие для всех запросов, поэтому они линейные: слой забирает свою ссылку через `move` в `let` и освобождает её в `defer`. Почтовый обработчик работает в `fork` рядом с сервером.

```blood
layer Site(move given_sessions: web.SessionStore, move given_outbox: web.Outbox): http.App needs { std.sys.Random, std.sys.Clock } {
    let sessions: web.SessionStore = move given_sessions
    defer web.SessionStore.release(move sessions)
    let outbox: web.Outbox = move given_outbox
    defer web.Outbox.release(move outbox)

    fn routes(mut b: http.RouterBuilder) fails { http.RouteConflict } {
        b.add(.Get, "/me", 0)?
    }
    fn handle(mut req: http.Request) -> http.Response {
        if web.precheck(req) is .Some(answer) { return answer }
        let now = std.time.wall_ns() / 1000000000
        match sessions.read(req, now) {
            .Some(s) => http.Response.text(200, s.user),
            .None => web.problem(401, "сначала войдите"),
        }
    }
}

pub fn main() fails { web.WeakSecret } {
    provide { std.sys.Host, std.tasks.PoolTasks } {
        let secret = std.bytes.of_str(std.sys.Env.var("SESSION_SECRET") ?? "")
        let sessions = web.SessionStore.new(secret.view_of())?
        let (outbox, worker) = web.mail_queue()
        let m = mailer()   // до fork: задача не может читать окружение
        scope {
            let mail = fork { worker.run(m) }
            let served: Option<()> = provide { Site(sessions.share(), outbox.share()) } { try http.serve(8080) }
            outbox.close()      // the worker sends what is queued, then stops
            let _ = mail.join_ok()
            worker.release()
            outbox.release()
            sessions.release()
            if served.is_none() { std.sys.Stdio.eprintln("the server could not start") }
        }
    }
}
```

## API

| | |
|---|---|
| `json_body(req, schema) -> std.json.Value` | Тело как JSON, который принимает схема. |
| `typed_body<T>(req, schema) -> T` | То же, затем разбор в `T`. |
| `upload(req, limits = multipart.Limits {}) -> Vec<multipart.Part>` | Тело `multipart/form-data` в пределах лимитов. Перед сохранением файла вызывайте `part.safe_filename()`. |
| `Views.new(files: [(name, source)]) -> Views` | Компилирует все шаблоны при старте. Каждый может включать другие как partials: `{{>header}}`. |
| `views.page(name, data, status = 200) -> http.Response` | HTML-страница с заголовками `secure`. |
| `views.render(name, data) -> str` | Только HTML. |
| `static_file(req, root, rel, options = http.FileOptions {}) -> http.Response` | Файл из `root` для маршрута с хвостом (`/static/*path`) через `http.serve_file`: диапазоны, `ETag`, `304`, символические ссылки отвергаются. Всё, что отвергает `safe_segments`, даёт `404`. |
| `safe_join(root, rel) -> Option<str>` | Путь внутри `root`, который называет путь из URL, или `None`. Единственный способ собрать путь к файлу из URL вручную. |
| `precheck(req, policy = OriginPolicy {}) -> Option<http.Response>` | `404`/`405` для несовпавшего запроса, затем проверка источника. |
| `OriginPolicy { trusted, hosts }` | `trusted`: источники, которым всегда можно слать изменяющие запросы. `hosts`: если список не пуст, отвечаем только на эти значения `Host`, на остальные — `400`. |
| `redirect(target, fallback = "/") -> http.Response` | `303` на `target`, если это путь на этом сайте, иначе на `fallback`. Для `next=` и `return_to=`. |
| `hsts(response, max_age_secs = 63072000)` | Добавляет `Strict-Transport-Security`. Только для сайта на HTTPS. |
| `Sessions.new(secret)` | Сессии, подписанные `secret`: не меньше 32 случайных байт, хранящихся вне кода. |
| `sessions.start(data, now_secs) -> str` | Значение `Set-Cookie` для новой сессии с `data` (например, id пользователя). Новую сессию заводите при каждом входе. |
| `sessions.read(req, now_secs) -> Option<str>` | Данные сессии или `None`: cookie нет, она подделана или просрочена. |
| `sessions.end() -> str` / `with_cookie(response, set_cookie)` | Значение `Set-Cookie`, которое её завершает; добавление такого значения к ответу. |
| `hash_password(password) -> str` | Argon2id со случайной солью, строка в формате PHC. Хранить нужно её. |
| `verify_password(password, stored) -> bool` / `needs_rehash(stored)` | Проверка за постоянное время; признак того, что сохранённый хэш дешевле нынешней стоимости. |
| `Throttle.per_minute(n, burst)` / `throttle.check(key, now_ns) -> Option<http.Response>` | Лимит частоты на ключ (аккаунт, токен); `429` с `Retry-After`, когда лимит исчерпан. |
| `Mailer { from, base_url, server, config }` | Как сайт отправляет почту. `base_url` (`https://example.com`) — единственная основа для ссылок в письмах. |
| `mailer.letter(views, template, data, to, subject) -> smtp.Message` | Письмо из `<template>.txt` и, если есть, `<template>.html`. Падает с `MailError` до какой-либо отправки. |
| `mailer.link(path) -> Option<str>` | `base_url` + `path`, если `path` — путь на этом сайте. |
| `mailer.send(message) -> smtp.Report` | Доставка через blood-smtp: TLS до любого пароля, один общий таймаут. |
| `Tokens.new(secret)`, `tokens.make(TokenScope { purpose, subject, state }, now_secs, max_age_secs = 3600) -> str`, `tokens.check(token, scope, now_secs) -> bool` | Подписанные одноразовые токены для ссылок в письмах: сброс пароля, подтверждение адреса. |
| `SessionStore.new(secret)` | Сессии на сервере. Поля: `name` (`__Host-sid`), `max_age_secs` (7 дней), `idle_secs` (1 день), `max_sessions` (100 000). |
| `store.start(user, data, now_secs) -> str` / `store.read(req, now_secs) -> Option<Session>` | Новая сессия под свежим случайным id, в виде значения `Set-Cookie`; сессия, которую несёт запрос. |
| `store.end(req) -> str` / `store.end_user(user) -> u64` | Завершает одну сессию на сервере или все сессии пользователя. |
| `mail_queue(capacity = 1000) -> (Outbox, MailWorker)` | Почтовый ящик для обработчиков и задача, которая его разбирает. |
| `outbox.post(letter) -> bool` / `outbox.stats()` / `outbox.close()` | Ставит письмо в очередь без ожидания (`false`, если очередь полна или закрыта); счётчики; больше писем не будет. |
| `worker.run(mailer, attempts = 3, retry_ms = 5000) -> MailStats` | Отправляет, пока ящик не закрыт и не пуст; повторяет только временные сбои (`is_temporary`). |
| `ProxyPolicy { header = "x-forwarded-for", hops = 1 }` / `client_address(req, policy) -> Option<str>` | Адрес клиента, как его сообщает ваш прокси, в каноническом виде. |
| `rate_key(req, policy) -> str` | Ключ для `Throttle`: адрес IPv4, сеть IPv6 `/64` или `"unknown"`. |
| `canonical_ip(text) -> Option<str>` | Одно написание для адреса IPv4 или IPv6, или `None`. |
| `cross_origin_refusal(req, policy) -> Option<http.Response>` | Только проверка источника. |
| `secure(response) -> http.Response` | Добавляет заголовки безопасности, которых ответ не задал сам. |
| `problem(status, detail) -> http.Response` | Ответ `application/problem+json` по RFC 9457. |
| `refuse(status, detail)` | Останавливает обработчик ответом `problem`. |

`json_body`, `typed_body`, `upload` и `refuse` падают с `http.Answered`, так что один `catch` в конце обработчика отправляет любой отказ.

### Что и когда отвечается

| | Статус |
|---|---|
| `Content-Type` не `application/json` и не `+json` (JSON) или не `multipart/form-data` (загрузка) | `415` |
| Тело не UTF-8, не JSON или с повтором ключа в объекте | `400` |
| Загрузка кривая или неоднозначная (см. blood-multipart) | `400` |
| Загрузка больше лимита | `413` |
| JSON нарушает схему; в `errors` перечислено каждое нарушение | `422` |
| JSON принят схемой, но не помещается в `T` | `422` |
| Запрос, который может что-то изменить, пришёл с другого сайта | `403` |
| `Host` не из `OriginPolicy.hosts`, если этот список задан | `400` |
| Ключ превысил лимит частоты, с `Retry-After` | `429` |
| Страницы нет или она не выводится. В теле только это, так что о шаблоне ничего не утекает | `500` |

## Безопасно по умолчанию

- **Подделка межсайтовых запросов закрыта без токенов.** Алгоритм тот же, что у `CrossOriginProtection` в Go 1.25:
  - `GET`, `HEAD` и `OPTIONS` проходят;
  - любой другой метод проходит, только если `Sec-Fetch-Site` равен `same-origin` или `none`;
  - без этого заголовка — только если `Origin` называет тот же хост, что и `Host`;
  - запрос без обоих заголовков тоже проходит: он не из браузера, значит, нет cookie, которыми можно злоупотребить;
  - источники из `OriginPolicy { trusted: ["https://admin.example.com"] }` проходят всегда.
- **Заголовки безопасности на каждом ответе** от `secure`, `page`, `problem` и `precheck`, каждый — только если приложение не задало свой:
  - `Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self'`;
  - `X-Content-Type-Options: nosniff`;
  - `X-Frame-Options: DENY`;
  - `Referrer-Policy: strict-origin-when-cross-origin`;
  - `Cross-Origin-Opener-Policy: same-origin`.
- **По URL не добраться до файла за пределами папки.** Классика — `/images/../../index.php`: CDN или фреймворк «приводит путь в порядок», и приложение отдаёт собственный исходный код. `safe_join` и `static_file` такой путь отвергают, а не исправляют, как `filepath.IsLocal` в Go и `safe_join` в Werkzeug. Путь режется на сегменты и раскрывается один раз, и каждый сегмент обязан быть простым именем. Отвергаются:
  - `.`, `..` и пустые сегменты;
  - `\`, `:` (диски, потоки NTFS вроде `a.php::$DATA`) и `;` (`..;/` в Tomcat);
  - управляющие байты и NUL;
  - кривые экранирования и экранирования не в UTF-8 (overlong `%c0%af`), а также `%`, оставшийся после одного раскрытия (`%252e%252e%252f`);
  - `.` или пробел в конце, которые Windows отбрасывает;
  - имена устройств Windows.

  Тесты пробуют 64 известных способа выйти из папки, а фаззинг строит случайные. Роутер Blood сам отвергает `..` и `%2F` в пути запроса, но параметры отдаёт нераскрытыми, так что двойное раскрытие вручную вернуло бы `../`. Чего пока нет: защиты от подмены символической ссылки внутри папки прямо во время запроса. Для этого в `std` Blood нужен `open_at`, как в `os.Root` из Go 1.24; `http.serve_file` пишет о том же ограничении.
- **Сессию нельзя подделать или продлить.** В cookie лежат данные и срок, подписанные ключевым BLAKE3 (`http.Cookie.sign`) и сравниваемые за постоянное время. Cookie называется `__Host-session`, поэтому браузер примет её только с `Secure`, `Path=/` и без `Domain`, и соседний поддомен не сможет её подсунуть. Выставлены `HttpOnly` и `SameSite=Lax`. Секрет короче 32 байт отвергается при запуске. Одно ограничение стоит знать: завершение сессии стирает cookie в браузере, но украденная копия остаётся действительной до конца срока, как у любой cookie, которая не хранится на сервере. Где это важно, делайте `max_age_secs` коротким.
- **Пароли хэшируются Argon2id** со стоимостью, которую рекомендует OWASP (19 МиБ, 2 прохода). Пароли длиннее 1 КиБ отвергаются, чтобы формой входа нельзя было занять сервер. Сохранённый хэш читается с ограничением стоимости, так что тот, кто может править таблицу пользователей, не заставит каждый вход считать гигабайт.
- **Лимиты частоты на ключ** останавливают подбор паролей и флуд. По умолчанию отслеживается не больше 100 000 ключей, так что поток новых ключей не забьёт память.
- **Только ваши имена хоста, только ваши редиректы.** Если задан `OriginPolicy.hosts`, запрос с любым другим `Host` отвергается, как `ALLOWED_HOSTS` в Django: ссылку, собранную из `Host` (например, в письме для сброса пароля), нельзя направить на чужой сайт. `redirect` отправляет `//evil.example`, `/\evil.example`, `https://...`, `javascript:` и всё с управляющим байтом на запасной адрес, как `url_has_allowed_host_and_scheme` в Django.
- **Ссылку в письме нельзя направить на чужой сайт.** Ссылка для сброса пароля, собранная из `Host` запроса, ведёт туда, куда укажет `Host` злоумышленника, и токен жертвы уходит вместе с ней. Ссылки строятся только из `Mailer.base_url`, а он должен быть ровно `http(s)://host[:port]`; `link` принимает только путь на этом сайте.
- **Токен из ссылки работает один раз.** `tokens.make(TokenScope { purpose: "reset", subject: user_id, state: password_hash }, now)` подписывает назначение, пользователя, срок и состояние, которое меняется при использовании токена. После смены пароля тот же токен уже не проходит, как токены сброса пароля в Django. Токен для одного назначения не годится для другого, состояние в нём не видно, а каждое поле предварено длиной, чтобы одно не могло «перетечь» в другое.
- **Письмо не может внедрить заголовки.** blood-smtp отвергает переводы строк в темах и именах и всё, кроме простого адреса, а `letter` проверяет письмо целиком, прежде чем вернуть его. HTML-часть экранируется как страница, текстовая показывает данные как есть.
- **Сессии на сервере завершаются, когда вы скажете.** В cookie `__Host-sid` лежит только случайный 32-байтный id, подписанный, чтобы угаданные id отвергались даром. Выход удаляет сессию на сервере, так что украденная копия cookie сразу перестаёт работать, а `end_user` завершает все сессии пользователя после смены пароля. Сессия заканчивается после `idle_secs` без запросов и после `max_age_secs` при любой активности, как требует шпаргалка OWASP по сессиям. `start` всегда заводит новый id, так что подсунутый до входа id никогда не станет id вошедшего пользователя. Хранилище держит не больше `max_sessions`; когда оно полно, сначала уходят истёкшие сессии, затем та, что простаивала дольше всех.
- **Почта никогда не задерживает запрос.** `outbox.post` возвращается сразу и даёт `false`, если очередь полна, так что лавина регистраций не забьёт память. Обработчик повторяет только сбои, которые могут пройти (нет соединения, таймаут, `4xx`), и не долбит отвергнутый адрес.
- **Адрес клиента нельзя подделать со стороны клиента.** В `X-Forwarded-For` каждый прокси дописывает адрес, который видел, поэтому клиент стоит в `hops` позициях справа, а всё, что написал сам клиент, оказывается левее и игнорируется. Так работает `trust proxy` с числом прокси в Express. Записи, которые не являются простыми адресами, отвергаются, а у каждого адреса одно написание, так что `2001:DB8::1` и `2001:db8:0:0:0:0:0:1` считаются одним. `rate_key` ограничивает IPv6 по `/64`, потому что у одного дома или телефона обычно целая `/64`.
- **Страницы экранируются.** `{{x}}` безопасен в тексте и в атрибутах с любыми кавычками. У каждого вывода есть лимиты на размер результата и объём работы, поэтому ни шаблон, ни данные запроса не заставят его идти вечно.
- **Тело подчиняется схеме.** Валидатор ничего не скачивает, выполняет любой шаблон за линейное время и на лимитах глубины и шагов отвечает «невалидно». Числа он сравнивает точно.
- **У загрузок есть лимиты:** по умолчанию 10 МиБ на файл и 32 МиБ на тело. Сначала действует лимит тела самого сервера. Неоднозначные тела отвергаются, как и расходящиеся имена файла.
- **Ничто в запросе не роняет сервер.** Trap в обработчике Blood останавливает весь сервер. Три библиотеки внизу проверены на это фаззингом, а здешняя склейка только превращает их ошибки в ответы.

## Тесты

```sh
blood pkg lock
blood test web         # 44 теста, сквозных через http.call, без сокета; нативно (нужен LLVM в PATH)
blood test example     # пример-сайт
```

Каждая проверка выше проверена мутацией: если её отключить, падает тест. Пример ещё запускался вживую и проверялся через `curl`.

## Откуда взяты правила

Не из списка дыр. Каждая часть повторяет то, что известный фреймворк делает по умолчанию, а тесты проверяют результат:

| Здесь | Откуда |
|---|---|
| Проверка межсайтовых запросов | Go 1.25 `http.CrossOriginProtection` |
| Пути из URL | Go `filepath.IsLocal`, Werkzeug `safe_join` |
| Разрешённые хосты, безопасные редиректы | Django `ALLOWED_HOSTS`, `url_has_allowed_host_and_scheme` |
| Заголовки безопасности | helmet (Express), Django `SecurityMiddleware` |
| Сессии в подписанных cookie | сессии Rails и Flask, префикс `__Host-` из RFC 6265bis |
| Пароли | OWASP Password Storage Cheat Sheet (Argon2id) |
| Токены сброса и подтверждения | Django `PasswordResetTokenGenerator` |
| Сессии на сервере, простой и абсолютный таймауты, новый id при входе | OWASP Session Management Cheat Sheet |
| Адрес клиента от прокси по числу прокси | Express `trust proxy`, MDN о `X-Forwarded-For` |
| Очередь писем с повтором только временных сбоев | Rails Active Job / Action Mailer `deliver_later`, SMTP `4xx` против `5xx` (RFC 5321) |
| Ссылки в письмах из настроек, а не из `Host` | практика Django с адресом сайта, отчёты о password-reset poisoning |
| Ответы об ошибках | RFC 9457 |

Пока нет:
- **Собственного адреса соединения.** `http` из Blood не отдаёт обработчику адрес собеседника, хотя `std.os.peer_addr` существует. Пока этого нет, `client_address` доверяет заголовку прокси, так что порт приложения должен быть доступен только через ваш прокси, а прокси должен задавать заголовок, а не добавлять вторую строку (`header` читает первую).
- **Сессии и очередь писем живут в памяти.** Они не переживают перезапуск и не общие для нескольких процессов. Письмо, оставшееся в очереди при остановке процесса, теряется.
- Потоковой загрузки больше лимита тела сервера.

## Лицензия

MIT, см. [LICENSE](LICENSE).
