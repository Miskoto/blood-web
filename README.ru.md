# blood-web

[English](README.md) · **Русский**

То, что нужно веб-приложению поверх встроенного HTTP-сервера `http` из [Blood](https://github.com/anomalyco/blood). Всё безопасно по умолчанию:

- JSON-тела, проверенные по JSON Schema;
- загрузка файлов;
- HTML-страницы из шаблонов Mustache;
- защита от подделки межсайтовых запросов (CSRF);
- заголовки безопасности.

Набор стоит на трёх библиотеках: [blood-jsonschema](https://github.com/Miskoto/blood-jsonschema), [blood-multipart](https://github.com/Miskoto/blood-multipart) и [blood-mustache](https://github.com/Miskoto/blood-mustache).

Идея такая: правила для запроса живут в схеме и шаблоне, которые может написать и прочитать человек или ИИ. Обработчик видит только запросы, прошедшие все проверки, а каждый отказ — уже готовый ответ.

> **Статус: 0.1, pre-alpha.** `http` берётся из Blood, а его TLS и криптографию авторы называют непроверенными и не для продакшена.

## Установка

```blood
Package {
    name: "app"
    caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
    deps: [
        Dep { name: "web", source: .Git { url: "https://github.com/Miskoto/blood-web.git", tag: "v0.1.1", path: "web" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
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

Затем выполните `blood pkg lock`. `grants` дают пакетам Blood `schedule`, `tls` и `tls.io` тот доступ, который нужен `http`. `multipart` и `mustache` подключайте так же, если вызываете их напрямую.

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
- **Страницы экранируются.** `{{x}}` безопасен в тексте и в атрибутах с любыми кавычками. У каждого вывода есть лимиты на размер результата и объём работы, поэтому ни шаблон, ни данные запроса не заставят его идти вечно.
- **Тело подчиняется схеме.** Валидатор ничего не скачивает, выполняет любой шаблон за линейное время и на лимитах глубины и шагов отвечает «невалидно». Числа он сравнивает точно.
- **У загрузок есть лимиты:** по умолчанию 10 МиБ на файл и 32 МиБ на тело. Сначала действует лимит тела самого сервера. Неоднозначные тела отвергаются, как и расходящиеся имена файла.
- **Ничто в запросе не роняет сервер.** Trap в обработчике Blood останавливает весь сервер. Три библиотеки внизу проверены на это фаззингом, а здешняя склейка только превращает их ошибки в ответы.

## Тесты

```sh
blood pkg lock
blood test web         # 15 тестов, сквозных через http.call, без сокета; нативно (нужен LLVM в PATH)
blood test example     # пример-сайт
```

Каждая проверка выше проверена мутацией: если её отключить, падает тест. Пример ещё запускался вживую и проверялся через `curl`.

Пока нет: отправки почты (blood-smtp опубликован, подключить его — следующий шаг), сессий и потоковой загрузки больше лимита тела сервера.

## Лицензия

MIT, см. [LICENSE](LICENSE).
