# Контракт плагина

Эта страница — для разработчиков, которые делают инструмент (плагин) и хотят запускать
его вместе с остальными. Инструмент объявляет, какие **артефакты** он принимает и какие производит.
Платформа хранит артефакты центрально, выдаёт инструменту локальные копии на время
запуска и забирает результаты. К базе данных платформа инструмент не подключает.

## 1. Что сдавать

Одна папка, для передачи:

```text
my-plugin/
  plugin.json              обязателен
  params.schema.json       необязателен: JSON Schema для параметров
  schemas/                 необязателен: JSON Schema для типов артефактов
    scenario.schema.json
    result.schema.json
  bin/                     программа и всё, что ей нужно
```

Всё необходимое кладите в `bin/`. Во время работы ничего не устанавливать и не
скачивать; сеть — только loopback для локального интерфейса.

## 2. plugin.json

Манифест можно не писать руками: те же поля есть в форме «Добавить плагин», и она
соберёт `plugin.json` сама. Готовый файл тоже можно приложить — его разберут и подставят
значения.

```json
{
  "manifest_version": 1,
  "id": "com.example.flight-report",
  "name": "Flight report",
  "version": "1.0.0",
  "publisher": "Example Lab",
  "description": "Builds a PDF report from a flight log",
  "lifecycle_stages": ["operation"],
  "execution": {
    "mode": "cli",
    "command": ["bin/flight-report", "{run}"]
  },
  "inputs": [
    {
      "name": "flight",
      "artifact_type": "uav.flightlog.dataflash",
      "schema_version": 1,
      "cardinality": "one",
      "format": "binary",
      "required": true
    }
  ],
  "outputs": [
    {
      "name": "report",
      "artifact_type": "uav.flight.report",
      "schema_version": 1,
      "cardinality": "one",
      "format": "binary",
      "required": true
    }
  ],
  "os": ["linux"],
  "resources": {"cpu": 2, "memory_mb": 2048, "timeout_s": 1800}
}
```

| Поле | Значение | Пример |
|---|---|---|
| `id` | Постоянный идентификатор, не переиспользуется | `com.example.flight-report`, `uav-swarm.bpla` |
| `version` | Semver; исправление — это новая версия | `1.0.0`, `1.4.2` |
| `publisher` | Кто выпускает пакет и отвечает за него | `Example Lab`, `UAV Lab` |
| `lifecycle_stages` | Теги навигации: `concept`, `design`, `production`, `operation`, `maintenance`, `retirement` | `["operation"]`, `["design", "operation"]` |
| `execution.mode` | `cli`, `gui_native`, `gui_web` или `manual` (раздел 7) | `cli`, `gui_web` |
| `execution.command` | Массив аргументов, путь от корня пакета, без shell; `{run}` заменяется на путь к дескриптору | `["bin/tool", "{run}"]`, `["run_bpla.bat", "{run}", "--port", "0"]` |
| `inputs[]` | Контракты артефактов, которые инструмент принимает (раздел 3) | `uav-swarm.scenario`, `uav.flightlog.dataflash` |
| `outputs[]` | Контракты артефактов, которые инструмент производит (раздел 4) | `uav-swarm.dataset`, `uav.flight.report` |
| `os` | Что реально поддерживается: `linux`, `windows` | `["linux"]`, `["linux", "windows"]` |
| `resources` | Таймаут соблюдается; CPU и память — по возможности | `{"cpu": 2, "memory_mb": 2048, "timeout_s": 1800}` |

`command` — массив аргументов. Если на Linux и Windows разные файлы, можно передать
объект с ключами `linux` и `windows`:

```json
"command": {
  "linux": ["bin/tool", "{run}"],
  "windows": ["bin/tool.exe", "{run}"]
}
```

`lifecycle_stages` — только теги для поиска и фильтров. Прав доступа они не дают.

Если у инструмента локальный веб-интерфейс, добавьте определение готовности:

```json
"execution": {
  "mode": "gui_web",
  "command": ["bin/tool", "{run}", "--no-open", "--port", "0"],
  "ready": {
    "type": "stdout_regex",
    "pattern": "http://127\\.0\\.0\\.1:(\\d+)/",
    "timeout_s": 120
  }
}
```

## 3. Входы

Вход — это контракт артефакта. Он говорит, какой артефакт нужен инструменту, а не где
лежит файл. Путь платформа разрешает на каждый запуск.

```json
"inputs": [
  {
    "name": "scenario",
    "artifact_type": "uav-swarm.scenario",
    "schema_version": 1,
    "cardinality": "one",
    "format": "json",
    "schema": "schemas/scenario.schema.json",
    "required": false
  }
]
```

| Поле | Значение | Пример |
|---|---|---|
| `name` | Ключ в дескрипторе запуска; уникален внутри входов | `scenario`, `flight` |
| `artifact_type` | Семантический тип; единица совместимости | `uav-swarm.scenario`, `uav.flightlog.dataflash` |
| `schema_version` | Целая версия типа артефакта | `1` |
| `cardinality` | `one` или `many` | `one`, `many` |
| `format` | `json`, `csv`, `text`, `binary` или `directory` | `json`, `directory` |
| `schema` | Необязательный путь к JSON Schema для `format: json` | `schemas/scenario.schema.json` |
| `required` | Можно ли запустить инструмент без этого входа | `true`, `false` |

`cardinality: many` означает набор артефактов одного типа: в дескрипторе будет массив,
у каждого элемента свой путь. `format` описывает один элемент.

Платформа проверяет артефакт по объявленному типу и, если указана, по схеме до запуска.
Обязательный вход должен присутствовать и быть валидным.

## 4. Выходы

Выход — тоже контракт артефакта. Инструмент пишет артефакт по пути из дескриптора, а
платформа после запуска забирает его в центральное хранилище.

```json
"outputs": [
  {
    "name": "result",
    "artifact_type": "uav-swarm.result",
    "schema_version": 1,
    "cardinality": "one",
    "format": "json",
    "schema": "schemas/result.schema.json",
    "required": true
  }
]
```

| Поле | Значение | Пример |
|---|---|---|
| `name` | Ключ в дескрипторе запуска; уникален внутри выходов | `dataset`, `result` |
| `artifact_type` | Семантический тип | `uav-swarm.dataset`, `uav.flight.report` |
| `schema_version` | Целая версия | `1` |
| `cardinality` | `one` или `many` | `one`, `many` |
| `format` | `json`, `csv`, `text`, `binary` или `directory` | `json`, `directory` |
| `schema` | Необязательный путь к JSON Schema для `format: json` | `schemas/result.schema.json` |
| `required` | Считается ли запуск неудачным без этого выхода | `true`, `false` |

- Пишите только по путям выходов из дескриптора.
- Для `format: directory` кладите файлы внутрь указанного каталога.
- Платформа хеширует и проверяет выход, затем сохраняет его. Если обязательный выход
  отсутствует, запуск считается неудачным.

## 5. Дескриптор запуска

На каждый запуск платформа пишет один JSON-файл и подставляет его путь вместо `{run}` в
`command`. `{run}` — заполнитель, а не фиксированный флаг: поставьте его там, где ваша
программа ждёт путь к дескриптору. Это единственный контракт между платформой и
инструментом во время запуска.

```json
{
  "run_id": "run_01JC9Z5Y7C",
  "inputs": {
    "scenario": {
      "artifact_id": "art_01JC9Z3K2Q",
      "artifact_type": "uav-swarm.scenario",
      "schema_version": 1,
      "format": "json",
      "path": "/runs/run_01JC9Z5Y7C/in/scenario.json",
      "sha256": "9f2c..."
    }
  },
  "outputs": {
    "result": {
      "path": "/runs/run_01JC9Z5Y7C/out/result.json",
      "format": "json"
    }
  },
  "params": {"N": 50, "delta": 2.0}
}
```

- Ключи `inputs` — это `name` из манифеста.
- Для `cardinality: many` значение — массив той же формы.
- Ключи `outputs` — это `name` из манифеста.
- `path` — абсолютный путь к локальной копии; он действителен только для этого запуска.
- `params` есть только если в манифесте объявлены параметры.
- Сам файл дескриптора только для чтения.

Инструмент не пишет в центральное хранилище и не знает его учётных данных. Он читает
пути входов и пишет по путям выходов.

## 6. Схемы параметров и результата

Параметры приходят в `params` и уже проверены по `params.schema.json`.

Пример `params.schema.json`:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Flight report parameters",
  "type": "object",
  "properties": {
    "N": {"type": "integer", "minimum": 1, "maximum": 1000},
    "delta": {"type": "number", "exclusiveMinimum": 0}
  },
  "required": ["N", "delta"],
  "additionalProperties": false
}
```

Пример `schemas/scenario.schema.json` для входного артефакта:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Swarm scenario",
  "type": "object",
  "properties": {
    "N": {"type": "integer", "minimum": 1},
    "delta": {"type": "number", "exclusiveMinimum": 0},
    "seed": {"type": "integer"}
  },
  "required": ["N", "delta"],
  "additionalProperties": true
}
```

Пример `schemas/result.schema.json` для JSON-выхода:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Swarm result",
  "type": "object",
  "properties": {
    "runs": {"type": "integer", "minimum": 0},
    "collision_rate": {"type": "number", "minimum": 0},
    "warnings": {"type": "array", "items": {"type": "string"}}
  },
  "required": ["runs"],
  "additionalProperties": true
}
```

Это формы, а не обязательный словарь. Используйте поля, которые действительно выдаёт
ваш инструмент. JSON-артефакты платформа проверяет по схеме до сохранения.

## 7. Режимы запуска

| Режим | Как работает |
|---|---|
| `cli` | Без окна; stdout и stderr перехватываются; код 0 — успех |
| `gui_native` | Окно настольного приложения; результат пишется по путям выходов |
| `gui_web` | Локальный HTTP-сервер; интерфейс открывается по напечатанному URL |
| `manual` | Пользователь запускает инструмент сам и прикладывает результат |

Для `gui_web`:

- слушайте именно `127.0.0.1`, не `localhost`, на порту `0` (свободный порт выбирает ОС);
- `localhost` может разрешиться в `::1`, а напечатанный URL должен совпадать с адресом,
  на котором слушает сервер;
- печатайте URL в stdout, например `http://127.0.0.1:<port>/`;
- принимайте `--port 0` и `--no-open`; браузер сами не открывайте.

Если запуск отменяют, процесс получает `SIGTERM`. Через 5 секунд завершаются он и
дочерние процессы. Останавливайтесь аккуратно и не оставляйте потомков.

## 8. Артефакты и конвейер

Каждый выход становится полноценным артефактом в центральном хранилище:

- `artifact_id` — постоянный идентификатор;
- `sha256` — идентичность содержимого;
- `artifact_type` и `schema_version` — единица совместимости;
- `format` и `cardinality`;
- `producer_run_id` и `producer_plugin`.

Чтобы принять выход другого плагина, объявите вход с тем же `artifact_type` и совместимой
`schema_version`. Платформа проверит совпадение, материализует артефакт и положит путь в
дескриптор запуска. Вручную файлы между инструментами не передаются.

Если артефакт несовместим, запуск не начнётся, а интерфейс объяснит, какой тип или
версия ожидались.

## 9. Как передать

1. Заархивируйте папку.
2. Передайте архив (zip, rar или 7z) администратору.
3. Администратор проверит манифест, контракты артефактов, пакет и теги, затем утвердит
   версию.
4. Сделайте пробный запуск на тестовых артефактах. После этого версию можно использовать.

Пока версия не утверждена, пакет не запускают. Проверяют SHA-256 пакета и манифест; код
не смотрят.

## 10. Версии

- Опубликованная версия неизменна; изменение — это новая `version`.
- Отозванная версия не может начинать новые запуски.
- `manifest_version` меняется только вместе с форматом манифеста; этот документ — версия 1.0.
- `schema_version` меняется при изменении структуры артефакта; старые версии остаются
  читаемыми и не обновляются молча.

## 11. Чек-лист

- [ ] `plugin.json` с `manifest_version: 1`, `id`, `version`, `execution`, `inputs`,
  `outputs`, `os`.
- [ ] У каждого входа и выхода указаны `artifact_type`, `schema_version`, `cardinality`
  и `format`.
- [ ] Для JSON-артефактов есть JSON Schema в `schemas/` и ссылка в `schema`.
- [ ] В `command` используется `{run}`, и инструмент читает путь к дескриптору.
- [ ] Инструмент читает только пути входов и пишет только по путям выходов.
- [ ] Для `gui_web`: `127.0.0.1`, `--port 0`, URL в stdout, поддержка `--no-open`.
- [ ] Нет сети, установок и абсолютных путей в пакете.
- [ ] Код 0 при успехе, ненулевой при ошибке; аккуратная остановка по `SIGTERM`.
- [ ] Зависимости в `bin/`.
- [ ] Пакет проверен.
- [ ] Проверены запуск без необязательного входа, вход `many` и отмена в процессе.
