# <Название изменения>

Имена owner-документов в этой SPEC разрешаются от корня центрального каталога текущего instruction stack, а не от каталога локальной SPEC: `routing-matrix` — `instructions/governance/routing-matrix.md`, `quest-mode` — `instructions/core/quest-mode.md`, `model-behavior-baseline` — `instructions/core/model-behavior-baseline.md`.

Expanded SPEC: форма и applicability — `quest-governance`, severity/disposition и review — `review-loops`. Для допустимой short SPEC использовать `_template-small.md`; этот expanded audit к ней не добавляется.

## 0. Метаданные
- Тип; применимые profiles/contexts по `routing-matrix`:
- Владелец:
- Масштаб: small / medium / large
- Целевое семейство / behavior baseline:
- Поверхность: standard ChatGPT / Work / Codex / OpenAI API / другая / Не применимо
- Effective runtime: фактический model ID или product tier, reasoning level/mode, версия клиента и fallback, если влияет на результат
- Eval baseline / evidence: representative scenarios, before/after профиль и место хранения результатов; для немодельных задач `Не применимо` с причиной
- Целевой релиз / ветка:
- Ограничения:
- Связанные ссылки:
- Планировочные вложения (путь/назначение, если нужны) по `quest-mode`:

Если секция не применима, явно укажите `Не применимо` и короткую причину, вместо заполнения нерелевантными деталями.

## 1. Overview / Цель
Что именно меняется и зачем.

Outcome contract:
- Исходное поручение / симптом и точка применения результата:
- Success means:
- Итоговый артефакт / output; при существенном различии — источник идеи/референс, база реализации и место поставки по `model-behavior-baseline`:
- Stop rules:

## 2. Текущее состояние (AS-IS)
- Как сейчас работает система
- Где живёт код (модули/классы)
- Скрытые зависимости, инварианты и межфайловые связи (если есть)
- Ограничения и проблемы

## 3. Проблема
Одна корневая проблема, которую решает эта спека.

## 4. Цели дизайна
- Разделение ответственности
- Повторное использование
- Тестируемость
- Консистентность
- Обратная совместимость (если применимо)

## 5. Non-Goals (чего НЕ делаем)
Жёсткие границы задачи.

## 6. Предлагаемое решение (TO-BE)
### 6.1 Распределение ответственности
- Компонент/файл -> ответственность

### 6.2 Детальный дизайн
- потоки данных
- контракты / API
- output contract / evidence rules; независимое основание ожидаемого результата по model-behavior-baseline
- visual planning artifact для UI-facing изменений по model-behavior-baseline: достаточная встроенная схема либо вложение по quest-mode; `Не применимо` — с причиной
- UI test video evidence для UI automation задач: `до`/`после` artifacts из автоматизированных UI test runs или `Не применимо` / fallback с причиной
- границы сохранения поведения / допустимые изменения контракта (если применимо)
- обработка ошибок
- производительность

### 6.3 User-Observable Scenarios
Для изменений, которые влияют на UI, output, workflow, delivery или поведение будущего агента, зафиксировать видимые пользователю сценарии, включая исходное поручение или симптом. Последняя техническая правка не заменяет этот сценарий. Для ограниченного expanded scope допустима 1 строка; если не применимо, указать `Не применимо` и причину.

| Scenario | User action / trigger | Expected visible result / output | Evidence required | Covered by AC |
| --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... |

### 6.4 State / Interaction Matrix
Для UI/workflow/stateful изменений описать ключевые переходы, empty/error/disabled/concurrent cases. Для stateless docs-only изменений указать `Не применимо`.

| Current state | Trigger | Expected transition/result | Empty/error/disabled/concurrent case | Notes |
| --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... |

### 6.5 Decision Ledger
Фиксировать решения, которые агент принимает сам, уже разрешённый scope и существенные решения, которые должен принять пользователь по collaboration owner. Если есть `Needs user before EXEC = Да`, не запрашивать approval как готовую spec; вместо этого задать точный вопрос. Редакционная конкретизация после exact approval в том же результате и риске не сбрасывает EXEC; существенное изменение проходит gate по quest-mode.

Для существенного решения указать проверяемое основание по правилам `collaboration-baseline`.

| Decision | Owner | Источник и основание | Default / chosen option | Confidence | Risk if assumed | Needs user before EXEC |
| --- | --- | --- | --- | ---: | --- | --- |
| ... | agent/user | ... | ... | 0.0-1.0 | ... | Да/Нет |

### 6.6 Runtime / Config / Data Contract Matrix
Для backend, bot, CI, deploy, config, storage, API и integration задач зафиксировать source of truth и проверку. Если не применимо, указать причину.

| Contract area | Current source of truth | Expected change | Compatibility / migration | Verification |
| --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... |

## 7. Бизнес-правила / Алгоритмы (если есть)
Формальные правила, таблицы истинности, инварианты.

## 8. Точки интеграции и триггеры
- какие методы/события обязаны вызывать новую логику
- где происходит пересчёт / обновление

## 9. Изменения модели данных / состояния
- новые поля
- persisted vs calculated
- влияние на хранилище

## 10. Миграция / Rollout / Rollback
- поведение при первом запуске
- обратная совместимость
- план отката

## 11. Тестирование и критерии приёмки
Definition of Done / критерии готовности описывают, как проверить уже выполненную работу. Не использовать их как список подготовительных действий, если результат подготовки не является отдельным auditable artifact.

- Acceptance Criteria
- Обязательный набор проверок и основание: approved SPEC, применимые repo/release/security gates, риск и изменённое наблюдаемое поведение
- Какие тесты добавить/изменить
- Characterization tests / contract checks для текущего поведения (если применимо)
- Проверка исходного сценария и обычной пользовательской команды запуска/сборки; специальные диагностические команды и их ограничения указать отдельно
- Visual acceptance для UI-facing изменений: что должно совпасть с wireframe/render и как это проверить
- Visual evidence: какое открытое состояние реально инспектируется; для reference fidelity — сохраняемые признаки и сопоставимый масштаб
- Persistence/install evidence: отдельно сохранение артефакта, проверка активного пути и фактическая проверка после перезапуска, если заявляется такой результат
- UI video evidence для UI-facing фич/багфиксов: команды, `до`/`после` artifact paths/links, применимость baseline и fallback evidence
- Базовые замеры до/после для performance tradeoff (если применимо)
- Для semantic model/prompt/instruction changes и migration: обязательный before/after behavioral smoke на одинаковой effective model/surface/reasoning/sandbox конфигурации по review owner; static lint не заменяет проверку поведения
- Команды для проверки
- Stop rules для test/retrieval/tool/validation loops

### Acceptance-to-Test Matrix
Каждый значимый acceptance criterion должен иметь test/check/evidence или явную причину, почему проверка невозможна. Причина и next-best evidence не закрывают невыполненное обязательное условие; готовность определяет review owner.

В плане указать ID критерия, ожидание и способ проверки. Для STORM указать связь с историей по `storm-product-development`. На SPEC поля факта, версии и доказательства оставить пустыми, если проверки ещё не выполнялись. После проверки заполнить их по разделу «От критерия к решению» в `review-loops`. Несколько проверок можно связать общим ID с одним выводом по критерию.

| ID и критерий | Ожидаемый результат и основание | Автотест | Ручная, визуальная проверка или лог | Факт | Версия | Доказательство | Статус критерия | Причина пропуска |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | | | | Не проверен | ... |

## 12. Риски и edge cases
- возможные проблемы
- способы смягчения

### Expected User Review Objections
Перед запросом approval предсказать вероятные замечания пользователя и либо закрыть их в spec, либо явно оставить как риск/вопрос по review owner. Для ограниченного expanded scope минимум 1 строка; для medium/large минимум 3 строки. LOW и out-of-scope предпочтения не расширяют diff автоматически.

| Likely objection | Why likely | Mitigation in spec/code plan | Status |
| --- | --- | --- | --- |
| ... | ... | ... | mitigated / accepted-risk / ask-human |

### Rework Prevention Checklist
- Does the spec name what the user will see or operate?
- Does every user-visible scenario have evidence?
- Did the agent list decisions it assumed?
- Did the agent predict likely objections and mitigate them?
- Did role-based review run for the relevant task type?
- Are acceptance criteria verifiers, not preparation steps?
- Does EXEC have a path to prove the scenarios before final?

## 13. План выполнения
Пошаговый план реализации, если точный порядок является инвариантом. Иначе фиксировать этапы по outcome, dependencies и условиям остановки.

## 14. Открытые вопросы
Если есть — блокируют утверждение.

## 15. Соответствие профилю
- Профиль:
- Выполненные требования профиля:

## 16. Таблица изменений файлов
| Файл | Изменения | Причина |
| --- | --- | --- |
| ... | ... | ... |

## 17. Таблица соответствий (было -> стало)
| Область | Было | Стало |
| --- | --- | --- |
| ... | ... | ... |

## 18. Альтернативы и компромиссы
- Вариант:
- Плюсы:
- Минусы:
- Почему выбранное решение лучше в контексте этой задачи:

## 19. Результат quality gate и review
Severity/disposition и основания PASS определяет только review-loops. Баллы и accepted-risk не заменяют невыполненные обязательные условия текущей фазы.

### SPEC Linter Result

| Блок | Пункты | Статус | Комментарий |
|---|---|---|---|
| A. Полнота спеки | 1-5 | PASS/PARTIAL/FAIL | ... |
| B. Качество дизайна | 6-10 | PASS/PARTIAL/FAIL | ... |
| C. Безопасность изменений | 11-13 | PASS/PARTIAL/FAIL | ... |
| D. Проверяемость | 14-16 | PASS/PARTIAL/FAIL | ... |
| E. Готовность к автономной реализации | 17-19 | PASS/PARTIAL/FAIL | ... |
| F. Соответствие профилю | 20 | PASS/PARTIAL/FAIL | ... |

Итог: ГОТОВО / НУЖНА ДОРАБОТКА

### SPEC Rubric Result

| Критерий | Балл (0/2/5) | Обоснование |
|---|---:|---|
| 1. Ясность цели и границ | | |
| 2. Понимание текущего состояния | | |
| 3. Конкретность целевого дизайна | | |
| 4. Безопасность (миграция, откат) | | |
| 5. Тестируемость | | |
| 6. Готовность к автономной реализации | | |

Итоговый балл: __ / 30
Зона: рискованно / под контролем / готово к автономному выполнению

### Role-Based Review Result
Заполнить релевантные роли. Нерелевантные роли можно пометить `Не применимо` с причиной. Для UI-facing задач роль `UX / designer` применима всегда; для config/deploy/CI/secrets/delivery задач применима роль `Delivery / operations / security`.

| Role | Applicability | Review question | Verdict | Required spec changes |
| --- | --- | --- | --- | --- |
| Business analyst / domain workflow | applicable / not applicable | Does the workflow, business rule, config/state behavior match the user's actual goal? | PASS/NEEDS-FIX/ASK-HUMAN | ... |
| UX / designer | applicable / not applicable | Would the visible result, interaction, layout, copy and state handling pass user visual review? | PASS/NEEDS-FIX/ASK-HUMAN | ... |
| Tester / validation | applicable | Does every AC map to test/check/evidence and are negative/edge cases covered? | PASS/NEEDS-FIX/ASK-HUMAN | ... |
| Developer / architect | applicable | Are contracts, boundaries, migrations, performance and maintainability coherent? | PASS/NEEDS-FIX/ASK-HUMAN | ... |
| Delivery / operations / security | applicable / not applicable | Are git/CI/config/deploy/secrets/runtime risks handled and rollback clear? | PASS/NEEDS-FIX/ASK-HUMAN | ... |

### Post-SPEC Review
- Статус / stop decision: PASS / NEEDS-FIX / ASK-HUMAN.
- Scope/Evidence pass: реально прочитанные spec, owner, профиль, файлы, источники.
- Contract pass: границы, AC и выбранные решения.
- Adversarial risk / Role-Based pass: counterexamples и применимые роли по таблице выше.
- Findings: severity, area, action, status; если нет — «Нет находок» с обоснованием.
- Fix and re-review: исправления, повторённые проверки, no-findings justification.
- Manual-review challenge / остаточные риски / needs human.

### Post-EXEC Review
- До EXEC: «Не выполнен»; после — полный review-loop по central review-loops.
- Scope: approved spec, status/diff, изменённые файлы, tests/evidence, docs/changelog.
- Passes: Scope/Evidence, Contract, Adversarial, Role-Based, Fix and re-review, Stop decision.
- Findings/fixes и no-findings justification; user scenarios→AC evidence (ссылка на общую таблицу без дублирования).
- Validation, unrelated changes, manual-review challenge, residual risks/needs human.
- Итог PASS / NEEDS-FIX / ASK-HUMAN с проверяемым основанием.

## Approval
Ожидается фраза: "Спеку подтверждаю"

## 20. Журнал действий агента
Обновляется при переходе фазы, существенном решении, blocker и завершении. Одна строка = изменение рабочего состояния; рутинные tool calls и проверки отдельно не протоколируются.

| Фаза / событие | Решение и основание | Evidence / остаток работы | Следующее действие | Фактическое решение человека, если требовалось | Затронутые артефакты |
| --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... |
