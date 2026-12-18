# Firebird MCP Server

MCP (Model Context Protocol) сервер на Java 11 для работы с базой данных **Firebird**.
Позволяет LLM-клиентам (Koda, Claude Desktop, Cursor и другие) читать и изменять данные в Firebird через стандартизированный JSON-RPC 2.0 интерфейс.

## Совместимость с версиями Firebird и диалектами

| Версия Firebird | Поддержка | Примечания |
|---|---|---|
| **Firebird 2.5** | частично | Работает через Jaybird, но не тестировалась. MON$-мониторинг ограничен. |
| **Firebird 3.0** | ✅ полная | Целевая версия. Все инструменты работают. |
| **Firebird 4.0** | ✅ полная | Диалект 1 устарел (deprecated) — рекомендуется `dialect = 3`. Аутентификация: возможен `Legacy_Auth` для старых учётных записей. |
| **Firebird 5.0** | ✅ полная | Как FB4. Расширен MON$ — `sql_explain` получает больше данных. |

### SQL-диалекты

Диалект задаётся в `mcp-config.ini` и передаётся драйверу Jaybird:

```ini
[database]
dialect = 1   ; 0 = Interop, 1 = старый стандарт, 3 = современный
```

| Диалект | Особенности для агента |
|---|---|
| **0 (Interop)** | Наследие dBASE/FoxPro. Практически не используется. |
| **1** | Нет BOOLEAN (SMALLINT 0/1); **DATE — синоним TIMESTAMP** (CAST AS DATE время не отсекает, литерал `DATE '...'` запрещён); нет BIGINT/INT128/DECFLOAT; нет `LENGTH()` (только `CHAR_LENGTH`); имена только ВЕРХНЕГО регистра; пустая строка = NULL. |
| **3** | Есть BOOLEAN; DATE и TIMESTAMP — **разные** типы (в UNION требуют приведения); имена чувствительны к регистру в кавычках; полноценный BIGINT/VARCHAR(32765). |

**Важно:** код сервера НЕ содержит жёстких ограничений по диалекту —
все запросы к системным таблицам (RDB$RELATIONS, RDB$PROCEDURES и др.)
универсальны для диалектов 0/1/3. Различия проявляются только в SQL,
который пишет LLM-агент, — для этого предусмотрены отдельные skills
(см. `.koda/skills/`).

Диалект передаётся агенту программно, а не только через skills:
`serverInfo.sqlDialect` в ответе `initialize` и хвост описаний
`sql_query` / `sql_execute` / `sql_explain` / `sql_create_*`
(формируется `ToolSupport.dialectNote()` из `[database] dialect`).
Поэтому при смене диалекта в конфиге описания инструментов обновляются
автоматически — править тексты в коде не нужно.

### Особенности перехода FB3 → FB4/FB5

1. **Аутентификация**: FB4+ использует Srp256. Если учётная запись
   создавалась на FB3, может понадобиться в `firebird.conf`:
   `AuthServer = Srp, Legacy_Auth` или пересоздание пользователя.
   Jaybird 5.x оба метода поддерживает.
2. **Диалект 1** в FB4/5 работает, но сервер пишет предупреждения —
   для новых баз используйте `dialect = 3`.
3. **Код сервера менять не нужно** — только параметры конфига.

## Возможности

| Инструмент | Описание |
|---|---|
| `sql_query` | Выполнение SELECT-запросов. Только чтение. |
| `sql_execute` | Выполнение DML/DDL (INSERT, UPDATE, DELETE, CREATE TABLE, ALTER, DROP, EXECUTE PROCEDURE). |
| `sql_list_tables` | Список пользовательских таблиц из RDB$RELATIONS. |
| `sql_list_procedures` | Список хранимых процедур из RDB$PROCEDURES. |
| `sql_describe_table` | Структура таблицы: колонки, типы, размеры, NOT NULL, DEFAULT. |
| `sql_describe_procedure` | Параметры процедуры: входные/выходные, имена, типы. |
| `sql_execute_procedure` | Вызов процедуры с параметрами, возврат RESULT SET. |
| `sql_explain` | Валидация SELECT без возврата данных + план выполнения. |
| `sql_create_procedure` | Обёртка CREATE OR ALTER PROCEDURE. |
| `sql_create_view` | Обёртка CREATE OR ALTER VIEW. |
| `sql_create_trigger` | Обёртка CREATE OR ALTER TRIGGER (BEFORE/AFTER, INSERT/UPDATE/DELETE). |

### Рекомендуемый рабочий порядок для LLM

1. `sql_list_tables` — что есть в базе;
2. `sql_describe_table` — структура нужных таблиц (КОЛОНКИ И ТИПЫ);
3. `sql_explain` — проверка сложного запроса перед выполнением;
4. `sql_query` / `sql_execute` — выполнение.

## Архитектура

```
myMCPService/
├── pom.xml                          — Maven: Jaybird 5.0.13.java11, Gson 2.10.1, Logback
├── mcp-config.ini                   — Основной конфигурационный файл (INI)
├── README.md                        — Полная документация
├── .gitignore
└── src/main/
    ├── java/
    │   └── mcp/
    │       ├── Main.java            — Точка входа, загрузка конфига, запуск транспорта
    │       ├── McpServer.java       — Ядро: JSON-RPC 2.0 маршрутизация
    │       ├── HttpServer.java      — HTTP/SSE транспорт (com.sun.net.httpserver)
    │       ├── IniReader.java       — Парсер INI-файлов (без внешних зависимостей)
    │       ├── SqlSafety.java       — Валидатор SQL: инъекции, лимиты, политики [security]
    │       ├── db/
    │       │   └── FirebirdDb.java  — Слой доступа к Firebird (JDBC, Jaybird)
    │       └── tools/
    │           ├── Tool.java
    │           ├── SqlReadTool.java
    │           ├── SqlWriteTool.java
    │           ├── SqlProcedureTool.java
    │           ├── SqlExecuteProcedureTool.java
    │           ├── SqlListTablesTool.java
    │           ├── SqlListProceduresTool.java
    │           ├── SqlDescribeTableTool.java
    │           ├── SqlDescribeProcedureTool.java
    │           ├── SqlExplainTool.java
    │           ├── SqlCreateViewTool.java
    │           └── SqlCreateTriggerTool.java
    └── resources/
        ├── application.properties   — Обратная совместимость (properties-формат)
        └── logback.xml              — Логирование (в STDERR!)
```

## Поддерживаемые транспорты

### 1. Stdio (по умолчанию)
JSON-RPC сообщения передаются через stdin/stdout.
Подходит для MCP-клиентов (Koda, Claude Desktop, Cursor, VS Code и др.).

Каждый запрос — одна строка JSON. Ответ — одна строка JSON.

### 2. HTTP / SSE
Встроенный HTTP-сервер (без внешних зависимостей, чистый JDK 11).

| Эндпоинт | Метод | Описание |
|---|---|---|
| `/mcp` | POST | Streamable HTTP: JSON-RPC запрос в теле, ответ в теле. |
| `/sse` | GET  | Server-Sent Events: клиент получает endpoint и keepalive. |
| `/health` | GET | Проверка живости: `{"status":"ok"}`. |

## Установка

### Требования
- **Java 11** (OpenJDK или Oracle JDK)
- **Maven 3.6+**
- **Firebird 3.x** (локально или удалённо)
- Драйвер **Jaybird 5.x** (подключается через Maven)

### Сборка

```bash
cd D:\PROJECTS\test\myMCPService

# Сборка jar с зависимостями (maven-shade-plugin)
set JAVA_HOME=C:\Program Files\Java\jdk-11.0.13.8-hotspot
set PATH=%JAVA_HOME%\bin;%PATH%
mvn clean package

# Итоговый файл: target/firebird-mcp-server.jar (~15-20 MB с shaded зависимостями)
```

## Запуск

### Stdio-режим (для MCP-клиентов)

```bash
# Конфиг в mcp-config.ini рядом с jar
java -jar target/firebird-mcp-server.jar

# Или с явным заданием конфига
java -jar target/firebird-mcp-server.jar -Dconfig.file=C:\my\mcp-config.ini

# С паролями через переменные окружения (переопределяют INI)
DB_USER=MYUSER DB_PASSWORD=secret java -jar target/firebird-mcp-server.jar
```

### HTTP-режим

```bash
# В mcp-config.ini секция [server]: transport = http
# Затем запустить:
java -jar target/firebird-mcp-server.jar
```

## Конфигурация

### Основной конфиг: `mcp-config.ini`

Расположите файл `mcp-config.ini` рядом с jar-файлом.
Путь можно указать явно через системное свойство: `-Dconfig.file=C:\path\to\mcp-config.ini`

Подробное описание всех параметров — в комментариях внутри файла `mcp-config.ini.example`.

### Источники конфигурации (по возрастанию приоритета)

1. **Значения по умолчанию** (в коде `Main.Config`)
2. **mcp-config.ini** — основной пользовательский конфиг (рядом с jar)
3. **application.properties** (classpath / внешний) — обратная совместимость,
   применяется ТОЛЬКО если mcp-config.ini отсутствует
4. **Переменные окружения** (высший приоритет)

### Переменные окружения

| Переменная | По умолчанию | Описание |
|---|---|---|
| `DB_HOST` | `localhost` | Хост Firebird Server |
| `DB_PORT` | `3050` | Порт Firebird |
| `DB_PATH` | `B:\bdtest\TESTBASE.FDB` | Путь к .FDB файлу |
| `DB_USER` | `SYSDBA` | Пользователь БД |
| `DB_PASSWORD` | `masterkey` | Пароль (задавайте через env!) |
| `TRANSPORT` | `stdio` | `stdio` или `http` |
| `HTTP_PORT` | `8080` | Порт HTTP-транспорта |
| `HTTP_HOST` | `0.0.0.0` | Интерфейс HTTP-транспорта |

## Примеры вызова

### Инициализация

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "initialize",
  "params": {}
}
```

### Получить список инструментов

```json
{
  "jsonrpc": "2.0",
  "id": "2",
  "method": "tools/list"
}
```

### Выполнить SELECT

```json
{
  "jsonrpc": "2.0",
  "id": "3",
  "method": "tools/call",
  "params": {
    "name": "sql_query",
    "arguments": {
      "query": "SELECT FIRST 5 RDB$RELATION_NAME FROM RDB$RELATIONS"
    }
  }
}
```

### Выполнить INSERT

```json
{
  "jsonrpc": "2.0",
  "id": "4",
  "method": "tools/call",
  "params": {
    "name": "sql_execute",
    "arguments": {
      "query": "INSERT INTO MY_TABLE (ID, NAME) VALUES (1, 'test')"
    }
  }
}
```

### Создать хранимую процедуру

```json
{
  "jsonrpc": "2.0",
  "id": "5",
  "method": "tools/call",
  "params": {
    "name": "sql_create_procedure",
    "arguments": {
      "name": "P_TEST",
      "parameters": "IN_ID INTEGER",
      "returns": "OUT_NAME VARCHAR(100)",
      "body": "SELECT FIRST 1 NAME FROM MY_TABLE WHERE ID = :IN_ID INTO :OUT_NAME"
    }
  }
}
```

## Безопасность

Сервер включает централизованный валидатор `SqlSafety` и защитные лимиты,
настраиваемые в секции `[security]` файла `mcp-config.ini`.

### Защита от инъекций и злоупотреблений

| Мера | Инструменты | Описание |
|---|---|---|
| **Разделение read/write** | sql_query / sql_execute | `sql_query` принимает только SELECT; запись — только через `sql_execute`. |
| **Блокировка множественных инструкций** | sql_query, sql_execute | `;` вне PSQL-блоков BEGIN...END блокируется (тело триггеров/процедур не затрагивается). |
| **Удаление комментариев** | sql_query, sql_execute | `--` и `/* */` удаляются до проверок — предотвращает обфускацию. |
| **safeObjectName** | sql_describe_table, sql_describe_procedure, sql_execute_procedure, sql_create_procedure/view/trigger | Имена объектов проверяются по regex `^[A-Za-z_][A-Za-z0-9_$]{0,30}$` — исключает SQL-инъекцию через конкатенацию. |
| **safeParamDeclaration** | sql_create_procedure | Строки parameters/RETURNS допускают только идентификаторы, типы, запятые и скобки. |
| **Детект ?-параметров** | sql_query, sql_execute, sql_explain | JDBC-плейсхолдеры `?` вне строковых литералов блокируются с понятной подсказкой — сервер исполняет SQL буквально. |
| **Опасные паттерны** | sql_query, sql_execute, PSQL-тела | xp_cmdshell, sp_executesql, sysobjects, pg_sleep, benchmark(, waitfor delay, load_file(, into outfile/dumpfile — все заблокированы. |
| **WHERE у UPDATE/DELETE** | sql_execute | По умолчанию `require_where = true` — массовые операции блокируются. |
| **block_ddl / block_drop** | sql_execute, sql_create_* | Полная блокировка DDL или только DROP (конфигурируемо, по умолчанию разрешено). |

### Защитные лимиты

| Параметр | По умолчанию | Описание |
|---|---|---|
| `query_timeout_sec` | `60` | `Statement.setQueryTimeout()` + watchdog-таймер (`Statement.cancel()`) — прерывает зависшие запросы (Full Table Scan, декартово произведение). `0` — отключить (не рекомендуется). |
| `max_query_rows` | `10000` | `Statement.setMaxRows()` — ограничение выборки SELECT на уровне драйвера. Результат содержит `truncated: true`, если обрезан. |
| `max_proc_rows` | `1000` | Лимит строк результата хранимой процедуры (RETURNS). |

### Пример секции [security] в mcp-config.ini

```ini
[security]
query_timeout_sec = 60
block_ddl = false
block_drop = false
require_where = true
```

### Прочее

| Мера | Описание |
|---|---|
| **Пароли в env** | Рекомендуется передавать DB_PASSWORD через переменную окружения, не хранить в файле. |
| **Логи в stderr** | Все логи пишутся в STDERR (logback target=System.err). STDOUT чист для протокольного JSON. |
| **mcp-config.ini в .gitignore** | Файл с паролями не попадает в репозиторий; в git — только `mcp-config.ini.example`. |

## Логирование

- **stdout** — только JSON-RPC протокольные сообщения (в stdio-режиме).
- **stderr** — все логи (logback ConsoleAppender с target=System.err).
- **Файл** — `logs/firebird-mcp-server.log` (ротация 1 МБ, до 30 файлов, суммарно до 100 МБ).

## Структура ответов

### Успешный результат инструмента

```json
{
  "jsonrpc": "2.0",
  "id": "3",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"columns\":[\"RDB$RELATION_NAME\"],\"rows\":[{\"RDB$RELATION_NAME\":\"USERS\"}],\"rowCount\":1}"
      }
    ],
    "isError": false
  }
}
```

### Ошибка инструмента (возвращается как result с isError=true)

```json
{
  "jsonrpc": "2.0",
  "id": "4",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "SQL error: Dynamic SQL Error, SQL error code = -104, Invalid token"
      }
    ],
    "isError": true
  }
}
```

### Ошибка протокола (JSON-RPC error)

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "error": {
    "code": -32601,
    "message": "Method not found: unknown_method"
  }
}
```

## Зависимости

| Зависимость | Версия | Назначение |
|---|---|---|
| `jaybird` | 5.0.13.java11 | JDBC-драйвер Firebird (Jaybird) |
| `gson` | 2.10.1 | JSON-сериализация/десериализация |
| `slf4j-api` | 2.0.9 | API логирования |
| `logback-classic` | 1.4.14 | Реализация логирования |

## Skills для Koda (инструкции для ИИ-агента)

В каталоге `.koda/skills/` лежат skill-инструкции, которые подсказывают
LLM-агенту особенности SQL-диалектов и версий Firebird. Агент подхватывает
их автоматически при совпадении запроса с описанием skill.

| Skill | Когда используется |
|---|---|
| `firebird3-mcp-server` | Firebird 3 + **диалект 1** (нет BOOLEAN, FIRST/SKIP, ВЕРХНИЙ регистр) |
| `firebird-dialect3-mcp-server` | Любой FB 3–5 с **диалектом 3** (BOOLEAN, TIMESTAMP, IDENTITY, регистр в кавычках) |
| `firebird4-mcp-server` | Firebird **4.0**: PSQL-пакеты, IDENTITY, аутентификация Srp256/Legacy_Auth |
| `firebird5-mcp-server` | Firebird **5.0**: security2.fdb, WireCrypt, JSON_VALUE, расширенный MON$ |

Каждый skill содержит раздел **«Запрещённый синтаксис (частые ошибки)»**
(нет `CREATE TABLE IF NOT EXISTS`, нет `LIMIT`, `?`-плейсхолдеры запрещены,
UPDATE/DELETE только с WHERE) и раздел **«Безопасность»** с описанием
автоматических блокировок сервера — это снижает число ошибочных запросов агента.

### Как выбрать skill

1. Определите версию сервера: `SELECT RDB$GET_CONTEXT('COMMON', 'ENGINE_VERSION') FROM RDB$DATABASE`
2. Определите диалект базы: `SELECT RDB$CHARACTER_SET_NAME FROM RDB$DATABASE` — косвенно; точнее — по типу старых таблиц (`sql_describe_table`) или по `gbak -M` вне сервера.
3. Подключите нужный skill перезапуском Koda (`/skills reload`).

Все четыре skill описывают один и тот же набор из 11 инструментов MCP —
различаются только правила генерации SQL (BOOLEAN vs 0/1, FIRST vs LIMIT-стиль,
IDENTITY vs GEN_ID+триггер, PSQL-пакеты и т.п.).

## Возможные расширения

- Поддержка нескольких баз данных (multi-datasource)
- Кэширование метаданных (список таблиц/колонок)
- Поддержка транзакций для DML-операций (ROLLBACK)
- WebSocket-транспорт вместо HTTP
- Аутентификация через API-токен для HTTP-режима
- Rate limiting для запросов

## Лицензия

MIT
