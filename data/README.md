# Данные / Data

Кодировка UTF-8. Все файлы есть в JSON и CSV. / UTF-8, every file comes as JSON and CSV.

**answers** — темы и ответы / topics and answers

| Поле / Field | Описание / Description |
|---|---|
| `id` | код темы / topic id |
| `topic` | раздел: `emotions`, `fears`, `behaviour`, `school`, `friends`, `teens`, `family`, `screens-and-ai` |
| `title` | заголовок статьи / article title |
| `answer` | короткий прямой ответ / short direct answer |
| `faq` | список `question` и `answer` / list of `question` and `answer` |
| `sources` | внешние источники, пустой список — источники не указаны / external sources, empty if none listed (JSON only) |
| `url` | полная статья / full article |
| `updated` | дата обновления статьи / article update date |

В `answers.*.csv` каждая строка — один вопрос из `faq`: `id`, `topic`, `question`, `answer` (ответ на этот вопрос), `article_title`, `url`, `updated`. Коротких ответов на тему в CSV нет, они в JSON. / In the CSV each row is one `faq` question; topic-level short answers are in the JSON only.

**phrases** — фразы / phrases: `id`, `topic`, `situation` (ситуация), `child_says` (что говорит ребёнок, может быть пустым / may be empty), `instead_of` (что обычно вырывается), `say` (с чего лучше начать), `then` (что дальше), `video` (ролик на русском / video in Russian)

**slang** — сленг / slang: `word`, `meaning`, `details`, `example`, `reply` (как ответить), `url`
