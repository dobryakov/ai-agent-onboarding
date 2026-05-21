# AI Agent Onboarding

> HR, безопасность и compliance — для ваших AI-скиллов.

English: [README.md](README.md)

Скиллов в проекте становится больше — и сначала всё выглядит нормально. Потом всплывает, что два скилла пишут в один файл, оба цепляются на одну фразу в чате, а свежий `SKILL.md` дублирует домен того, что уже полгода в `.claude/skills/`. Логи чистые, CI зелёный. А агент через пару недель делает что-то странное, и уже неясно, какой именно скилл это включил.

```
/onboard <skill-name>
```

Проверка на входе: восемь шагов, карточка в `.onboarding-registry/`, список конфликтов — до того как новый скилл начнёт мешать остальным.

---

## Что ловит

Шесть детекторов, три уровня серьёзности — типичные сбои интеграции, когда в репозитории уже не три скилла, а двадцать.

| Детектор | Что ловит |
|---|---|
| **Domain Usurpation** | Два скилла заявляют один бизнес-домен |
| **Tool Collision** | Два скилла пишут в один файл или write/read пересекаются |
| **Trigger Overlap** | Два `description` срабатывают на одну фразу пользователя |
| **Output Path Collision** | Один каталог, пересекающиеся схемы имён файлов |
| **Spaghetti Interactions** | Прямые вызовы многих соседей, циклы в графе вызовов |
| **Authority Conflict** | Оба скилла считают себя финальным авторитетом над одним артефактом |

Результаты: `block` / `warn` / `info`. Трёх уровней хватает.

---

## Как устроен процесс

```
1. Intake         → найти и разобрать новый SKILL.md
2. Static analysis → домены, reads, writes, calls, triggers
3. Registry scan   → соседи (lazy retroactive intake закрывает пробелы)
4. Conflict detection → шесть детекторов, severity
5. Sandbox interview  → probe-промпты, declared vs observed
6. Proposal       → reporting_line, buddy, probation, clearance, patches
7. Confirmation   → пользователь смотрит diff до правок оригиналов
8. Commit         → карточка + отчёт + index + quarantine при block
```

На шаге 5 декларации проверяются по факту. В `SKILL.md` написано одно, probe-промпты показывают, что скилл делает.

---

## Уровни clearance

Длина probation завязана на то, сколько скилл может сломать.

```
L1  read-only            probation: 5 invocations
L2  writes own outputs   probation: 10
L3  edits shared state   probation: 20    обязателен reporting_line
L4  modifies harness     probation: 30    findings на шаг серьёзнее
```

Сначала уровень по декларации, потом sandbox может поднять (например L2 → L3), если в поведении всплыл shared state, которого не было в декларации.

---

## Структура

```
.claude/skills/onboard/
├── SKILL.md
└── references/
    ├── registry-schema.md
    ├── conflict-detection.md
    ├── clearance-tiers.md
    └── sandbox-interview.md

.onboarding-registry/                  ← единый источник правды
├── index.md                           ← сгенерированная сводная таблица
├── policies.md                        ← правила проекта вручную (опционально)
├── quarantine.md                      ← blocking findings
├── skills/<name>.md                   ← одна карточка на скилл
├── reports/<name>-YYYY-MM-DD.md       ← append-only аудит
├── archive/<name>.md                  ← записи об exit с причинами
└── sandbox/<name>/                    ← scratch для interview-агента
```

Реестр в корне проекта, вне `.claude/`. Скиллы приезжают от вендора, из git, из архива. Реестр их описывает и не входит в harness агента.

---

## Принципы дизайна

**Только advisory.** Фиксирует конфликты и рекомендует правки. В рантайме скилл никого не «убивает» — так задумано. Ошибочный жёсткий `block` потом долго разгребать; `warn` можно переопределить. Enforcement — это ваши осознанные правки `SKILL.md` или `settings.json`.

**Чужие файлы не трогаем.** Метаданные в карточке реестра, не в frontmatter вендора — следующее обновление upstream не сотрёт ваши заметки.

**Реестр на английском, чат на вашем языке.** Карточки и отчёты читаются разными людьми и в разных сессиях.

**Retroactive intake без flag day.** Соседей дотягиваем, когда онбордим нового. Выходные «прогнать все 40 скиллов разом» не нужны.

**Три severity, шесть детекторов.** Дробнее на практике не помогало.

Полное обоснование решений, отложенное и планы — в [DESCRIPTION.md](DESCRIPTION.md).

---

## Использование

```bash
/onboard <skill-name>                          # прогнать ворота
cat .onboarding-registry/index.md              # что onboarded
cat .onboarding-registry/quarantine.md         # что блокирует
cat .onboarding-registry/skills/<name>.md      # карточка одного скилла
```

`.onboarding-registry/policies.md` добавляете сами, когда есть правила проекта для детекторов. Файла в поставке нет — создайте при необходимости. Следующий прогон подхватит.

---

## Roadmap

- ревью 30/60/90 по логам использования
- Performance Improvement Plan перед quarantine
- job-description-first (закрыть дыру в стеке, а не «поставили ещё один скилл»)
- auto-detect hook на только что установленный SKILL.md
- bulk upgrade для карточек с `lazy_intake: true`

Больше скиллов в репозитории ведёт себя как рост команды. Команде нужен HR.
