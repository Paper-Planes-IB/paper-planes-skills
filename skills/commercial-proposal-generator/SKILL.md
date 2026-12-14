---
name: commercial-proposal-generator
description: Use when preparing, drafting, routing, archiving, or protecting Paper Planes commercial proposals / КП, including full КП storyboards, customer feedback during an actual КП presentation or defense, procurement forms, Gamma-ready offers, proposal trace, product showcase, cases, pricing, MEDDPICC, positioning, and implementation logic.
metadata:
  version: "0.1.14"
  supports_bpm:
    primary: [commercial_trace, proposal_route, client_facing_claims]
    required_secondary: [BPM-2, BPM-3, BPM-4, BPM-6, BPM-9, BPM-10, BPM-11]
    optional_secondary: [BPM-1, BPM-5, BPM-7A, BPM-7B, BPM-8]
  can_consume:
    - commercial origin trace
    - proposal archive
    - client meeting / Notion summary
    - product showcase / product vitrine
    - project Storyline-Storyboard / BPM-SI donor candidates
    - public / external research packets after source gate
  can_produce:
    - commercial proposal packet
    - proposal claim gate
    - commercial trace update proposal
    - предложения поручений по действующему маршруту проекта
    - BPM Exchange donor signal
  preflight_required: true
  contribution_trace:
    increments:
      - автор: "Сергей Худовеков — подход и библиотека, Илья Балахнин — решения 13.12.2026"
        участники: "Илья Балахнин, Сергей Худовеков, Codex"
        артефакт: "commercial-proposal-generator 0.1.14"
        проект: "Подготовка коммерческих предложений Paper Planes"
        фабрика: "Методология КП и презентаций"
        тип: "локальная интеграция, без замены реализации Сергея"
        повторное_использование: "полные КП и защита предложения"
        проверка_качества: "сценарии 13.12.2026 в commercial-proposal-generator, контроль структуры и границ"
        эффект: "не измерен"
        режим: "внутренний"
        финансы: "не создаёт обязательств"
      - автор: "Илья Балахнин — правило; Codex — редакция и проверка"
        участники: "Илья Балахнин, Codex"
        артефакт: "Предметные формулировки вместо общего слова доказательства"
        проект: "Редактура коммерческих предложений"
        фабрика: "5-ка / методология КП и презентаций"
        тип_изменения: "Языковая проверка и регрессии Е12–Е14"
        повторное_использование: "Управленческий и клиентский текст КП"
        проверка_качества: "Сквозная правка текущего КП, сверка текста и рендера; проверка примеров Е12–Е14"
        ожидаемый_эффект: "Конкретный предмет проверки вместо абстрактного ярлыка; эффект не измерен"
        режим: "внутренний"
        финансовые_последствия: "Не установлены; инструкция не создаёт коммерческого обязательства"
        источник: "Прямая команда Ильи 19.10.2026 обновить правила и скилл"
      - автор: "Илья Балахнин — принятые критерии; Codex — редактор внедрения"
        участники: "Илья Балахнин, Codex"
        артефакт: "Проверки внедрения и коммерческих решений до первого PDF"
        проект: "Производство коммерческих предложений"
        фабрика: "5-ка / методология КП и презентаций"
        тип_изменения: "Усиление двух существующих проверок"
        повторное_использование: "Комплексные и отдельные внедренческие КП; проверка условий всех КП"
        проверка_качества: "Е1–Е8, адресная сверка исходников, frontmatter и локальных копий; поведение нового независимого запуска отдельно"
        ожидаемый_эффект: "Меньше повторных редакций и неподтверждённых коммерческих условий"
        режим: "внутренний"
        финансовые_последствия: "Не установлены; инструкция не создаёт коммерческого обязательства"
        источник: "Прямая команда Ильи 14.10.2026 усилить проверки внедрения до первого PDF и не додумывать условия"

  return_contract:
    version: "v0.1"
    changelog:
      - "2026-10-21: Для общекорпоративной стратегии конкретизировать четыре результата: цели и измеримые разрывы; отраслевые ограничения; портфель бизнеса и способы роста; финансирование и управление реализацией. Сохранять исследования, принятые условия и границы этапов; сравнивать сопоставимый объём конкурента."
      - "2026-10-19: Избегать общего слова доказательства в клиентском тексте; называть предмет, данные или материалы проверки, сохранять границы утверждений и выполнять сквозную проверку исходника и PDF."
      - "2026-10-16: Усилена проверка покрытия первички: рынок, конкуренты и остальные включённые исследовательские направления должны проходить от метода и данных к решению, результату, календарю, цене и приёмке; подробная экономика или IT не заменяют внешний анализ."
      - "2026-10-14: Для отдельно оплачиваемого внедрения раскрывать работы, рабочие результаты, участие сторон, циклы использования, приёмку и передачу; связывать с аналитикой и прямо заданной ценой продолжения."
      - "2026-10-14: Для самостоятельного оплачиваемого аналитического этапа раскрывать комплект результатов к сроку, содержание, формат, решения заказчика и приёмку; отделять от последующего внедрения."
      - "2026-10-14: Если владелец подтверждает включение цены аналитики в общую цену, явно показать связь на титуле и в условиях и исключить повторное начисление; без решения не придумывать зачёт."
      - "2026-10-13: По прямому решению владельца самостоятельный аналитический этап показывается на титуле и в условиях с отдельными результатами, ценой, сроком и решением о продолжении; финансовую связь с полной программой не придумывать."
      - "2026-10-06: Акцепт BPM Exchange: границы стартапа и обеих сторон платформы; сценарная экономика; прототипирование выбирает архитектуру внутри прямо согласованного объёма ТЗ."
      - "2026-08-11: Added context-repeatable-strategy gate for broad strategic audit and corporate-strategy proposals: environment regime, differentiation core, reinforcing capabilities/assets, multiplication mechanism, frontline principles/actions, adjacency and complexity budget, team capability strategy, operating model and learning loops."
      - "2026-08-13: Added Drury economic-decision gate for strategic, NPD, factory and second-business-model proposals: relevant future flows, limiting factor and opportunity cost, cost-to-serve, target/lifecycle cost, causal allocation and controllability."
      - "2026-08-04: Strengthened proposal question-preemption gate after Fактор улыбки КП defense: outcome/effect, missing data, decision criteria, differentiated tactics, brand/portfolio risk, implementation start, client workload, reference contacts and proof-of-delivery must be preempted in strategic КП."
      - "2026-07-13: Added evidence-precision, notation-ledger, semantic-role, content-placement, exact-payment and annotation-regression gates after AquaRhyme proposal review."
      - "2026-07-08: Added organizational interview operating-filter gate: org interviews in КП must show how the client promise is checked through CEO/shareholder, non-operational back, and operations layers, and how outputs feed implementation, CJM/KPO, service blueprint, and BPV/BPA routes."
      - "2026-07-03: Added managed implementation gate: strategic КП must preempt 'strategy without implementation' objections through data/marketing, top-team, 90-day launch, governance rhythm, parallel process setup, and implementation support boundaries."
      - "2026-07-03: Added JOLT / buyer-indecision gate based on Dixon & McKenna: КП must diagnose decision anxiety, recommend a route, bound exploration, and remove outcome risk."
      - "2026-07-02: Added mandatory BPM/BPV layer gate for Gamma proposals: analytics must show BPM logic, implementation must show expected BPV/BPV types in client language."
      - "2026-06-16: Added BPM Exchange capability metadata for commercial trace, proposal route, claim gate, and task_delta boundaries."
---

# commercial-proposal-generator

## Полное КП Paper Planes — порядок от 13.12.2026

Эта редакция определяет порядок подготовки новых КП и приоритет над прежними примерами, технологическими маршрутами и шаблонами ниже. Прямое ТЗ и согласованный объём обязательны. Для закупки сначала заполни требуемую форму, презентация только по запросу. Не превращай разбор, подбор примеров, редактуру одного фрагмента или разбор встречи в производство полного КП.

1. **Материалы и позиция консультанта.** До вопросов прочитай [бриф и порядок уточнений](references/brief-template.md), первичные материалы и приложения. Выдели решение покупателя, препятствия, альтернативы и предварительный ответ. Закрой существенные развилки с владельцем. Предложенная цена и условия требуют решения владельца, исторические условия не переносятся.
2. **Программа до макета.** Составь в сессии проверяемую связь «вопрос клиента → данные → метод БПМ → вывод для выбора → решение → передаваемый результат → действие пользователя → проверка приёмки». Отметь работы и зависимости, участие сторон, срок и его основание, опцию и строку цены. Сопоставь продукт с действующим паспортом, внедрение с каноническим реестром БПВ и суб-БПВ. Отделяй исследование, стратегию, проектирование инструмента, создание и настройку, внедрение, обучение, самостоятельное применение и сопровождение. Включай только заказанные работы, по прочим обозначь границу. Правила внедрения и условий ниже действуют полностью.
3. **Согласование.** Прочитай [сценарии, маршруты и карту формата](references/proposal_templates.md). Через `mece-prezy` проверь управляющую мысль, логику ABCD и заголовки. Проверяй полноту и непересечение однородных работ, переходы и аргументы проверяй на связность. Для стратегической записки подключай `whitepaper-proposal-generator` по жанру. Предметные навыки проверяют реалистичность метода в границах заказа. Покажи двухуровневый сториборд с предварительными форматами и числом страниц. Дождись принятия до вёрстки.
4. **Текст и форма.** Напиши полный содержательный текст, проверь язык через `text-deai-editor`. Если доступен проверенный `paper-planes-copy-chief`, используй его для коммерческого содержания, не заявляй о запуске отсутствующего модуля. Через `consulting-slides-creator` сравни композицию с фактическим текстом, затем передай в `pp-slidument`. При изменении состава или структуры согласуй дельту. Мастер в Google Slides читаем как библиотеку. Обычный выпуск — прямой PDF без промежуточного PPTX и Keynote. Нативная редактируемая версия только при прямом запросе.
5. **Проверка и обратная связь.** До выпуска и после правок применяй [проверку покупателя, выпуска и обучения](references/quality_checklist.md) через `presentation-qa`. При разборе созвона о состоявшейся презентации КП используй только правила обратной связи этой проверки. Для передачи, изменения реестров, задач, мастера и публикации действуют отдельные права. Контрольные ситуации приведены в разделе «Проверки маршрута КП от 13.12.2026».

## Комплексное внедрение; пилоты не предлагаем — решение Ильи 07.10.2026

Paper Planes не предлагает пилоты в коммерческих предложениях. Сразу предлагаем комплексное внедрение в согласованном объёме: диагностика, проектирование и необходимые инструменты, внедрение, проверка результата и передача команде. Этапы, последовательность и параллелизация относятся к одному полному проекту; не продавать отдельный ограниченный пилот, пробный запуск или проверку гипотезы с последующим расширением как стандартный вход.

Прототип, тестирование, проверка на исторических данных и промежуточная приёмка допустимы как работы внутри комплексного внедрения. Они не заменяют его коммерческий результат и не доказывают фактическое внедрение. Не расширять согласованные границы услуг и не обещать исполнение, исключённое владельцем. Для презентации возможностей не приписывать клиенту заказ; дальнейшее предложение формировать как комплексный проект под согласованную задачу.

Перед выпуском КП проверять исходник, заголовки, состав работ, варианты пакетов, сроки, стоимость, критерии приёмки, кейсы и следующий шаг: нет предложения пилота или скрытой схемы «сначала проверим, потом отдельно внедрим». Историческое слово в физическом источнике допускается только с ясной атрибуцией и не переносится в наш оффер. Это решение заменяет прежние рекомендации о пилотном входе, включая шаблон Trade-Comfort.


## Проверки внедрения и коммерческих решений до первого PDF — решение Ильи 14.10.2026

### Полнота внедрения до первого клиентского экспорта

Триггер: КП включает проектирование, настройку, разработку, внедрение, обучение, обкатку или передачу в эксплуатацию. Проверка выполняется в содержательном исходнике **до первого клиентского PDF**, затем повторяется после правок. Она действует и для всей программы с одной ценой, и для отдельно оплачиваемой реализации. Число страниц и наличие слов «внедрение» / «обучение» не доказывают подробность.

Для каждого существенного включённого направления в существующем исходнике показать:
- действия исполнителя и конкретный состав настройки/разработки;
- результат и его готовность: материал, требования, настроенный инструмент, рабочее использование, подтверждённый навык;
- пользователя и операцию, которую он выполняет с результатом;
- участие заказчика, владельцев, данные, доступы, ресурс и зависимости;
- испытания обычных заданий и исключений, критерии приёмки и исправление дефектов;
- применение в реальных циклах, корректировку, самостоятельную практику;
- комплект передачи, эксплуатационную ответственность и границу дальнейшего сопровождения.

Строки можно встроить в существующий состав этапов / паспорта, без нового параллельного файла. Клиентский текст должен раскрывать рабочее применение. «Настройка — обучение — сопровождение», перечень документов или пять названий шагов без результата и действия пользователя дают **«проверка не пройдена»**. Агент сначала дорабатывает исходник в разрешённом объёме и только затем верстает. Не ждать замечания Ильи или позднего мультиперспективного ревью.

Не выдумывать число операций, интеграций, циклов, специалистов, сроки, пороги качества и эффект. Неопределённые параметры показывать как предмет согласования; предполагаемый состав обозначать предложением. Не расширять услуги при запросе только аналитики / плана / ревью. Уже принятый комплект не согласовывать заново.

### Основания коммерческих условий

До клиентского экспорта в существующем исходнике вести компактную таблицу:
`параметр → точное принятое значение → физический источник и локатор решения Ильи → открытые части → клиентская формулировка`.

Проверить цену/диапазон, связь цены аналитики с полной программой, **момент фиксации точной суммы**, базу первого платежа, суммы/доли остатка, события и сроки оплаты, включённый объём, дополнительные расходы, НДС, пересчёт и условия изменения состава. Источник принятого условия — прямое решение Ильи, включая уже действующее подтверждённое решение для применимого продукта или класса работ. Архив КП, внешний пример, методика и удобный шаблон сами по себе таким решением не являются.

Нельзя самостоятельно назначать момент фиксации цены, события платежей, НДС, отдельную оплату лицензий/инфраструктуры, распределение бюджета, доплаты или исключения из цены. Если параметр не определён, сохранить пробел; задать один адресный вопрос, когда он необходим для корректной финализации, и продолжать независимую работу. Не подменять пробел правдоподобным стандартом. Разрешённые владельцем варианты можно предложить как варианты; их нельзя выдавать за принятые условия.

Цена как диапазон не означает ни точной цены до договора, ни точной цены после аналитики. Доли оплаты не определяют сами собой события и базу платежа. Возможность расчёта не даёт права выбрать коммерческую схему. После последнего решения Ильи использовать наиболее простую точную формулировку; снять отвергнутую схему по всему исходнику и экспорту. Проверить, что все платежи в сумме дают итоговую цену и что оплаченная часть засчитывается один раз.

Квитанция до первого PDF содержит два отдельных результата: **полнота внедрения** и **основания коммерческих условий**, с локаторами проверенных блоков и открытыми параметрами. Вёрстка, визуальный QA и мультиперспективное ревью не заменяют эти проверки. Финальный договорный вариант с неподтверждённым существенным условием не проходит выпуск; рабочая редакция с явными открытыми параметрами не выдаётся за согласованное предложение.

Перед тем же экспортом обязательна проверка **покрытия исследовательского состава** из раздела «Сквозная связь КП с задачами физического брифа»: ни экономика, ни IT, ни внедрение не компенсируют потерю другого включённого направления. Отрицательный результат этой проверки блокирует клиентский экспорт.



## Стартапы и выбор архитектуры — акцепт 06/10/2026

Физические доноры: производственный исходник КП Cargodeal/Scout и `ИНЖЭК — Предложение по автоматизации исполнения договоров.md` v1.1 в существующем контуре черновиков КП. Основание переноса метода — команда Ильи «Разноси» после BPM Exchange; клиентские факты и обещания донора другим клиентам не переносятся.

Для стартапа проверять наличие собственной действующей базы, заказов и финансовой истории. Опыт основателей и база соседнего бизнеса не доказывают базу нового продукта. При отсутствии истории строить сценарный P&L/Cash Flow, бюджет запуска и отдельные расходы с источниками, допущениями, ABC и явными пробелами; предусмотренный пересчёт проверить на двух порциях. У платформы проверить спрос, роли и обслуживание обеих сторон, а также готовность команды исполнить обещание; сегменты не выбирать до исследования без отдельного решения владельца.

В ИТ-предложении сохранять прямое решение владельца о полном объёме ТЗ. Прототипирование проверяет архитектурный выбор и сценарии приёмки внутри этого объёма; не превращать его в отдельный ограниченный пилот. Сопоставить варианты с клиентскими данными, правами, неполнотой/дублями, интеграциями, нагрузкой и поддержкой. Текущая система не считается заменённой только из-за нового интерфейса. Цена, сроки, персональный ресурс и поддержка требуют своих оснований.

Пока не проверены налоговый режим, объём, себестоимость, запас прочности, скидки, стимулы продаж, сервис/гарантия, трудоёмкость, интеграции и альтернативная стоимость, вердикт: «коммерческий механизм не проверен». Предложение и прототип не доказывают внедрение; отсутствие проектного получателя оставляет сигнал коммерческим донором.

## Mandatory Paper Planes presentation dependency

Whenever the commercial proposal produces slides, HTML, PP Pages or PPTX, it must route through PP Presentation Kit 2026-07-12 and `pp-slidument`. This skill owns commercial logic; the kit owns production MD, slide type selection, canonical visual system, critics and export acceptance. Direct deck generation or partial kit use is blocked as `pp_kit_dependency_missing`.

## Derivative routing: whitepaper-like strategic proposals

When the request is for a semi-whitepaper, semi-commercial proposal; a personalized strategic memorandum; or a Gamma-ready offer whose structure must change with the subject of corporate, commercial, operational, organizational, HR/culture, automation/data or hybrid strategy, co-use `../whitepaper-proposal-generator/SKILL.md` unless that derivative is already active. Do not recursively route between the parent and derivative once both are loaded.

The derivative owns subject classification, nine-lever depth, whitepaper narrative and archive proof stories. This parent skill continues to own source/claim/artifact/approval gates, MEDDPICC, JOLT, commercial trace, pricing, case permissions, implementation commitments and externalization. Do not solve the derivative request by adding a generic theory chapter to the standard proposal.

## Optional derivative subskill: editable HTML/PDF proposal template

When the commercial proposal already has, or must become, an editable HTML / PDF / PNG-based proposal template, an optional derivative production subskill may be invoked from `~/.codex/derivative-subskills/html-proposal-template-editor/`.

Use it only for the technical layer:

- inspect an HTML proposal package, PDF proposal, raster slide export or exported proposal folder;
- reconstruct baked text into editable HTML fields;
- build or validate `data-block` / `data-field` maps;
- preserve local visual system, assets, print behavior and proposal geometry;
- validate HTML assets, renderability, page breaks, overflow-sensitive edits and block-level annotations.

Do not treat this subskill as part of the skill corpus or as a content author. This skill still owns proposal logic, source gates, client-facing claims, pricing/scope, MEDDPICC/JOLT, archive and approval boundaries. `pp-slidument` still owns PP presentation production when the output is a deck or PP Pages. `pp-print-a4` still owns final A4 print/PDF rendering when the HTML is already printable and editable.

Bad trigger: content-only КП drafting, ordinary Markdown/Gamma text, pricing/scope logic, or a deck that already has a stable PP production route and needs no editable-template repair.

Назначение: генерация не пустого skeleton, а рабочего каркаса коммерческого предложения в Vault на основе контекста клиента, продуктовой витрины и проектной фактуры.

## Текущий контракт

Генератор должен создавать КП, которое годится для трёх режимов использования:

1. как внутренний черновик для доработки;
2. как основа клиентского markdown-документа;
3. как полная версия, которую можно вставлять в Gamma без потери смысловых блоков.

## Governance contract

### Предметный язык — решение Ильи 19.10.2026

В клиентском тексте избегать «доказательства» и всех падежных форм как общего ярлыка. В каждом месте назвать, что клиент или исследователь проверяет и на каких данных либо материалах. В продуктовых сравнениях это могут быть заявленные свойства, состав, доступные результаты испытаний и применения; в исследовании — недостающие данные для проверки гипотез; во внедрении — записи операций и показатели самостоятельного использования инструментов. Не выдавать перечисленные материалы за существующие или подтверждённые без источника.

Нельзя ограничиваться заменой на столь же абстрактные «подтверждения», «основания» или «фактуру». Требование проверки утверждений сохраняется. Формальные математические, юридические и устойчивые научные термины не переименовывать механически. После правки выполнить поиск `доказательств` по всему клиентскому исходнику и извлечённому тексту PDF; каждый остаток проверить по смыслу. Уточнить словарь нотации, основания утверждений, затронутые заголовки и таблицы, пересобрать PDF и проверить рендер. Клиентские числа и факты в универсальное правило не переносить. Проверки: Е12–Е14.

Этот skill находится на client-facing поверхности. Поэтому перед финальной выдачей, созданием файла, архивацией, externalization, обновлением реестров, pricing trace, commercial origin trace или постановкой задач он должен явно пройти четыре проверки:

1. `source_gate`: из каких источников собирается КП и доступны ли они.
2. `claim_gate`: какие утверждения можно показывать клиенту, какие оставить internal-only, какие требуют source-check, а какие не использовать.
3. `artifact_gate`: какой именно артефакт нужен: чатовый draft, Markdown-файл, Gamma-ready deck text, архив КП, QA-блок, календарное событие защиты, task_delta.
4. `approval_gate`: есть ли явный акцепт Ильи на durable write, отправку наружу, коммерческое обязательство, цену, скидку, scope, кейсы, задачи или реестр.

Если пользователь просит `дай в md`, `markdown-файлом`, `под скачивание`, `в docx`, `в pptx`, `нужно выслать файл` или близко, это считается явной командой на создание файла в подходящем существующем контуре. В остальных случаях по умолчанию можно дать черновик в чат или подготовить proposal без записи.

После защиты зафиксируй предложения поручений в сессии по действующему маршруту проекта. Для ClickUp сначала прочитай карточку, покажи поле, старое и новое значение и основание. Пиши только после отдельного акцепта конкретных изменений и перечитай результат.

## Client-facing claim gate

Перед клиентской версией КП классифицировать ключевые claims:

```yaml
proposal_claim_gate:
  client_ready:
    - claim: ""
      source_class: client_source|approved_case|product_vitrine|public_source|accepted_internal
      where_used: slide|appendix|answer|pricing|scope
  internal_only:
    - claim: ""
      reason: methodology|delivery_risk|pricing_logic|unapproved_case|hypothesis
  needs_source_check:
    - claim: ""
      missing_evidence: ""
      safe_rewrite: ""
      reviewer_needed: ""
  do_not_use:
    - claim: ""
      reason: weak|sensitive|overclaim|unapproved|stale|contradicted
```

Rules:

- client-facing claims require a source class and a safe wording;
- claims about product facts, prices, legal / medical / technical details, ROI, timelines, case outcomes, implementation promises or delivery capacity must name a reviewer or stay `needs_source_check`;
- internal methodology labels (`BPM`, `BPV`, `BPA`, `SI`, `SIF`, `ПВЦЗ`, `PCWZ`, `SIEF`) stay in internal routing unless translated into client language;
- unapproved cases, exact losses/wins, sensitive economics, delivery-risk, margin logic, and private client analogs are internal-only by default;
- if a claim comes from an external research packet, NotebookLM, Perplexity, ChatGPT Pro, or weak source, treat it as advisory until source-check or Ilya acceptance;
- if the claim is useful but not safe, produce a `safe_rewrite` instead of silently dropping the idea.
- the same claim gate applies to action titles, accent numerals, arrows, charts, diagrams, captions and comparison labels; visual prominence does not reduce the evidence requirement;
- any number, percentage, range, money amount, timeline or `X -> Y` statement must have an exact source object and locator. Without it, remove the precision and use a concrete qualitative mechanism; never replace one unsupported number with another unsupported number.

Maintain a project terminology and notation ledger for iterative proposals:

| source sign / phrase | accepted meaning / wording | forbidden substitute | affected slides | sweep status |
|---|---|---|---|---|

The latest explicit correction from Ilya is canonical for the whole artifact. Decode visual notation through this ledger instead of guessing from the drawing. After a correction, search the full production source for the rejected form and the same error class.

## Output contract

For substantial КП work, produce or maintain this internal packet before the client-facing text:

```yaml
commercial_proposal_packet:
  mode: draft|gamma_ready|client_final|archive|defense_prep|qa_only
  client_entity: ""
  lead_origin: ""
  source_pack:
    required_sources: []
    available_sources: []
    missing_sources: []
    source_status: complete|partial|blocked|not_source_based
  artifact_request:
    requested_format: chat|md_file|docx|pptx|gamma_text|archive|calendar_event|task_delta
    file_creation_explicitly_requested: true|false
    target_existing_contour: ""
  optional_production_subskill:
    html_proposal_template_editor_needed: true|false
    reason: ""
    source_kit: "~/.codex/derivative-subskills/html-proposal-template-editor/"
    status: not_needed|candidate|used|blocked
  proposal_route:
    proposal_type: diagnostic|strategic|implementation|niche|defense|other
    product_vitrine_route: ""
    primary_positioning_message: ""
    supporting_messages: []
    nine_levers_mode: full_client_visible|internal_light_check|not_applicable
  context_repeatable_strategy_gate:
    status: не_применимо|нужен|пройден|нужна_доработка
    use_mode: полный_контур|внутренняя_проверка_границ|не_применимо
    environment_regime: ""
    differentiation_core: ""
    reinforcing_capabilities_and_assets: []
    multiplication_mechanism: ""
    mandatory_principles_and_frontline_actions: []
    adjacency_filter: ""
    complexity_budget: ""
    team_capability_strategy: ""
    operating_model_and_learning_loops: ""
    client_safe_translation: ""
  economic_decision_gate:
    status: не_применимо|нужен|пройден|нужны_данные|нужна_доработка
    decision_object: ""
    relevant_future_flows: []
    excluded_sunk_or_common_costs: []
    limiting_factor: ""
    best_displaced_alternative: ""
    opportunity_cost: ""
    cost_to_serve_drivers: []
    target_price_profit_cost: ""
    projected_lifecycle_cost: ""
    shared_service_usage_drivers: []
    controllable_result_owner: ""
    decision_route: scale|redesign|hold|stop|нужны_данные
    client_safe_translation: ""
  claim_gate: proposal_claim_gate
  jolt_indecision_gate:
    status: not_applicable|needed|passed|needs_revision
    likely_indecision_source: valuation_problem|lack_of_information|outcome_uncertainty|mixed|unknown
    recommended_route_visible: true|false
    alternatives_bounded: true|false
    exploration_boundary_visible: true|false
    risk_removal_visible: true|false
    buyer_agent_language_visible: true|false
    no_decision_risk: low|medium|high|unknown
  managed_implementation_gate:
    status: not_applicable|needed|passed|needs_revision
    strategy_to_execution_mechanism_visible: true|false
    parallel_process_setup_visible: true|false
    first_90_days_visible: true|false
    owners_kpi_control_points_visible: true|false
    client_team_capacity_visible: true|false
    implementation_support_boundary_visible: true|false
  organizational_interview_operating_filter:
    status: not_applicable|needed|passed|needs_revision
    trigger: org_interviews|operating_model|service_model|implementation_readiness|customer_experience|other
    ceo_shareholder_layer_visible: true|false
    non_operational_back_layer_visible: true|false
    operations_layer_visible: true|false
    downstream_use_visible: true|false
    cjm_kpo_or_service_blueprint_link_visible: true|false
  question_preemption_gate:
    status: not_applicable|needed|passed|needs_revision
    likely_defense_questions:
      - ""
    outcome_and_effect_visible: true|false
    missing_data_path_visible: true|false
    decision_criteria_visible: true|false
    differentiated_strategy_logic_visible: true|false
    brand_or_portfolio_risk_visible: true|false
    implementation_start_visible: true|false
    client_workload_visible: true|false
    reference_or_proof_path_visible: true|false
    next_72h_start_protocol_visible: true|false
  adjacent_opportunity_slide:
    status: not_applicable|research_prompt_needed|research_return_needed|drafted|no_op
    trigger: public_company|typical_priority_industry|strategic_account|none
    external_research_prompt: ""
    research_return_source: ""
    safe_blocks_for_gamma: []
    source_gaps: []
    reviewer_needed: []
    gamma_append_mode: none|iterative_additional_prompt|manual_insert
  bpv_03_7_mpp_downstream:
    status: not_applicable|route_needed|proposal_only|no_op
    route_to_skill: "bpv-03-7-mpp-sales-support"
    legacy_directory_alias: "bpv-04-mpp-commercial-proposal"
    reason: ""
    adjacent_proposal_bpv: "BPV-04.4 Подготовка КП и ТКП"
    approved_lineage:
      source_bpm: []
      si_ids: []
      storyline_slide_ids: []
      deck_artifact: ""
      deck_version: ""
      approval_event_or_decision: ""
      approved_slide_ids: []
      reverse_bpv_link_written: true|false|not_applicable
  dlp_status: public|internal|client_sensitive|restricted
  approval:
    durable_write: required|not_required|received
    externalization: required|not_required|received
    price_scope_terms: required|not_required|received
  task_delta_candidates: []
  next_action: ""
```

If the request is small, do not overproduce the full packet in the user-facing answer. Still use it as an internal checklist and surface only blockers, approvals, and risks that matter.

### Слайдовый текст и специальный формат Gamma

Для полной презентации подготовь содержание по порядку от 13.12.2026. Только при явном запросе Gamma применяй ниже специальный перечень ролей и формат для Gamma.

Это означает, что генератор должен выдавать не только смысловые разделы, но и слайдовый нарратив:

- заголовок каждого будущего слайда;
- 1–2 фразы основного сообщения слайда;
- содержательные bullet points / таблицу / матрицу, которую можно напрямую перенести в Gamma;
- понятную логику перехода к следующему слайду;
- отдельный внутренний слой с методологическими кодами, если они нужны для контроля качества, но не должны быть видны клиенту.

Ниже перечислены обязательные **содержательные роли**, а не обязательные отдельные страницы. Для каждой роли заранее выбрать `standalone | inset | integrated | appendix`. Whitepaper-дериватив может менять порядок и объединять роли; отдельный слайд нужен только тогда, когда он продвигает клиентское решение.

Минимальные содержательные роли Gamma:

1. титульный слайд с названием оффера;
2. слайд `Что предлагаем сейчас / что можем подключить рядом`;
3. контекст клиента и управленческая развилка;
4. почему предлагаем именно этот маршрут;
5. доказательная база / похожие задачи / кейсы-доноры;
6. целевая логика проекта;
7. карта 9 рычагов роста: какие рычаги затрагивает проект и какие сознательно не трогаем в первом scope;
8. этапы работ;
9. аналитические и методологические модули в клиентском переводе;
10. артефакты и управленческие решения на выходе;
11. что потребуется для внедрения: процессы, оргструктура, HR/компетенции, IT/данные, ритмы управления;
12. как Paper Planes может остаться на сопровождение внедрения — обычно как врезка к третьему этапу или условиям;
13. вовлечение команды клиента — обычно как врезка к этапам и управленческим воротам;
14. сроки и формат работы;
15. стоимость и условия;
16. следующий шаг;
17. при необходимости — приложение с детализацией.

### JOLT / buyer-indecision gate: КП должно помогать клиенту решиться, а не только убеждать

`proposal_jolt_indecision_gate`

Источник рамки: Matthew Dixon, Ted McKenna, *The JOLT Effect*. В клиентской версии не ссылаться на книгу без необходимости; использовать как внутренний proposal QA.

Триггер: сложное / дорогое / стратегическое КП, несколько вариантов входа, внедренческий риск, 2+ ЛПР, неоднозначный scope, клиент просит “подумать”, “сравнить варианты”, “ещё информации”, “как это будет внедряться”, “а что если не получится”, или в источниках виден риск `no decision`.

Ключевое различение: не все зависшие сделки проигрываются статус-кво. Часто клиент уже хочет изменений, но боится принять неправильное решение. В КП нужно отдельно работать с **нерешительностью покупателя**, а не только усиливать боль текущего состояния.

JOLT-проверка:

1. **Judge the indecision / оценить нерешительность.**
   - Найти в источнике признаки: клиент бесконечно собирает информацию, не может сравнить варианты, хочет максимизировать все критерии сразу, откладывает решение без явного “нет”.
   - Развести три причины: `valuation_problem` — боится выбрать не тот вариант; `lack_of_information` — кажется, что данных всё ещё мало; `outcome_uncertainty` — боится, что проект не даст обещанный результат.
   - Внутренне оценить `ability_to_buy` и `ability_to_decide`. Сильный ICP-fit не равен способности принять решение.

2. **Offer your recommendation / дать рекомендованный маршрут.**
   - КП не должно быть равноправным меню вариантов без позиции Paper Planes.
   - Если вариантов несколько, один должен быть явно помечен как рекомендуемый: для кого он, почему он достаточен, когда выбирать альтернативы и когда их не выбирать.
   - Не отвечать на клиентскую неопределённость только новыми вопросами. После диагностики агент обязан занять экспертную позицию.

3. **Limit the exploration / ограничить исследование.**
   - Не раздувать КП бесконечными приложениями, кейсами, опциями, исследованиями и “ещё можно”.
   - Показывать, какой информации уже достаточно для старта, какие данные нужны на первом этапе, а какие сознательно не нужны до decision gate.
   - Если клиент просит дополнительные материалы, сначала понять “вопрос за вопросом”: чего он боится — выбора, нехватки информации или результата.

4. **Take risk off the table / снять риск решения.**
   - Для `outcome_uncertainty` не давить FUD-логикой и страхом упущенной выгоды.
   - Давать confidence givers: диагностический gate, phased scope, stop/go развилка, фиксированные deliverables, критерии приёмки, resource frame, этапы комплексного внедрения, safety net, реалистичные ожидания, “что не обещаем”.
   - Эти способы снижения неопределённости не разрешают самовольно сужать проект до пилота или выбранной группы. Если владелец задаёт полный объём, сохранять его в этапах, инструментах, внедрении и приёмке. Последняя прямая оценка владельцем срока имеет приоритет над прежней оценкой агента. Для внедренческого КП сначала показывать понятную клиенту цепочку «аудит — разработка инструментов — внедрение» с работой и результатом каждого этапа; внутренние источники, проверки и служебные оговорки хранить в производственном исходнике, не перегружая ими клиентские слайды.
   - Лучше честно предложить меньший первый шаг с ранним доказательством ценности, чем продавать максимальный пакет, который усиливает страх ошибки.

5. **Buyer’s agent stance / позиция агента покупателя.**
   - КП должно звучать так, будто Paper Planes помогает клиенту принять хорошее решение, а не максимизирует чек.
   - Обязательно показывать: что мы рекомендуем, что не рекомендуем, где не надо покупать лишнее, что можно отложить, какие риски мы видим и как их ограничиваем.

Минимальный клиентский блок для Gamma, если есть риск нерешительности:

```markdown
## Почему предлагаем именно этот маршрут

Мы видим несколько возможных способов зайти в задачу, но рекомендуем начать с <маршрут>.

Причина: этот маршрут даёт достаточно данных для управленческого решения, не заставляет команду преждевременно покупать большой внедренческий проект и снижает риск ошибки.

Что сознательно не делаем на старте:

- не расширяем scope до всех смежных задач;
- не начинаем внедрение до диагностики / проектирования;
- не требуем лишних данных, которые не влияют на первое решение;
- не обещаем эффект без baseline и владельцев внедрения.
```

Минимальный risk-removal блок:

```markdown
## Как ограничиваем риск решения

Проект устроен поэтапно. После первого этапа у клиента есть decision gate: продолжать, изменить scope, остановиться или перейти в другой формат.

Чтобы решение было безопасным, заранее фиксируем:

- что является готовым результатом;
- какие данные нужны на старте;
- кто принимает решения;
- какие риски проверяются первыми;
- какие выводы будут достаточны для следующего шага;
- что не входит в проект и не создаёт скрытых обязательств.
```

Анти-паттерны:

- добавлять ещё больше боли текущего состояния, когда клиент уже согласен, что проблема есть;
- отвечать на страх ошибки новыми ROI-калькуляторами, кейсами и доказательствами;
- давать 3-4 равных варианта без рекомендации;
- прятать рекомендуемый вариант в конце;
- писать “можем сделать всё” без границ;
- не показывать stop/go gate, критерии приёмки и механизм снижения риска;
- превращать КП в каталог услуг вместо покупательского маршрута принятия решения.

Внутренний QA перед финальной выдачей:

- какая главная причина возможного `no decision`: выбор, нехватка информации, страх результата или смешанный случай;
- есть ли явный рекомендованный маршрут;
- ограничены ли альтернативы и исследовательские ветки;
- есть ли safety net / gate / phased scope;
- видно ли, что PP действует как экспертный советник клиента;
- есть ли поле для будущего trace: `no_decision_risk`, `likely_indecision_source`, `recommended_route`, `risk_removal_mechanism`.

### Managed implementation gate: стратегическое КП не должно выглядеть как "документ без внедрения"

`proposal_managed_implementation_gate`

Триггер: стратегическое / трансформационное КП, масштабирование сети, turnaround, операционная модель, оргструктура, маркетинговая стратегия, CRM / данные, HR / топ-команда, проект на 12+ недель, цена 1,5 млн ₽+, owner-level запрос или любой клиентский сигнал вида:

- "как это будет внедряться";
- "что будет после roadmap";
- "кто будет это делать";
- "у нас нет команды";
- "нам важно не получить просто стратегию";
- "можно ли начать менять процессы уже в ходе проекта";
- "какая ваша роль во внедрении";
- "как измерять прогресс".

Правило: КП должно заранее показывать **механизм перехода от стратегии к управляемому внедрению**. Для таких проектов недостаточно перечислить `анализ -> стратегия -> roadmap`. Нужно показать, как уже в ходе проекта создаётся рабочий контур изменений.

Минимальные блоки, которые должны появиться в Gamma-ready КП или приложении:

1. **Данные и предметная стратегия.**
   - Если в запросе есть маркетинг, продажи, операционная экономика, каналы, клиентское поведение или supply chain, показать эти блоки как отдельные рабочие потоки, а не как "часть общего аудита".
   - Указать, какие данные анализируются, какие разрезы будут на выходе, какие KPI / решения появятся.

2. **Команда и роли.**
   - Показать, оцениваем ли текущую команду, какие роли критичны, какие профили руководителей будут описаны, как участвуем в оценке / интервью / адаптации.
   - Ясно развести: Paper Planes не является рекрутинговым агентством по умолчанию, но может помогать с профилями, short-list интервью, оценкой компетенций и onboarding-логикой, если это входит в scope.

3. **Механизм внедрения внутри проекта.**
   - Обязательно показать первые 90 дней, паспорта инициатив, владельцев, сроки, KPI, ресурсы, контрольные точки, регулярный управленческий ритм и формат проектного офиса / комитета.
   - Если внедрение начинается не после проекта, а во время проекта, прямо написать, какие элементы запускаются параллельно.

4. **Параллельная настройка процессов.**
   - Для проектов с высоким implementation risk показать, какие процессы можно начинать выстраивать уже в ходе проекта: отчётность, P&L, KPI, регулярные встречи, межфункциональная синхронизация, CRM / data discipline, HR-контур, операционные стандарты.
   - Отделять `проектируем`, `внедряем в согласованном объёме`, `передаём команде`, `сопровождаем после проекта`.

5. **Граница сопровождения.**
   - Развести базовый проект и постпроектное сопровождение: что входит в проект, что может быть опцией после, когда принимается решение о сопровождении, как могут выглядеть fixed fee / success fee / retainer.
   - Не обещать фактическое операционное управление клиентской компанией, если это не согласовано.

Клиентский блок для Gamma:

```markdown
## Как проект переходит от стратегии к внедрению

Мы не предлагаем завершить работу только финальным документом. Уже в ходе проекта формируется рабочий контур изменений:

- владельцы ключевых инициатив;
- первые KPI и контрольные точки;
- план первых 90 дней;
- регулярный управленческий ритм;
- правила работы с данными и отчётностью;
- проектный офис / комитет внедрения;
- материалы и обучение для команды;
- перечень процессов, которые можно запускать параллельно с проектированием.

Такой формат нужен, чтобы стратегия не осталась презентацией, а начала менять управляемость компании уже во время проекта.
```

Клиентский блок про команду:

```markdown
## Как работаем с управленческой командой

Мы оцениваем не только структуру на бумаге, но и способность текущей команды реализовать выбранную модель роста.

В проекте фиксируем:

- какие роли критичны для масштабирования;
- какие компетенции нужны по каждой роли;
- где текущая команда уже справляется;
- где нужны усиление, найм или замена;
- какие KPI и зона ответственности должны быть у ключевых руководителей;
- как адаптировать новых руководителей к целевой модели.

Мы не заменяем рекрутинговое агентство, но можем участвовать в формулировке профилей, интервьюировании short-list кандидатов, оценке компетенций и настройке работы топ-команды.
```

Клиентский блок про параллельные процессы:

```markdown
## Что можно запускать уже во время проекта

Часть изменений не нужно откладывать до финальной защиты. По мере диагностики и проектирования можно внедрять управленческие элементы в составе комплексного проекта:

- регулярные встречи по ключевым инициативам;
- базовую управленческую отчётность;
- P&L-дисциплину и разбор экономики;
- KPI по функциям и каналам;
- межфункциональную синхронизацию;
- правила подготовки данных;
- первые проектные паспорта;
- контур контроля исполнения.

Это снижает риск "стратегии без внедрения" и позволяет команде учиться новой модели управления по ходу проекта.
```

Внутренний QA перед финальной выдачей:

- видит ли клиент, что получит не только стратегию, но и механизм запуска изменений;
- выделены ли предметные блоки, которые клиент считает критичными: маркетинг / данные / команда / процессы / финансы / supply chain / CRM;
- есть ли первые 90 дней, owners, KPI, контрольные точки и ритм управления;
- понятно ли, что запускается во время проекта, а что остаётся постпроектной опцией;
- не переобещали ли фактическое внедрение, операционное управление или найм;
- снят ли риск `outcome_uncertainty` из JOLT-gate.

### Organizational interview operating-filter gate: оргинтервью должны продаваться как проверка исполнимости обещания

`proposal_organizational_interview_operating_filter_gate`

Триггер: КП содержит оргинтервью, оргдиагностику, операционную модель, сервисную модель, CX / CJM / КПО, service blueprint, внедренческую готовность, стратегию с сильными оргпоследствиями или любой проект, где нужно показать, как клиентское обещание будет выдержано организацией.

Правило: оргинтервью нельзя описывать как сбор мнений руководителей. В КП они должны показывать, как обещание компании проходит через три подфильтра операционного фильтра:

1. **CEO / shareholder.** Что собственник, акционер или генеральный директор считает допустимым результатом, риском, уровнем контроля, инвестицией и границей обещания рынку.
2. **Неоперационный бэк.** Какие функции не исполняют операцию напрямую, но собирают предложение и управляемость: продукт, маркетинг, коммерческая поддержка, digital, сервисные службы, финансы, HR, IT, аналитика, методология, проектный офис.
3. **Operations.** Что реально выдерживают производственные, сервисные, продажные, региональные, логистические, KAM / support / care и другие исполнительные контуры: владелец результата, данные, SLA, документы, CRM / IT, handoff, последняя миля и нагрузка команды.

Важно: средний слой называть **неоперационный бэк**, а не `концепт`. Это слой сборки предложения, поддержки и управляемости между верхним обещанием и операционным исполнением.

Перед такой раскладкой обязателен preflight оргструктуры. Нельзя автоматически относить службу к неоперационному бэку или operations по названию отдела. Нужно понять, какую роль она играет в конкретной компании: где находится в цепочке ценности, влияет ли на клиентское обещание, имеет ли decision rights, отвечает ли за execution / last mile, владеет ли SLA, данными, системой, документом или handoff. В некоторых структурах, например в логике ТД Комплект, без дополнительного разбора невозможно заранее сказать, является ли конкретная сервисная / коммерческая / проектная функция неоперационным бэком, operations или гибридом.

Клиентский блок для Gamma:

```markdown
## Зачем нужны оргинтервью

Мы проводим оргинтервью не ради сбора мнений, а чтобы проверить, как обещание компании проходит через три уровня:

- управленческий критерий собственника / генерального директора;
- функции, которые собирают предложение и поддерживают его исполнение;
- операции, которые должны выполнить обещание в реальной работе.

Такой фильтр позволяет заранее увидеть, где стратегия или сервисная модель не выдержит роли, данные, SLA, процессы, документы, IT-контур или нагрузку команды.
```

Внутренний QA перед финальной выдачей:

- видно ли, какие вопросы задаём каждому из трёх слоёв;
- проведён ли preflight оргструктуры: почему конкретные службы отнесены к CEO / shareholder, неоперационному бэку, operations или hybrid;
- не смешаны ли мнения CEO, неоперационного бэка и operations в один общий “внутренний взгляд”;
- показано ли, как оргинтервью будут использованы дальше: карта разрывов, операционный фильтр, КПО / CJM / service blueprint, паспорта инициатив, BPV / BPA, дорожная карта внедрения;
- не обещает ли КП, что оргвалидация доказывает клиентский спрос. Она проверяет исполнимость, риски, владельцев, данные и последнюю милю;
- переведены ли внутренние коды в клиентский язык и не торчат ли наружу BPM / BPA / BPV без необходимости.

### BPM/BPV layer gate для аналитики и внедрения

`proposal_bpm_bpv_layer_gate`

Триггер: любое Gamma-ready КП, стратегическое КП, диагностический проект, внедренческий проект, аудит, проект пересборки коммерческой / организационной / операционной системы или КП по итогам созвона.

Правило: в КП должны быть явно показаны два слоя:

- **в аналитике:** какие BPM-рамки / BPM-модули используются для диагностики, проверки гипотез, декомпозиции проблемы и сборки управленческого вывода;
- **во внедрении:** какие типы BPV / БПВ ожидаются как выход или как контур дальнейшей реализации: процессы, регламенты, роли, ритмы, артефакты, метрики, паспорта проектов, обучение, внедренческий мост.

Сквозной терминологический гейт — решение Ильи 09.10.2026:

1. Открыть действующие `BPM — Майнинг/_Каталог-BPM.md` и `BPV — Внедрение/00-Канонический реестр BPV и суб-BPV.md` в 5-м отделе. Сначала сверить код, каноническое название, предмет и границы; не расшифровывать по памяти. Более конкретный регламент уточняет предмет. Последняя прямая формулировка владельца приоритетна.
2. В клиентском КП сохранять предмет и канонические названия методов, данных, результатов и проектов. Допустимый клиентский перевод длинного названия хранить в словаре `код / каноническое название → клиентская формулировка → слайды → границы`. Удаление внутреннего кода не разрешает придумать синоним или перепутать BPM.
3. Проверить отдельно: **метод исследования → собираемые типы данных → доказательно допустимое применение**. Не заполнять пересечения матрицы ради плотности. История заказов заказчика даёт собственную экономику; сведения о конкуренте требуют независимого источника. Если прямой связи нет, убрать её или явно показать предел вывода.
4. После аннотации обновить production source, словарь и claim ledger, выполнить sweep всей деки и повторный рендер. Примеры регрессии: «досье игроков» → **анализ конкурентов**; «продукт и аргументы» → **продукт и УТП**; «карточка инициативы» → **паспорт проекта внедрения**. Экономическая аргументация цены не равна УТП; исторические факты донора не переписывать механически.
5. Будущую программу оформлять через подходящие канонические BPV / суб-BPV, их результат, объём, зависимости и приёмку. Методический адрес не означает, что полный процесс включён в стоимость, уже внедрён или принят клиентом.

**Инструментальный язык результатов — 09.10.2026.** Предпочитать инструментальный язык концептуальному при описании результатов и подхода: называть, кто использует результат, какое действие или решение выполняет и каким способом. В КП лучше «инструменты для работы» с применением каждого инструмента, чем общий набор «документов» или «концепций». Само слово «инструмент» не заменяет функцию. Форматы источников и результатов сохранять точно; концепцию, макет или план нельзя выдавать за настроенный и работающий инструмент. Не придумывать возможности, применение или эффект ради сильной формулировки. Прямое решение Ильи от 09.10.2026. В source copy проверить не только заголовок, но и соседние описания результата: инструмент / пользователь / действие или решение / способ применения. В claim ledger сохранять планируемый или фактический статус; формат документа не подменяет функциональный результат. Документы никогда не называть итогом проекта: итог — решения и инструменты, которыми заказчик выполняет конкретное действие. Документ, презентация и резюме — формы фиксации, согласования и передачи; обязательные форматы клиента сохранять отдельно. После замечания проверять описание результата, стоимость, этапы и следующий шаг по всей деке. Уточнение Ильи от 09.10.2026.

В клиентской версии не обязательно показывать внутренние коды `BPM-2`, `BPM-4`, `BPV-N` и т.п. Если коды могут перегрузить клиента, переводить их в нормальный клиентский язык:

- для `BPM-4 — Анализ баз и Формула Прибыли` сохранять клиентское название `Анализ баз и Формула прибыли`;
- для `BPM-6 — Кабинетный анализ` писать `кабинетный анализ`; аналитический результат — `анализ конкурентов` (организационная структура не относится к BPM-6);
- различать `BPM-9 — Анализ компетенций сотрудников` и `BPM-10 — Анализ CRM`; оценка компетенций не заменяет анализ воронки и CRM;
- для `BPV` указывать конкретное каноническое название проекта внедрения и его результат; в программе — паспорт с кодом, целью, границами, зависимостями и критериями приёмки.

Минимальный клиентский блок для Gamma:

```markdown
## Как устроена аналитика проекта

Мы смотрим на компанию не как на набор отдельных проблем, а как на систему:

- экономика и метрики;
- клиентский спрос и каналы;
- продукт / услуга / формат;
- процессы и операционная модель;
- команда, роли и компетенции;
- данные и управленческая отчётность;
- ритм принятия решений.

Такой анализ нужен, чтобы не лечить один симптом, а понять, какая часть бизнес-модели ограничивает рост.
```

Минимальный внедренческий блок для Gamma:

```markdown
## Что должно быть развернуто после проекта

По итогам работы мы определяем не только выводы, но и типы контуров, которые должны быть внедрены:

- управленческие процессы и регулярные встречи;
- KPI и отчётность;
- роли и ответственность;
- паспорта ключевых инициатив;
- правила работы с данными;
- обучающие материалы и передача методологии команде;
- дорожная карта внедрения и критерии контроля.

Это позволяет перейти от стратегии к управляемому внедрению.
```

Внутренний контроль перед финальной выдачей:

- есть ли в КП аналитический слайд / блок с BPM-логикой в клиентском переводе;
- есть ли в КП внедренческий слайд / блок с ожидаемыми типами BPV / БПВ;
- не перепутаны ли аналитические BPM-модули с внедренческими BPV-выходами;
- не выглядят ли коды PP как непонятный внутренний жаргон для клиента;
- связаны ли BPM/BPV с конкретным клиентским запросом, а не добавлены декоративно;
- если BPM/BPV не показаны, указать no-op причину. Для Gamma-ready КП no-op допустим только при явно коротком teaser / WhatsApp / one-pager формате.

### Adjacent Opportunity Slide: дополнительные возможности рядом с основным запросом

Approved update 11/06/2026: для публичных компаний, стратегически важных аккаунтов и типовых компаний из приоритетных отраслей генератор КП должен проверять, нужен ли отдельный Gamma-слайд:

```text
Что ещё из нашего опыта может быть актуально для вас
```

Этот слайд не расширяет базовый scope, цену или сроки. Он показывает 3-4 соседние возможности, которые могут быть релевантны клиенту, но не были прямо заявлены в запросе, транскрипте, протоколе коммерческого созвона или другом source-pack.

Писать мягко:

```text
В основной проект мы закладываем <scope>. Отдельно видим несколько соседних тем, которые можно рассмотреть позже или подключить точечно, если они подтвердятся в работе.
```

#### Trigger

Запускать проверку, если одновременно верно:

- клиент публичный, крупный, стратегически важный или типовой для приоритетной отрасли PP;
- основной запрос описывает только часть вероятной проблематики;
- открытые источники могут дать проверяемую картину отраслевых / бизнес-болей;
- дополнительный слайд повысит ценность КП, но не превратит его в навязчивую допродажу.

Не запускать, если:

- клиентский контур private / sensitive и внешний поиск нежелателен;
- пользователь просит срочный узкий КП без расширений;
- соседние опции уже ясны из источников и не требуют внешнего research;
- результат будет generic upsell без доказательной опоры.

#### External Research Prompt

Если соседние возможности не следуют из уже доступных источников, генератор должен подготовить paste-ready prompt внешнему исследователю:

```text
Задача: подготовить research return packet для дополнительного слайда КП Paper Planes.

Клиент: <название компании>
Отрасль / сегмент: <если известно>
Основной заявленный запрос: <кратко>
Что уже входит в КП: <scope>
Что НЕ делать: не переписывать основное КП, не предлагать generic-консалтинг, не выдумывать факты и инсайды.

Найди по открытым источникам 4-6 вероятных классов управленческих проблем / болей / возможностей, которые могут быть актуальны для компании или её типа, но не заявлены явно в основном запросе.

Для каждого класса дай:
1. название проблемы / возможности;
2. почему это может быть актуально именно для этой компании или отраслевого типа;
3. какие публичные признаки / факты это поддерживают;
4. насколько связь сильная: high / medium / weak;
5. какой продукт / компетенция Paper Planes могла бы быть релевантна;
6. безопасная формулировка для слайда КП в формате "Можно рассмотреть дополнительно...";
7. что нельзя утверждать без source-check.

Верни результат таблицей. Отдельно перечисли источники со ссылками и датой доступа. Не используй непроверяемые утверждения.
```

#### Research Return -> Gamma Iteration

После возврата внешнего исследователя:

1. классифицировать пункты как `client_safe / internal_only / needs_source_check / do_not_use`;
2. выбрать 3-4 strongest items;
3. переписать их в клиентский язык без внутренних кодов PP;
4. не добавлять в основной scope, цену и сроки без отдельного решения;
5. подготовить итеративный prompt для Gamma:

```text
Добавь после слайда <N> один дополнительный слайд.

Заголовок: Что ещё из нашего опыта может быть актуально для вас

Подзаголовок: Эти темы не входят в базовый scope предложения, но могут быть рассмотрены отдельно, если подтвердятся в работе.

Содержимое: 3-4 компактных блока:
1. <тема> — <почему может быть актуально> — <как Paper Planes может помочь>
2. ...

Стиль: тот же, что в текущей презентации. Не менять остальные слайды. Не добавлять цену, сроки или обязательства по этим опциям.
```

Если return packet даёт только слабые или generic идеи, записать `adjacent_opportunity_slide: no_op / weak_generic_research` и не добавлять слайд.

### BPV-03.7 MPP downstream gate после КП

После подготовки КП генератор должен проверять, нужен ли отдельный `BPV-03.7 Материалы поддержки продаж` support pack. Сам процесс подготовки КП/ТКП остаётся в `BPV-04.4`. Это не часть клиентского КП по умолчанию и не замена основному КП.

Маршрутизировать в `bpv-03-7-mpp-sales-support` (legacy dirname: `bpv-04-mpp-commercial-proposal`), если после КП остаются:

- типовые возражения, которые продажам придётся снимать отдельным материалом;
- need for one-pager / FAQ / кейсовый блок / TCO / objection map / sales-room asset;
- CRM next action, который нужно поддержать материалом;
- buyer roles, для которых нужен отдельный язык;
- proof gap, который нельзя безопасно раскрывать в КП, но можно подготовить как sales-support layer.

Не маршрутизировать, если КП полностью закрывает задачу и нет отдельного материала для применения продажами.

Если downstream выводится из презентации или защиты, до BPV-маршрута сохранить `BPM -> SI -> slide_id -> deck/version -> approval decision -> BPV-03.7` и обратную ссылку из BPV. До утверждения презентации downstream имеет статус `proposal_only`, а не принятый BPV.

### Preemptive Q&A gate: КП должно заранее снимать вопросы, которые иначе всплывают на защите

`proposal_question_preemption_gate`

Триггер: КП сложное, дорогое, стратегическое, hospitality / leisure / девелоперское, промышленное, IT / AI, внедренческое, связано с несколькими подрядчиками, волновым запуском, брендингом, обучением, командировками или договорной неопределённостью.

Правило: перед финальной выдачей КП проверить, какие вопросы клиент почти наверняка задаст на защите, и добавить в Gamma-текст явные слайды / блоки, чтобы они были сняты до созвона. Не прятать эти ответы во внутренний QA.

Минимальный preemptive-блок:

- **что входит в проект:** аналитика, стратегия, продуктовая / коммерческая система, артефакты, встречи, защита, обучение / передача компетенций, если применимо;
- **что не входит:** запуск рекламы, медиа-байинг, production, разработка сайта / приложения, юридические услуги, инженерные расчёты, постоянное операционное управление, если это не часть scope;
- **что может быть опцией:** отдельное обучение, дополнительная серия сессий, брендбук / naming / visual identity, модерация подрядчиков, подбор подрядчиков, внедренческое сопровождение, дополнительный research, sales kit, CRM / IT-readiness;
- **как работаем с подрядчиками:** кто даёт исследовательскую и смысловую рамку, кто делает визуал / production / performance, как проходят брифы, еженедельные синхронизации, промежуточная приёмка и эскалация разногласий;
- **кому принадлежат результаты:** исследования, выводы, материалы и модели передаются клиенту и могут использоваться клиентом для брифинга подрядчиков;
- **как выглядит итоговый результат:** не “презентация”, а набор решений, моделей, артефактов, управленческих ритмов, данных, материалов и критериев приёмки;
- **как проект принимается:** что считается готовым результатом, как проходят итерации, что значит “работаем до принятия продукта” и где граница разумной доработки;
- **команда:** какие роли участвуют, сколько людей в среднем задействовано, кто выходит на ключевые встречи / выезды;
- **ресурсная рамка сторон:** сколько людей участвует со стороны Paper Planes и клиента, какие роли нужны, где требуется личное время собственника / генерального директора, сколько ориентировочно человеко-часов или календарной нагрузки приходится на каждую сторону по этапам;
- **логистика:** включены ли командировки, сколько выездов ожидается, кто приезжает, какие расходы включены / не включены;
- **коммерческие и юридические условия:** цена за готовый продукт или по часам, есть ли скрытые платежи, как решается НДС / УСН, как оформляются дополнительные работы;
- **следующий шаг:** что клиент должен решить, какие данные / доступы нужны на старте, какой первый рабочий контакт после акцепта.

Если в КП отсутствует хотя бы один релевантный ответ из этого списка, а на созвоне / в источниках есть признаки тревоги клиента по этой теме, КП считается недособранным.

#### Defense-derived objection map: обязательный слой для стратегических КП

Если КП защищается перед собственником, генеральным директором, финансовым / операционным руководителем, руководителем данных / IT, маркетингом, продажами или несколькими ЛПР, генератор обязан заранее смоделировать вопросы защиты и встроить ответы в Gamma-текст. Это не отраслевое правило: оно действует для медицинских сетей, промышленности, SaaS, QSR, девелопмента, дистрибуции и любых сложных стратегических / трансформационных проектов.

Минимальная карта вопросов защиты:

| Класс вопроса клиента | Почему возникает | Что должно быть в КП до защиты |
|---|---|---|
| Что мы получим на выходе? | Клиент боится купить абстрактную стратегию, презентацию или толстый отчёт | Список управленческих решений, артефактов, инструментов, ритмов и критериев приёмки |
| Будет ли финансовый результат? | Клиент хочет ROI, но baseline ещё не проверен | Честная логика: эффект не гарантируется на старте; сначала фиксируются baseline, узкие места, метрики и механизм последующего расчёта эффекта |
| Что делать, если данных нет или они не сквозные? | У клиента часто нет готовой аналитики, CRM / ERP / MIS связки или чистой истории | План восстановления данных: новые правила трекинга, ретроспектива по косвенным признакам, опросы / интервью / временный эксперимент, ТЗ на выгрузки, data gap ledger |
| Как понять, какая стратегия правильная? | Клиент видит несколько правдоподобных маршрутов и боится выбрать неверный | Decision criteria: финансовая модель, market sizing, unit economics, клиентский / продуктовый mix, реалистичность по локациям / каналам / мощностям / команде |
| Можно ли применять разные тактики внутри одной сети / портфеля? | Клиент боится управленческого и брендового хаоса от дифференциации | Логика портфельной / филиальной / продуктовой дифференциации: где допустимы разные модели, где нельзя конфликтовать с общим обещанием бренда |
| Не повредит ли это бренду / позиционированию? | Клиент смешивает изменение инструментария с риском разрушить бренд | Блок risk-control: не допускаем конфликтующих обещаний внутри одного клиентского опыта; суббренд / разная упаковка рассматриваются только как опция с плюсами, минусами и рисками |
| Что начнётся в первые недели после акцепта? | Клиенту нужно представить старт не как “подпишем и когда-нибудь начнём” | Стартовый протокол: оргструктура / интервью, данные / ТЗ на выгрузки, клиентские / конкурентные проверки, weekly sync, первая гипотезная сессия |
| Кто и сколько времени нужен со стороны клиента? | Клиент боится перегрузить команду или не понимает цену участия | Ресурсная рамка клиента: роли, нагрузка, данные, интервью, решения, где нужно время собственника / топ-команды |
| Кто подтвердит, что PP умеет такое делать? | Перед решением клиенту нужны proof и социальное доказательство | Референсный путь: 2–3 разрешённых референса / кейса, контактные лица или безопасный talk-track; если референсов нет, честный `reference_gap` |
| Что будет после базового проекта? | Клиент боится остаться один на один с внедрением | Continuity offer: клиент внедряет сам, PP подключается точечно, регулярное сопровождение, success fee / management fee только при отдельном решении |

Готовый клиентский блок для Gamma:

```markdown
## Что станет понятно по итогам проекта

Проект не обещает финансовый эффект до того, как мы увидим реальные данные, ограничения и baseline. Его задача — создать управленческую основу, на которой эффект можно считать и реализовывать.

По итогам работы у команды будет:

- карта ключевых ограничений и точек роста;
- критерии выбора между возможными стратегиями;
- набор приоритетных проектов / инициатив;
- первые метрики, по которым можно считать эффект;
- понимание, какие решения можно запускать сразу, а какие требуют дополнительной проверки;
- план перехода от выводов к внедрению.
```

Готовый блок про отсутствие данных:

```markdown
## Если часть данных сейчас не собрана

Отсутствие сквозной аналитики не блокирует проект, но меняет логику работы. В этом случае мы не делаем вид, что данных достаточно, а собираем временный контур проверки:

- описываем, какие данные нужны для решения;
- формируем ТЗ на выгрузки и правила сопоставления источников;
- восстанавливаем часть истории по косвенным признакам;
- дополняем количественные данные интервью / опросами / проверками;
- запускаем ограниченный период корректного трекинга;
- отдельно фиксируем, какие выводы можно делать сразу, а какие требуют накопления данных.
```

Готовый блок про старт после акцепта:

```markdown
## Как начинается работа

После положительного решения мы запускаем три параллельных трека:

1. Управленческий трек: оргструктура, список интервью, календарь сессий и weekly sync.
2. Данные: карта источников, ТЗ на выгрузки, правила обезличивания / доступа и первичная проверка качества данных.
3. Внешняя и клиентская проверка: список клиентов / объектов / конкурентов, программа интервью, опросов, тайных покупателей или иных проверок, релевантных проекту.

К концу первых недель у клиента должна появиться не финальная стратегия, а первая карта гипотез и дерева решений, которую можно обсуждать с управленческой командой.
```

Готовый блок про разные тактики внутри сети / портфеля:

```markdown
## Можно ли использовать разные модели внутри одной компании

В сетевой, портфельной или мультипродуктовой модели единая стратегия не всегда означает одинаковую тактику для всех точек, продуктов или клиентских сегментов.

Мы отдельно проверяем:

- где разные модели экономически оправданы;
- где дифференциация улучшает загрузку, маржинальность или LTV;
- где она создаёт риск для бренда или клиентского опыта;
- какие элементы должны оставаться едиными;
- какие элементы можно адаптировать под локацию, сегмент, продукт или канал.

Разные тактики допустимы только там, где они не создают конфликтующих обещаний для клиента и управляемы операционно.
```

Внутренний QA перед финальной выдачей:

- выписаны ли 8–12 вероятных вопросов защиты из source-pack, а не из общих фантазий;
- какие вопросы уже сняты в самой Gamma, а какие остались только для устного talk-track;
- виден ли честный ответ про финансовый эффект: `baseline first`, затем KPI / effect model;
- есть ли путь при отсутствии данных: новые правила сбора, ретроспектива, proxy, field checks, временный эксперимент;
- есть ли decision criteria, если клиент выбирает между качеством / количеством, CAPEX / бережливостью, ростом / маржой, единым брендом / дифференциацией, in-house / PP / подрядчиком;
- показано ли, почему разные тактики внутри сети / портфеля могут быть нормальны и где граница брендового риска;
- есть ли стартовый протокол первых 2–4 недель: люди, данные, проверки, weekly sync, первая гипотезная сессия;
- есть ли ресурсная рамка клиента и Paper Planes;
- есть ли референсный путь: кого можно дать, что именно этот референс доказывает, что нельзя обещать по чужому кейсу;
- если вопрос ожидаем, но сознательно не включён в КП, указать `defense_talk_track_only` и причину.

Если после защиты КП клиент задаёт вопрос из этой карты, а в КП не было соответствующего блока, это считается сигналом для улучшения skill / правила, а не просто “нормальным вопросом клиента”.

### Resource Matrix Gate: нагрузка клиента и Paper Planes

`proposal_resource_matrix_gate`

Триггер: стратегическое / комплексное КП на 8+ недель, цена 900 тыс. ₽+, вовлечены собственник, топ-команда, интервью, данные, паспорта проектов, обучение или внедренческий мост.

Правило: в КП или приложении должен быть явный блок `Ресурсная рамка проекта`.

Минимально показать:

- **Paper Planes:** партнёр / ведущий консультант / аналитик / дополнительные эксперты; кто выходит на какие встречи; кто держит основную работу; ориентировочная трудоёмкость команды PP по этапам;
- **клиент:** собственник / генеральный директор, куратор проекта, 5–8 руководителей, IT / аналитик / бухгалтерия / CRM-ответственный, сотрудники для интервью, клиенты для интервью; где участие обязательно, где достаточно делегирования;
- **календарная нагрузка:** по этапам `анализ -> паспорта проектов -> организационно-инструментальная часть`, например часы в неделю и разовые интервью / сессии;
- **конкурентное время:** какие встречи нельзя заменить письмами, где нужна синхронная работа собственника, какие данные можно подготовить асинхронно;
- **границы:** оценка человеко-часов является плановой, не почасовой тарификацией; стоимость проекта фиксированная, если scope не меняется.

Если клиент спрашивает `сколько людей`, `сколько часов`, `какие ресурсы с нашей стороны`, `какая нагрузка на собственника`, `кого выделить`, `сколько конкурентного времени`, это не вопрос “для ответа в чате”, а сигнал, что КП было недособрано по ресурсной рамке. В следующей версии КП этот блок должен появляться заранее.

### Timeline Calibration Gate: не занижать сроки сложных КП

**Уточнение Ильи 08.10.2026 — типовой классический проект маркетинговой стратегии.** Общий срок такого проекта — **14 недель**, включая анализ, стратегические решения / паспорта проектов и организационно-инструментальную часть. Не переносить на него автоматически общие диапазоны 16–20 или 20–28 недель. Семь недель аналитического этапа не являются сроком всего проекта. Рабочий календарь: анализ 1–7, стратегические решения 6–11, инструменты управления и передача 10–14; ранняя подготовка следующего блока не означает принятия решения до проверки его оснований. В разделе D структуры ABCD обязательна отрисованная Гантт-диаграмма: работы, недели, связь с задачами клиента, результаты и зависимости. Отклонение от типового срока обосновывать конкретным изменением объёма, доступности или ресурса. Основание: прямая правка Ильи в КП «Гофромир»; это правило класса проектов, цена и клиентские факты в него не переносятся.


**Порядок этапов и состав договора — разные решения (уточнение по правкам Ильи от 06.10.2026).** Указание «сначала аналитика», «сначала оценка рынков и сегментов» или отказ от заранее выбранного сегмента задаёт очерёдность и способ выбора. Оно само по себе не исключает позиционирование, продажи, обслуживание и внедрение из проекта и цены. Не превращать порядок работ в «первый договор только на аналитику» без прямого ограничения владельца. Раздельно фиксировать: что входит в проект, в какой последовательности выполняется, от какого результата зависит содержание следующего этапа, кто исполняет и что покрывает цена. Если Илья включает перечисленные блоки в проект, сквозь КП обновить состав, результаты, роли, календарь и цену; аналитика может определять содержание последующих работ внутри того же договора. Платёжные доли не являются указанными датами или согласованными событиями оплаты: эти условия не придумывать.

**Проверка отложенной работы внутри цены — уточнение Ильи по КП Сухина, 10.10.2026.** Если клиент просит выполнить анализ базы позже, сначала отразить в production source три независимых поля: подготовительные мероприятия → момент начала глубокого анализа → включение в текущую цену. «Позже» без прямого исключения не означает новый договор или доплату. По каждой такой работе сверять исходник, результаты, календарь, ценовой слайд и коммерческий реестр: включённая работа не может одновременно стоять в списке отдельных опций. Для Сухина подготовка и глубокий анализ базы входят в 1,5 млн ₽ и 12 недель; эти клиентские условия не переносить как общий тариф. Регрессионная проверка должна искать и отменять прежние исключения во всём клиентском материале, а не только на аннотированном слайде.

`proposal_timeline_calibration_gate`

**Правило владельца от 23.09.2026 — комплексные КП «аудит → инструменты → внедрение».** Аудит занимает **7 недель**: это наиболее сложный и комплексный этап. Не сокращать его до 4 недель и не делить общий срок механически на 4+4+8. Разработку инструментов и внедрение допускается частично совмещать: внедрение начинается по готовности согласованных инструментов, пока разработка остальных продолжается. Общий календарь считать по объединению недель этапов, а не по сумме их длительностей. Для проекта на 16 недель рабочий пример: аудит 1–7, инструменты 8–12, внедрение 11–16; перекрытие — недели 11–12. Точные границы последних двух этапов зависят от проекта, аудит 7 недель сохраняется, если Илья прямо не задал иное. Это правило приоритетнее общих ориентиров ниже для данного класса КП; самостоятельный стратегический аудит другого объёма не приравнивать автоматически к этапу комплексного проекта.

Перед выдачей КП обязательна сверка исходника, таблицы сроков, схемы, описаний этапов и коммерческих условий: везде аудит 7 недель, одинаковые интервалы, явно показанное перекрытие инструментов и внедрения, общий срок сходится. При расхождении исправлять до вёрстки и повторять проверку после неё.

Триггер: стратегическое / трансформационное КП, несколько бизнес-контуров, 3+ функции, GR / ассоциация / партнёрская сеть / IT-архитектура / внедренческий мост, цена 1,5 млн ₽+, участие собственника и топ-команды, интервью с внешними сторонами или необходимость согласования артефактов.

Правило: срок КП считать не по внутренней скорости Paper Planes собрать анализ или презентацию, а по календарному времени, за которое клиентская организация реально проходит:

- сбор и проверку данных;
- интервью и внешние подтверждения;
- управленческие развилки;
- согласование гипотез и границ scope;
- разработку паспортов инициатив / launch-kit;
- проверку решений с топ-командой;
- подготовку ролей, ритмов, материалов и инструментов;
- передачу решений в рабочий контур;
- паузы между встречами, недоступность людей, праздники, командировки и циклы решений.

Запрещено автоматически ставить 8-12 недель для сложного стратегического проекта только потому, что артефакты можно быстро написать. 8-12 недель допустимы для компактного диагностического проекта, нишевого КП, стратсессии, one-track исследования или узкой подготовки артефакта. Для широких проектов это почти всегда риск недооценки.

Калибровочные ориентиры:

| Тип КП | Нормальный срок | Когда можно короче |
|---|---:|---|
| Нишевое КП / один функциональный контур | 6-10 недель | если есть источник, владелец и быстрый доступ к данным |
| Компактная стратсессия с подготовкой и артефактами | 8-10 недель | если нет глубокой диагностики и внешних интервью |
| Стратегический аудит / глубокая диагностика | 12-16 недель | если scope строго ограничен анализом |
| Стратегическое КП с 2-3 контурами и паспортами инициатив | 16-20 недель | если сильный клиентский куратор и scope ограничен архитектурой / launch-kit |
| Трансформационное КП с коммерцией, оргмоделью, IT/данными и внедренческим мостом | 20-28 недель | если требуется не только проектирование, но и глубокая подготовка внедрения |
| КП с GR / ассоциацией / институциональной архитектурой | 16-20 недель | если GR-часть концептуальная: архитектура, нарратив, stakeholder map, материалы и roadmap без внешней валидации / юридической регистрации |
| КП с GR / ассоциацией / внешними стейкхолдерами и валидацией | 28-36 недель | если в scope входят внешние интервью, согласования, юридический контур, проверка с участниками рынка или подготовка к фактическому запуску института |

Для каждого сложного КП нужно явно показать, почему выбран именно такой срок:

- сколько контуров идёт параллельно;
- какие блоки можно распараллелить;
- где нужны последовательные управленческие решения;
- какие внешние стороны или данные влияют на календарь;
- что можно сделать в базовом проекте, а что лучше вынести в сопровождение после него.

Если пользователь указывает цену, но не указывает срок, генератор обязан выбирать срок консервативно, но не раздувать календарь автоматически. Сначала различать `архитектура / launch-kit` и `фактическая реализация / внешняя валидация`. Если scope ограничен проектированием, паспортами, материалами и управленческой подготовкой запуска, срок часто может быть 16-20 недель даже при сложной теме. Если scope включает внешние согласования, юридическую регистрацию, полевую проверку с участниками рынка или внедрение, срок увеличивается.

Готовый блок для Gamma / ответа клиенту:

```markdown
## Ресурсная рамка проекта

Проект рассчитан на 12 недель. Стоимость фиксированная: оценка часов ниже нужна не для почасовой тарификации, а чтобы заранее спланировать нагрузку сторон.

### Команда Paper Planes

| Роль | Участие | Ориентировочная нагрузка |
|---|---|---|
| Партнёр проекта | Ключевые разборы, диагностика, приоритизация, защита решений | 25–40 ч. за проект |
| Ведущий консультант | Основной контакт, интервью, анализ, сборка выводов и паспортов проектов | 120–170 ч. за проект |
| Аналитик | Данные, документы, конкурентный анализ, визуализация, поддержка паспортов | 90–130 ч. за проект |
| Профильный эксперт | Точечные разборы по финансам / продажам / HR / IT, если нужно | 15–30 ч. за проект |

Итого со стороны Paper Planes: ориентировочно 250–350 человеко-часов за 12 недель.

### Команда клиента

| Роль | Зачем нужна | Ориентировочная нагрузка |
|---|---|---|
| Собственник / генеральный директор | Управленческий контекст, выбор приоритетов, принятие решений | в среднем 2 ч./нед.; больше на старте, диагностике и финальной защите |
| Куратор проекта | Организация встреч, сбор данных, быстрые согласования | 30–60 мин./нед. |
| 5–8 ключевых руководителей | Интервью, проверка выводов, участие в обсуждении паспортов | 1–1,5 ч. на интервью + точечные встречи |
| IT / финансы / CRM / аналитика | Выгрузки, пояснение данных, сверка цифр | 6–12 ч. суммарно |
| Сотрудники и клиенты для интервью | Проверка реальной практики, клиентского пути и внутренних разрывов | по согласованному списку |

Итого со стороны клиента: обычно 70–120 человеко-часов за 12 недель, распределённых между несколькими людьми.

### Где нужно конкурентное время собственника

1. Старт проекта и уточнение управленческой задачи.
2. Разбор результатов диагностики.
3. Выбор 5–8 приоритетных проектов.
4. Защита паспортов проектов и назначение владельцев.
5. Финальная сессия: ритм контроля, критерии приёмки и следующий шаг.

Часть данных, документов и комментариев можно готовить асинхронно. Но ключевые управленческие решения лучше принимать синхронно: именно там экономится время команды и снижается риск сделать хороший анализ, который не будет внедрён.
```

Особенно важно для hospitality / leisure / девелоперских объектов:

- дать клиентское объяснение `продуктовой системы`: как функциональные зоны, сценарии гостей, пакеты, F&B / SPA / размещение / активности / арендаторы / партнёры взаимно усиливают выручку и повтор;
- показать, что продуктовая система будет не метафорой, а пошаговой моделью: элементы, связки, пакеты, customer journeys, матмодель, правила запуска и управления;
- отдельно показать работу с волновым запуском: что стартует первым, как ранние объекты не ломают будущую концепцию, какие коммуникации и продукты вводятся по этапам;
- отдельно показать контур ресторанов / F&B и смежных учётных систем, если на объекте есть рестораны, кафе, банный / SPA / медицинский / экскурсионный / номерной фонд;
- объяснить, что исследовательская часть PP может быть единой evidence-base для брендинга, архитектуры коммуникаций, подрядчиков и дальнейших маркетинговых решений;
- заранее развести branding / naming / visual identity, рекламу и performance: что PP делает самостоятельно, что может модерировать, а что лучше отдавать профильным подрядчикам.

### Каноническая трёхэтапная структура стратегического проекта

Для стратегических, трансформационных и широких коммерческих КП Paper Planes по умолчанию использовать **ровно 3 этапа**. Не добавлять “этап 4” только потому, что в Gamma-нарративе удобно разнести темы по разным слайдам.

Канонические этапы:

1. **Анализ** — диагностика, верификация вводных, работа с данными, интервью, карта проблем / гипотез / ограничителей.
2. **Разработка паспортов проектов** — перевод выводов анализа в приоритетные инициативы, паспорта проектов / launch-kit, дорожную карту, эффекты, владельцев и критерии приёмки.
3. **Организационно-инструментальная часть** — роли, ритмы, инструменты, шаблоны, управленческие контуры, обучение / передача методологии, подготовка команды к запуску.

Правила применения:

- Если внутри проекта есть продуктовая стратегия, бренд-архитектура, канальная модель, S&OP-lite, CRM/BI-readiness, финмодель или оргструктура, это не отдельные этапы 4/5/6, а содержательные модули внутри трёх этапов.
- В Gamma можно давать отдельные слайды по продукту, каналам, бренду, оргмодели, IT/данным и внедрению, но в блоке `Этапы работ` они должны быть сведены к трём этапам выше.
- Исключения возможны только если пользователь явно просит другой формат или продуктовая карточка / договорная рамка требует иной юридической структуры.
- Если ранее в черновике появился этап 4, перед финальной выдачей сжать его в этап 2 или 3 и проверить, что клиент видит трёхэтапную логику: `анализ -> паспорта проектов -> организационно-инструментальная часть`.

### Опциональные классы работ и приложения к КП

`optional_scope_gate`

Если в материалах клиента найден важный, но не обязательный для первого scope класс работ, не встраивать его автоматически в основной проект. Проверить, не лучше ли подать его как **опциональное приложение** с отдельной ценой, сроком и аргументацией.

Типовые признаки опционального приложения:

- тема явно видна в данных / созвоне, но расширяет проект за пределы основного обещания;
- клиенту полезно увидеть, что Paper Planes заметили разрыв, но основной оффер должен остаться сфокусированным;
- работа может идти после основного проекта или частично параллельно;
- есть отдельный результат, который можно принять и оценить;
- добавление темы в основной scope раздувает КП, цену или сроки.

Как писать в Gamma:

- основной проект остаётся первым и самодостаточным;
- после основных коммерческих условий добавить блок `Опциональное приложение` или `Дополнительный модуль`;
- объяснить, где в документах / созвоне увиден разрыв;
- показать, что входит, зачем это нужно, какой результат будет на выходе;
- отдельно указать стоимость и влияние на сроки: например `основной проект — 1,5 млн ₽ / 12 недель`; `с опцией — 1,8 млн ₽ / 16 недель` или `+4 недели`, если модуль не параллелится;
- если часть работы можно распараллелить с основным проектом, прямо указать это.

Примеры опциональных классов работ: S&OP-lite, CRM/BI-readiness, углублённый финансовый контур, внедренческое сопровождение, обучение команды, аудит процессов, отдельный customer research, брендбук / sales kit, автоматизация.

### Источник обязателен для КП по созвону / документу

`source_required_for_proposal`

Триггер: пользователь просит КП “по Notion”, “по созвону”, “по документу”, “по приложенному файлу”, “по материалам клиента”, “по брифу” или близко.

Правило:

- если заявленный источник недоступен, не выдавать финальное КП;
- допустим только черновик с явной маркировкой `не для отправки / не финальная версия`, если пользователь просит двигаться без источника;
- сначала попытаться восстановить доступ: connector, локальный файл, экспорт, приложенный PDF/MD/DOCX, текст в чате;
- если доступ не восстановлен, запросить у Ильи экспорт / текст / файл и явно назвать источник, который блокирует финальную генерацию;
- не компенсировать недоступный источник памятью, реестром или старым intake, если пользователь просит именно source-based КП.

Анти-триггер: пользователь явно говорит “сделай по памяти”, “по тому, что есть”, “без источника”, “черновик для размышления”.

### Интервью покупателей: клиенты и неклиенты — уточнение Ильи 09.10.2026

В КП по стратегии и исследованиям покупателей в методе, составе работ, выборке и календаре явно писать «клиенты и неклиенты», а не ограничивать название действующей клиентской базой. Канонический BPM-3 сохраняет название; состав респондентов уточняется отдельно. Различать действующих и ушедших клиентов, отказавшихся покупателей, потенциальных покупателей и покупателей других поставщиков. В сложном B2B планировать самостоятельный поиск, рекрутинг и резерв; объём и покрытие определять по сегментам, ролям и пробелам доказательств без универсальной доли неклиентов. Опыт обслуживания подтверждают клиенты; неклиенты дают критерии выбора, альтернативы и условия первого заказа. После аннотации проверять все будущие работы и Гантт; исторический кейс не расширять без физического источника.

### Сквозная связь КП с задачами физического брифа — решение Ильи 09.10.2026

До построения этапов прочитать физический бриф и сохранить номера, предмет и самостоятельный результат каждой задачи. В существующем production source вести таблицу: задача клиента + локатор → работы и методы / входы → этап → инструмент и применение → слайды и релевантный кейс → календарь → критерий приёмки. Проверить покрытие каждой задачи и отсутствие работ без задачи или явного методического обоснования; общую работу, которая отвечает на несколько задач, не дублировать в стоимости.

Три этапа, тематические разделы, методы и критерии приёмки не заменяют нумерацию задач клиента. На обзорном слайде этапов показывать связанные номера и названия задач, работы и результаты; если задача проходит несколько этапов, разводить её результаты по ним. План, бюджет, прогноз, риски и мониторинг внутри задачи оформления стратегии не терять за коротким названием этой задачи. На содержательных слайдах, в инструментах, кейсах, Гантте, приёмке и цене сохранять ту же трассу. Общая подпись «задачи 1–6» не доказывает покрытие; подпись предмета слайда не означает, что он один закрывает все перечисленные задачи.

Отделять клиентское требование от метода и дополнительного предложения PP. Связь должна быть содержательной: вход / основание выбора, работа, результат, применение или приёмка. Кейс показывает переносимый метод и границы, а не уже полученный эффект клиента. После аннотации сначала обновить production source, реестр утверждений и словарь нотации, затем проверить всю деку и получить свежие receipts; локальная правка PDF не закрывает замечание.

#### Покрытие исследовательского состава: рынок и конкуренты не теряются — решение Ильи 16.10.2026

Триггер: в первичке, действующем продукте или принятом объёме есть рынок, конкуренты либо несколько самостоятельных исследовательских направлений. Выполнять до построения слайдов и повторно перед первым клиентским экспортом; это усиление существующей таблицы покрытия, не отдельный реестр.

- Полностью прочитать деловую часть доступной первички. Капсула / intake / summary служит навигацией, но не заменяет transcript при наличии доступа. Приватные и посторонние фрагменты исключать; говорящего не определять по владельцу записи или общему каналу.
- В таблице покрытия отдельно сохранить каждый включённый трек: **запрос и локатор → метод / данные → результат и решение → страницы → календарь и ценовой блок → приёмка**. Пометка «общий аудит» и слово «конкуренты» на обложке не доказывают покрытия. Исключённое или опциональное направление обозначить с основанием; не молча вычёркивать и не добавлять весь каталог услуг.
- Для рынка раскрыть предмет и границы оценки, структуру / географию спроса, источники и способ отделить общий объём от доступной клиенту возможности. Для конкурентов — критерий выбора прямых и косвенных альтернатив, анализ предложения, позиционирования и продвижения; тайные обращения включать, когда они обсуждены или обоснованы принятым объёмом. Метод, тип данных и будущий вывод не смешивать; видимость рекламы не равна эффективности, недоступная экономика конкурента не обещается.
- Не сужать клиентское исследование до лояльной базы: сохранять требуемые группы клиентов и неклиентов, бывших, отказавшихся и покупателей альтернатив, способы рекрутинга и ограничения доступа. Не переносить географию или бизнес другого участника на заказчика.
- Провести внешние выводы в те решения, которые реально входят в проект: сегменты, продукт, позиционирование / УТП, каналы, сценарную экономику и паспорта проектов. Если реализация включена, показать соответствующие рабочие инструменты, действия пользователей и обучение; если заказан только анализ, остановиться на аналитическом результате и не расширять объём.
- Повторно проверить обложку, методику, результаты этапов, календарь, стоимость и приёмку. Подробность финансового, операционного или IT-блока не компенсирует отсутствие рынка и конкурентов. Неясное слово об автоматизации уточнять; из упоминания IT/МИС не выводить заказ на ИИ.

Квитанция: **«покрытие исследовательского состава — пройдено / не пройдено»**, с локаторами строк таблицы и страниц, а также явно открытыми группами / данными. При пропущенном включённом треке сначала исправить исходник и все производные, затем повторить проверку. Для узкого CRM/IT-проекта без внешнего исследовательского запроса полный анализ рынка не обязателен. Цена, срок и конкретный набор методов одного клиента не становятся нормой для всех КП.

### Итог КП и внутренний контроль — жанровое уточнение Ильи 09.10.2026

Итоговый клиентский слайд показывает, какие задачи брифа входят в предложение и какие конкретные результаты получит заказчик. Строить его по исходной нумерации задач, а не по внутреннему QA-чек-листу. Проверку источников, пересчёта, готовности и качества хранить в production source и QA receipt; клиентскую приёмку оформлять отдельно через результаты, решение заказчика и порядок согласования. До выполнения проекта писать будущие результаты, не утверждать, что расчёты уже проверены, инструменты работают или эффект достигнут. Если Илья меняет жанр слайда, обновить intent, visual type, claim ledger и текст, затем рендер и свежие проверки; одной замены заголовка недостаточно.

### Плотность Gamma-КП после созвона и материалов

`gamma_density_gate`

Триггер: КП строится после созвона, Notion-страницы, PDF/документов клиента, таблиц, презентаций, CRM-заметки или другого source-pack.

Правило: перед финальной выдачей Gamma-ready КП проверить, что текст не стал generic и сохранил доказательную плотность.

Минимальный density-check:

- есть конкретные цифры клиента: выручка, цель, просадка, объём, география, CSI, база, сроки, стоимость, если они были в источниках;
- есть язык клиента / формулировки боли, а не только наша интерпретация;
- есть специфические разрывы из источников;
- есть source-derived аргументация: где именно мы увидели проблему и почему предлагаем такой scope;
- есть артефакты и управленческие решения на выходе;
- есть кейсы / доноры / референсы, если скилл требует доказательную базу;
- есть внутренний routing / MEDDPICC QA, если КП сложное B2B;
- файл/ответ не короче и беднее, чем нужно для Gamma-защиты, если пользователь не просил one-pager.

Анти-триггер: пользователь явно просит короткий one-pager, teaser, WhatsApp-резюме, письмо или ультракороткий вариант.

### Разделять клиента, источник лида и партнёрский канал

`entity_origin_split`

Триггер: лид пришёл через партнёра, клуб, акселератор, событие, referral, Soroka, другой бизнес PP, образовательный продукт, Telegram/YouTube-контент или регионального чемпиона.

Правило:

- отдельно фиксировать `client_entity`: кто покупатель / клиентская сущность;
- отдельно фиксировать `lead_origin`: откуда пришёл лид;
- отдельно фиксировать `partner_channel_candidate`, если источник может стать партнёрским каналом;
- отдельно фиксировать регион, если он важен для источника или клиента;
- фиксировать эти поля не только для аккуратного trace КП, но и как будущий источник статистики: конверсия по источникам, партнёрским каналам, регионам, типам событий, ICP-fit, win/loss и вклад в пирамиду метрик;
- если источник даёт новый факт для пирамиды метрик, добавлять его в коммерческий реестр / backlog источников метрик, а не оставлять только в тексте КП;
- не называть источник лида клиентом, если покупателем является другая сущность;
- в КП продавать клиенту, а источник использовать только как context / source trace / partner analytics.

Анти-триггер: партнёр / клуб / источник сам является покупателем и адресатом КП.

### Metric trace hook для коммерческих фактов

`commercial_metric_trace_hook`

Триггер: создан / обновлён лид, проведён созвон, подготовлено КП, КП отправлено, получено устное да, win/loss/no-now, reengage, referral, partner/event lead, cross-business-lead или post-hoc восстановлена сделка.

Правило:

- каждый коммерческий факт должен иметь маршрут в пирамиду метрик или явную причину `no_metric_signal`;
- primary storage для P1 commercial trace: `Реестр коммерческого происхождения проектов`, колонка `Связь с пирамидой метрик`;
- candidate / спорные / новые поля: блок `Бэклог источников и сигналов для пирамиды метрик` в том же реестре;
- proposal-level storage: архив КП и internal `commercial_origin_trace`;
- status/source storage: Notion / CRM / Calendar / Soroka / Gmail / Telegram-source, если они были источником;
- downstream finance storage: sales forecast / договор / счёт / РНП-3 только после win / verbal yes / invoice-ready события;
- если `Lack_of_data` уже установил место хранения метрики, использовать его как source-of-truth для `metric_storage_primary`; если место не установлено, добавить сигнал как `data-lack / needs-storage-definition`.

Минимальные поля hook-проверки:

```yaml
commercial_metric_trace:
  metric_storage_primary:
  metric_storage_secondary:
  p1_metric_fields:
  p4_downstream_fields:
  data_lack_status: sourced / partially_sourced / needs_storage_definition / no_metric_signal
  source_of_truth:
  next_metric_action:
```

Нельзя оставлять полезный для пирамиды факт только в чате, Notion, КП-тексте или памяти агента. Если пользователь говорит, что КП отправлено или сделка получила новое состояние, сначала обновить коммерческий реестр / backlog, затем уже делать summary, tunnel или следующий КП.

Внутренний routing для Gamma-версии должен быть достаточно детальным:

- архетип проекта;
- продуктовый маршрут по витрине;
- BPM / BPV / BPA / SI / SIEF-пакет;
- ПВЦЗ / PCWZ-сходства;
- кейсы и референсы;
- positioning-message routing;
- MEDDPICC QA;
- что можно показывать клиенту, а что оставить во внутреннем слое.

Важно: клиентский Gamma-текст не должен выглядеть как выгрузка внутреннего реестра. Коды `BPM`, `SI`, `BPV`, `BPA`, `SIEF`, `ПВЦЗ`, `PCWZ` указываются во внутреннем routing или в комментариях подготовки. В самих слайдах они переводятся в язык работ, артефактов, решений и управленческой пользы.

### Positioning-message routing для КП

Перед написанием КП генератор должен выбрать не все брендовые сообщения PP, а 1 главную ось оффера и 1-2 поддерживающих сообщения. Источник канонических сообщений — клиентские политики 2026-2029 и их месячная калибровка.

Минимальный внутренний routing:

```yaml
positioning_message_routing:
  primary_message:
  supporting_messages:
  client_language_translation:
  client_language_raw:
  client_language_tags:
  client_jtbd:
  domain_route_suggested: hours / knowledge / code / capital / downsell / unknown
  jtbd_route_fit: fit / overserve / underserve / unclear
  overserve_risk: yes/no/unknown
  underserve_risk: yes/no/unknown
  manageability_language_fit: high / medium / low / unknown
  proof_assets:
  competitor_contrast:
  do_not_use:
  status_from_monthly_review: active / watch / revise / unknown
```

Правила:

- не вставлять в КП все 3-7 сообщений одновременно;
- переводить сообщение в язык клиента, а не писать внутренний слоган;
- если КП собирается из заявки, транскрипта или заметок созвона, сохранить сырой язык клиента и теги спроса: стратегия / эффективность / внедрение / прибыль / продажи / AI / процессы / контроль / управляемость / другое;
- фиксировать `client_jtbd`: какую работу клиент нанимает PP сделать, и какой доменный маршрут логичен: "Часы", "Знания", "Код", Downsell или смешанный путь;
- проверять `JTBD -> route fit`: не продаём ли мы тяжёлый консалтинг там, где достаточно Knowledge / Code / Downsell, и не отдаём ли в дешёвый вход core consulting opportunity;
- подтверждать сообщение доказательством: кейс, МПП, продуктовая витрина, методология, цифра, референс, delivery-модель;
- если сообщение имеет статус `watch` или `revise`, использовать его осторожно и не делать единственной осью КП;
- если КП не показывает, почему именно PP лучше релевантной альтернативы клиента, оно недособрано.

Типовые соответствия:

| Ситуация КП | Наиболее вероятная ось |
|---|---|
| стратегическое КП владельцу | PP повышает управляемость бизнеса, а не просто пишет стратегии |
| внедрение после стратегии | стратегия должна доживать до решений, ролей, процессов, данных, метрик и ритма |
| AI / code / data КП | PP соединяет стратегию, операционную модель, AI / code и управленческий ритм |
| старый клиент / Reengage | клиент покупает способность удерживать изменения после проекта |
| методологическое / NPD КП | хороший проект оставляет актив: методику, кейс, fullkit, код, данные, стандарт или продуктовый маршрут |

Типовые JTBD для классификации причины обращения:

| JTBD | Что проверить в КП |
|---|---|
| выбрать фокус роста / новый рынок | есть ли стратегия, GTM, исследование, отраслевой маршрут |
| вернуть управляемость прибыли / cash | есть ли связь с финмоделью, метриками, ОСР, New Delivery |
| построить решения на данных | есть ли KPI, аналитическая фабрика, IT-readiness, AI / low-code |
| получить временную функциональную экспертизу | ясно ли, почему PP нужен вместо найма человека в штат |
| высвободить время руководства | есть ли делегирование, triage, проектный офис или операционная модель |
| провести изменения | есть ли change-management, обучение, ритм внедрения |
| снизить издержки / WIP | есть ли процессы, автоматизация, leakage logic |
| расставить приоритеты инициатив | есть ли gate / portfolio / ROI-логика |
| развить руководителей и команду | есть ли HR / ИПР / управленческая команда / культура |
| разблокировать политический тупик / sounding board | есть ли независимая фасилитация, governance, решение спорной развилки |
| подать сигнал рынку / инвесторам | есть ли investor-ready narrative, proof, брендовый контур |
| снизить риск ЛПР | есть ли decision log, альтернативы, обоснование разумного решения |

### 9 рычагов роста как карта внедряемости для стратегических КП

Для стратегических и трансформационных КП генератор обязан проверять предложение через модель 9 рычагов роста:

1. стратегия;
2. финансы;
3. маркетинг / клиентские политики;
4. продажи;
5. бизнес-процессы;
6. организационная структура;
7. HR и модель компетенций;
8. автоматизации и целевая модель данных;
9. культура.

Логика применения:

- стратегия, финансы и клиентские политики задают верхний контур решений;
- продажи часто находятся между клиентскими политиками и бизнес-процессами, поэтому коммерческие изменения нельзя описывать только как “продажи”;
- стратегическая ставка порождает новый образ организации: как компания зарабатывает, кому обещает ценность, как принимает решения, какие функции становятся ключевыми и какие ресурсы должны быть устроены иначе;
- процессы, оргструктура, HR/компетенции, IT/данные и культура не являются “нижними доработками” после стратегии; они являются организационной проекцией выбранной ставки;
- автоматизацию нельзя предлагать как самостоятельное спасение, если не приняты решения по стратегии, деньгам, клиентским политикам и процессам.

Граница применения:

- для стратегических, трансформационных и широких коммерческих КП 9 рычагов являются полноценной картой внедряемости и должны быть видны в клиентской логике;
- для нишевых / узких КП, например CRM, настройка дашборда, отдельное исследование, регламент, обучение, точечная автоматизация, 9 рычагов используются как лёгкая внутренняя проверка границ scope;
- в нишевом КП не нужно разворачивать все 9 рычагов наружу, если это раздувает оффер и уводит от конкретной задачи;
- однако даже в нишевом КП нужно коротко проверить, не является ли узкая задача симптомом более высокого стратегического или организационного разрыва.

Для каждого релевантного рычага КП должно указывать два результата:

- **артефакты:** решения, правила, документы, модели, шаблоны, карты, регламенты;
- **ритмы:** комитеты, регулярные встречи, gate-решения, синхронизации, план-факт, управленческие циклы.

Для каждого target-рычага должна быть видна причинная цепочка: `результат анализа -> требование к целевой системе -> детальный дизайн -> первый внедренческий цикл -> критерий самостоятельного воспроизводства`. Верхние рычаги, изученные только как контекст, заканчиваются концептуальными требованиями; target-рычаги раскрываются до конкретных артефактов, владельцев, интерфейсов, метрик и ритмов.

Если стратегическое КП предлагает только стратегию и финмодель, но не показывает, какие нижние рычаги понадобятся для внедрения, оно считается неполным.

Важно:

- IT/данные нельзя сводить только к дашбордам, аналитике SKU, CRM или отдельной автоматизации;
- новый стратегический выбор может требовать нового IT-контура целиком: целевой модели данных, систем поддержки решений, workflow, прав доступа, интеграций, цифровых ритмов управления и инструментов для новых ролей;
- то же справедливо для каждого рычага: он должен описываться не как локальная “доработка”, а как часть нового способа организации работать;
- если КП говорит о новой ставке, но не показывает, какой образ организации эта ставка создаёт, оно недособрано.
- если КП нишевое, эту проверку нужно оставить во внутреннем QA и вынести наружу только те зависимости, которые реально влияют на успех узкого проекта.

### Контекстно-повторяемая стратегия для общего аудита

Триггер полного контура: продуктовый маршрут `Стратегический аудит`, общая диагностика бизнеса, общекорпоративная стратегия или широкое трансформационное КП, где клиенту нужно определить не только проблемы, но и предмет устойчивого роста.

Внутренний маршрут генератора:

```text
диагностика среды BCG / Kearney
-> ядро дифференциации Bain
-> карта усиливающих capabilities и активов
-> причинный контур их мультипликации
-> обязательные принципы и фронтовые действия
-> фильтр смежностей и бюджет сложности
-> экономика решения, мощности и жизненного цикла
-> capability strategy команды
-> операционная модель внедрения
-> замкнутые петли обучения
```

Для общего аудита КП должно показать клиенту шесть смысловых результатов:

1. в каких средах и стратегических режимах живут бизнесы / функции / ставки;
2. за что клиента выбирают и какое ядро дифференциации действительно воспроизводимо;
3. какие capabilities, активы, принципы и фронтовые действия производят результат;
4. какие смежности усиливают ядро, какую сложность добавляют и что следует остановить;
5. выдерживают ли ставки релевантную экономику решения, дефицитную мощность, cost-to-serve и полный жизненный цикл;
6. какая команда, операционная модель и петля обучения нужны для внедрения.

Не выносить на слайды перечень названий BCG / Kearney / Bain, если клиент его не просил. Клиентский перевод: `понять среду -> определить, что делает компанию отличимой -> показать, как это повторяется -> защитить от сложности роста -> собрать команду и систему внедрения`.

Границы:

- цепочка не доказывает, что историческое ядро нужно сохранять; его жизнеспособность проверяется до проектирования мультипликации;
- для узкого аудита CRM, BI, процесса, функции или отдельного исследования применяется только внутренняя проверка границ;
- полный контур нельзя обещать без доступа к стратегии, клиентам, экономике, ролям, процессам и управленческой команде;
- BCG-результаты по обучаемости режимов не использовать как доказательство их экономического превосходства.

Для стратегических, NPD, фабричных и новых бизнес-модельных КП включать `economic_decision_gate`. Не обещать точный эффект без данных. Клиентский перевод должен показывать, что PP проверит: какие будущие потоки меняет ставка; какой редкий ресурс она потребляет; что вытесняет; какую стоимость фиксирует дизайн; какие support / общие сервисы вызывает; кто контролирует результат. Краткосрочную маржу на свободной мощности нельзя выдавать за доказательство долгосрочной цены или scale.

#### Конкретность результатов общекорпоративной стратегии

Основание — прямое решение Ильи 21.10.2026 дополнить результаты стратегического КП и обновить skill с сохранением сильных сторон, цены и этапности. Переносится принцип полноты результата; клиентские имена, суммы, сроки и иллюстративные показатели не становятся общими нормами.

Применять к общекорпоративной стратегии, общему стратегическому аудиту и широкому трансформационному КП в пределах принятого объёма. Для узкого исследования, CRM, IT или отдельной функции не добавлять полный состав стратегии. Это уточнение результатов существующего маршрута, а не отдельный продукт, новая методология или универсальный список отраслевых услуг.

До клиентской выдачи раскрыть четыре результата и решения заказчика:

1. **Цели и измеримые разрывы.** Рабочие цели собственников проверяются по рынку, покупателям, экономике и исполнимости, затем уточняются. Для существенных показателей назвать определение, период, источник текущего значения, целевой ориентир по годам, основание и допущения. Связать разрыв с механизмом результата, инициативой и владельцем. При дефиците данных показать пробел и способ проверки; не обещать точный эффект по каждой функции без оснований. Обзор всех согласованных направлений и углубление критичных различать явно.
2. **Отраслевая конкретика.** Перевести общие слова о продукте, процессах и ограничениях роста в предметные вопросы отрасли: разработка продукта/услуги, качество, обязательные допуски, мощности, снабжение, каналы или иные реально значимые условия. Различать стратегическую оценку, требования к изменению и самостоятельную специальную экспертизу/исполнение. Упоминание темы не включает автоматически лабораторные испытания, регистрацию, инженерный аудит, строительство или другие специальные услуги; уже принятый владельцем объём при этом не сужать.
3. **Портфель бизнеса и способы роста.** Для применимых брендов, продуктов, категорий, сегментов и географий показать роль, приоритет, экономику и потребность в общем ресурсе. Где это реальная развилка, сравнить развитие своими силами, партнёрство и приобретение. Назвать направления, от которых заказчик отказывается или которые откладывает, и основания пересмотра. Не навязывать приобретения каждому клиенту и не выдавать сравнение способов роста за поиск или сопровождение сделки.
4. **Финансирование и управление реализацией.** Связать инициативы с капитальными/текущими затратами, оборотным капиталом, денежными потоками и источниками финансирования по периодам. Раскрыть владельцев целей и инициатив, полномочия утверждения/пересмотра/остановки, конфликты общего ресурса, вехи и критерии готовности, порядок обзоров и действий при рисках. Органы управления, частоту встреч и численные пороги предлагать по задаче; не придумывать их как принятые условия.

Сохранять сильные стороны принятого предложения: самостоятельное исследование гипотез, клиентов и неклиентов, анализ экономики и реальных процессов, полномочий, компетенций и культуры, требования к данным, обоснованные применения ИИ, подготовку команды и предусмотренную помощь. Более подробное оглавление конкурента не является основанием потерять эти направления.

При разборе конкурентного КП сравнивать одинаковые этапы и готовность результата: аналитический этап с аналитическим, отдельно оплачиваемые инструменты/внедрение/сопровождение показывать отдельно. Различать новое содержание, уже покрытый результат и более конкретное описание. Отсутствие темы в полученном фрагменте не доказывает, что конкурент вообще её не предлагает. Иллюстративные цифры и чужие обещания не переносить в факты, цели или гарантии клиента.

Если владелец поручил дополнить КП с сохранением цены и этапности, уточнить результаты внутри согласованных работ; не добавлять оплату, обязательное продолжение, срок или скрытое специальное исполнение. В первом этапе различать исследование, расчёты, стратегические решения и требования; рабочую настройку, обучение и помощь относить к принятому для них этапу. Если сначала запрошен текст в чате, показать дополнения до изменения согласованного исходника и PDF; сам skill можно обновить сразу при прямой команде. Проверки сценариев — в [чеклисте качества](references/quality_checklist.md), раздел «Регрессии конкретности результатов стратегии».

### PSF / professional service firm: maturity-рамка обязательна для КП

Если клиент относится к professional service firm или близкой модели экспертных услуг — консалтинг, юридические услуги, бухгалтерия / аудит, рекрутинг, инжиниринг, агентства, интеграторы, медицинские / иные экспертные сервисы с высокой ролью доверия и senior-capacity — КП должно по умолчанию проверять PSF maturity-рамку.

Внутренний сигнал архетипа:

- выручка создаётся экспертным трудом, доверием и качеством delivery;
- продажи завязаны на основателей / партнёров / сильных экспертов;
- рост упирается в founder-dependency, руководителей практик, загрузку экспертов, качество сервиса, обучение и экономику направлений;
- клиент просит KPI, оргструктуру, продажи, обучение или операционку, но под этим лежит вопрос зрелости professional service firm.

В таких КП слайд / блок про PSF maturity обычно сильнее, чем абстрактный блок “пять направлений проекта”. Рекомендуемая клиентская рамка:

1. **Level 1. Heroic** — результат держится на сильных людях и ручном управлении.
2. **Level 2. Functional** — отдельные функции работают хорошо, но система ещё не сквозная.
3. **Level 3. Service Excellence** — есть повторяемые процессы, роли, стандарты и управленческий ритм.
4. **Level 4. Portfolio Excellence** — фирма управляет портфелем клиентов, услуг, практик, маржи и загрузки.
5. **Level 5. Optimized / Collaborative** — система постоянно улучшается через знания, обучение, технологии, IP и партнёрства.

Для PSF-КП нужно показывать:

- рабочую гипотезу текущего уровня зрелости клиента;
- целевой переход, обычно `Level 2 -> Level 3` или `Level 3 -> Level 4`;
- пять контуров диагностики: leadership / партнёрская система, client relationships, talent, service execution, finance & operations;
- как maturity-переход переводится в 9 рычагов внедрения: стратегия, финансы, клиентские политики, продажи, процессы, оргструктура, HR/компетенции, IT/данные, культура.

Клиентский текст не должен звучать как академическая модель. Формулировать через управленческую пользу:

- “где рост держится на личной включённости основателей”;
- “какие контуры уже можно переводить в регулярное управление”;
- “какие 2–3 разрыва мешают следующему уровню”;
- “какие изменения дадут прирост управляемости за первые 90 дней”.

Для PSF-проектов в 4-ке и 5-ке на старте считать maturity-модель релевантной методологией по умолчанию. Если её не используем, нужно явно объяснить во внутреннем routing, почему запрос оказался нишевым и maturity-рамка не нужна наружу.

### Continuity offer: стратегические КП должны иметь мост к внедрению

Если Paper Planes потенциально может остаться с клиентом после разработки стратегии или трансформационного маршрута, КП должно заранее показывать эту возможность как естественное продолжение, а не как случайную допродажу.

Обязательные элементы:

- где заканчивается fixed-scope проект;
- какие решения могут перейти в сопровождение внедрения;
- какие этапы внедрения, контрольные решения и управленческие ритмы можно сопровождать;
- какую роль Paper Planes может играть после стратегии: методолог, проектный офис, фасилитатор комитетов, контроль качества, трекер эффектов, наставник команды;
- какие форматы коммерческой рамки возможны: отдельный этап внедрения, абонентское сопровождение, management fee, success fee или смешанная модель.

При этом нельзя превращать КП в слишком широкий “мы сделаем всё”. Нужно показать:

- что входит в первый проект;
- что является опциональным этапом 2;
- какие условия должны выполниться, чтобы сопровождение внедрения имело смысл;
- какие рычаги 9-рычажной модели будут раскрыты только после выбора стратегической ставки.

Для нишевых КП continuity offer допустим, но не обязателен в развернутом виде: достаточно коротко показать, что может быть следующим шагом после завершения узкой задачи.

### Project passports: паспорта проектов описывать как launch-kit, а не как бумажный результат

Если КП, приложение к договору или клиентское описание работ содержит `паспорт проекта`, `паспорт инициативы`, `дорожную карту`, `проектную карту`, `план внедрения` или близкий артефакт, генератор обязан проверить, не звучит ли результат как “документ ради документа”.

Базовое правило:

- не начинать описание ключевого артефакта с объёма страниц, если это не требуется юридически;
- сначала описывать управленческую функцию артефакта: что он запускает, кто им пользуется, какие решения фиксирует и как переводит стратегию в действие;
- паспорт проекта по умолчанию трактовать как `launch-kit` / внедренческий fullkit инициативы, а не как текстовый отчёт;
- если объём, формат или PDF всё-таки нужны, указывать их после практической функции артефакта.

Минимальная проверка для каждого такого артефакта:

```yaml
artifact_to_practice_bridge:
  artifact:
  practical_action:
  owner_or_role:
  management_rhythm:
  metric_or_kpi:
  acceptance_criteria:
  team_training:
  implementation_boundary:
```

В клиентском тексте это должно быть переведено простым языком:

- что изменится в работе команды после появления артефакта;
- кто станет владельцем / участником процесса;
- какие роли, посты или зоны ответственности нужно уточнить;
- какие материалы, шаблоны, регламенты, ритмы или инструменты будут переданы в практику;
- как команда будет обучена пользоваться результатом;
- по каким критериям клиент поймёт, что артефакт готов к применению;
- какие KPI, сроки и календарь внедрения можно зафиксировать сейчас, а какие должны уточняться после согласования роли, загрузки и уровня самостоятельности ответственного участника.

Для паспортов проектов допустимая родовая формулировка:

> Паспорт проекта — это управленческий комплект запуска инициативы. Он, как правило, включает, включая, но не ограничиваясь: описание проблемы и основания для запуска; целевое состояние и ожидаемый результат; связь инициативы с рычагами роста и экономикой клиента; состав работ и ключевые решения; этапы, сроки и контрольные точки; проектную команду, роли, зоны ответственности и порядок постановки участников на соответствующие посты / роли, если это требуется; требования к обучению команды и передаче методологии; рабочие материалы и инструменты, которые должны быть внедрены в практику; критерии приёмки, целевые метрики, оценку бюджета, ресурсов и ожидаемого экономического эффекта. Фактические KPI и календарь внедрения могут уточняться после согласования роли, загрузки и уровня самостоятельности ответственного участника / специалиста.

Перед отправкой стратегического КП или приложения генератор должен выполнить короткий cognitive objection scan:

- не может ли клиент услышать “нам продают отчёт / PDF”;
- не выглядит ли результат как shelfware, который команда клиента сама должна оживить;
- ясно ли, кто будет внедрять решения и где заканчивается fixed-scope Paper Planes;
- не создаёт ли формулировка страх преждевременных KPI, сроков или ответственности;
- не спрятан ли внедренческий объём так, что клиент увидит scope creep;
- хватает ли критериев приёмки, чтобы результат выглядел управляемым.

Если риск есть, нужно переписать блок через мост `артефакт → практика → владелец → ритм → метрика → критерий приёмки`, а при необходимости добавить обучение команды и постановку на роли / посты.

## Обязательные требования к результату

### 1. КП должно быть полным

Нельзя генерировать «короткий оффер на 1 экран», если пользователь явно не просил об этом. По умолчанию создаётся полная структура:

- стартовая матрица «что предлагаем сейчас / что ещё умеем рядом по этой отрасли и задаче»;
- контекст задачи клиента;
- формулировка проблемы;
- что именно предлагается;
- состав этапов;
- результаты и артефакты;
- сроки;
- стоимость;
- вовлечение команды клиента;
- следующий шаг;
- приложение/внутренние заметки по необходимости.

### 1.1. В начале КП должна стоять матрица релевантных услуг

Для сложных B2B-КП генератор должен уметь открывать документ короткой матрицей услуг в формате:

- `Вот что предлагаем сейчас` — ядро конкретного оффера под задачу клиента;
- `Вот что ещё умеем` — соседние релевантные услуги, которые логично связаны с запросом клиента по отрасли, функции или следующему этапу.

Цель блока:

- быстро показать ширину мышления и глубину релевантности;
- снизить риск, что клиент воспримет предложение как слишком узкое;
- дать внутреннему чемпиону аргумент, что подрядчик видит не только одну задачу, но и соседний контур изменений.

Правила:

- матрица должна стоять в самом начале КП, сразу после заголовка или сразу после краткого opening-блока;
- блок должен быть коротким и прикладным, не превращаться в каталог всех услуг Paper Planes;
- в матрицу попадают только те услуги, которые реально связаны с задачей клиента по смыслу, отрасли, функции или горизонту развития;
- если релевантных соседних услуг нет, лучше не раздувать блок искусственно.

### 1.2. Стартовая матрица должна проходить проверку как клиентское меню

Перед тем как оставлять стартовую матрицу в КП, генератор проверяет её по логике `sector-service-matrix-builder`.

Минимальный gate:

- `Партнёр` — матрица помогает продать управленческую логику оффера, а не просто демонстрирует широту Paper Planes.
- `Эксперт` — соседние услуги действительно вытекают из запроса, отрасли, функции или следующего этапа проекта.
- `Читатель` — клиент без устного пояснения понимает, что предлагается сейчас, что может понадобиться рядом и зачем это связано.

Anti-AI / de-AI требования:

- не использовать универсальные формулировки, которые можно вставить в любое КП;
- не писать внутренними ярлыками без перевода в клиентскую пользу;
- не перегружать блок англицизмами и методологическими названиями;
- сохранять спокойный консультантский тон и конкретную связь с задачей клиента.

Если матрица не проходит этот gate, её нужно сократить, переписать или убрать, а не оставлять ради “полноты”.

### 2. КП должно проходить MEDDPICC-check контента

Для сложных B2B-офферов генератор обязан проверять не только логику сделки, но и сам текст КП: закрыты ли в нём ключевые элементы MEDDPICC как критерии качества контента.

Проверка должна идти по двум вопросам:

1. Есть ли в тексте ответ на соответствующий критерий?
2. Достаточно ли этот ответ ясен, конкретен и убедителен для сложного B2B-покупателя?

Критерии проверки:

- `M` Metrics — какие бизнес-метрики меняются;
- `E` Economic Buyer — кому и на каком языке продаём решение;
- `D` Decision Criteria — по каким критериям клиент будет выбирать;
- `D` Decision Process — как будет приниматься решение;
- `P` Paper Process — как будет оформляться сделка/договорённость;
- `I` Identify Pain — какая боль признана клиентом;
- `C` Champion — кто внутри клиента может быть носителем проекта;
- `C` Competition — отвечает ли текст на вопрос, почему не другой подрядчик / не in-house / не бездействие.

Если часть элементов неизвестна, генератор обязан создавать отдельный внутренний блок `MEDDPICC QA / что не закрыто`.

Важно:

- `MEDDPICC` по умолчанию не должен вставляться в клиентский текст как “карта сделки”;
- он должен использоваться как внутренний чек качества КП;
- в клиентскую версию попадают только те фрагменты, которые усиливают текст, а не раскрывают внутреннюю sales-логику.

### 2.1. MEDDPICC — это sales-скелет, а не витринный или методологический маршрутизатор

MEDDPICC отвечает на вопрос: `как клиент будет покупать это решение и почему сможет принять решение`. Он не должен один определять содержание КП.

Для выбора содержания генератор обязан использовать второй скрытый каркас:

`бриф клиента → архетип проекта → ПВЦЗ / PCWZ-сходства → BPM / BPV / BPA / SI-пакет → продукты витрины → кейсы-доноры → MEDDPICC-проверка → клиентский маршрут КП`

Правила:

- сначала определить вероятный архетип клиента / проекта;
- затем подобрать типовой методологический пакет для этого архетипа: BPM, BPV, BPA, SI и смежные модели;
- затем проверить, какие проблемы / вызовы / цели / задачи из ПВЦЗ или PCWZ-библиотек похожи на первичный бриф;
- затем выбрать продукты витрины и отраслевую / классовую сборку;
- затем подобрать 1–3 доказательных кейса-донора;
- только после этого писать клиентский маршрут и прогонять MEDDPICC.

Если уверенность в архетипе низкая, генератор не останавливается: он фиксирует 2–3 гипотезы маршрута во внутреннем QA и выбирает рабочую гипотезу для черновика.

Важно:

- коды `BPM`, `BPV`, `BPA`, `SI`, `ПВЦЗ`, `PCWZ`, `MEDDPICC` по умолчанию остаются во внутреннем QA;
- в клиентский текст попадает перевод на язык результата, артефактов, решений и доказательств;
- клиент не должен видеть внутреннюю методологическую “арматуру”, если она не помогает продаже.

### 2.2. КП должно иметь внутренний archetype-to-proposal routing

Перед генерацией сложного КП нужно собрать внутренний routing-блок:

- **Архетип проекта:** основной и альтернативный, с причиной выбора.
- **Витринный маршрут:** какие страницы актуальной продуктовой витрины проверены; основной продукт, соседние продукты, отраслевые сборки, что сознательно не включаем.
- **Методологический пакет:** вероятные BPM / BPV / BPA / SI и какие артефакты они предсказывают.
- **Тип КП:** стратегическое / трансформационное / внедренческое / нишевое. От этого зависит глубина раскрытия 9 рычагов и continuity offer.
- **9 рычагов роста:** для стратегических КП — какие рычаги входят в первый scope, какие остаются условиями внедрения, какие можно предложить во втором этапе; для нишевых КП — какие 1–3 зависимости важно учесть, чтобы узкая задача не была оторвана от контекста.
- **ПВЦЗ / PCWZ reuse:** похожие проблемы, вызовы, цели, задачи и реализованные проекты.
- **Кейсы-доноры.** Какие задачи подтверждает каждый из пяти кейсов слайда опыта и в чём границы переноса?
- **MEDDPICC:** покупательская логика, критерии решения и отстройка.
- **Continuity offer:** как проект может продолжиться во внедрение и какую роль Paper Planes может играть после стратегии.

Этот routing не является клиентским разделом. Он нужен, чтобы КП не собиралось из generic-блоков и не подменяло продуктовую / методологическую логику красивым текстом.

### 3. КП должно опираться на продуктовые карточки

Если в Vault есть карточка продукта, близкая к офферу, генератор должен использовать её как каноническую опору по:

- структуре этапов;
- типовым артефактам;
- логике ценообразования;
- длительности;
- сравнительной отстройке.

Минимум для стратегических офферов:

- `01-стратегический-аудит.md`
- `03-общекорпоративная-стратегия.md`
- `04-4-коммерческая-стратегия.md`

### 3.0. Продуктовая витрина — обязательный живой источник для КП

Перед написанием сложного КП генератор обязан обращаться не только к памяти и старым КП, но и к актуальной продуктовой витрине Paper Planes.

Витрина считается живым источником, потому что в ней могут обновляться:

- названия продуктов и границы scope;
- продуктовые маршруты и соседние услуги;
- типовые этапы, артефакты и результаты;
- связки продуктов с рычагами роста;
- кейсы, контент и доказательная база;
- practice leader / candidate, delivery owner, методическая база, QA-контур и прозрачность delivery-машины для приоритетных маршрутов;
- отраслевые / классовые сборки;
- формулировки клиентской пользы и отстройки.

Минимальный набор источников витрины для проверки:

- `02.4 — Продуктовая витрина/__витрина-обзор.md`;
- `02.4 — Продуктовая витрина/__индекс-продуктов.md`;
- `02.4 — Продуктовая витрина/__витрина.md` или `__витрина-полная-сводка.md`, если нужен широкий обзор;
- релевантные карточки продуктов в `02.4 — Продуктовая витрина/продукты/...`;
- связки `02.4 — Продуктовая витрина/связки/кейсы-к-продуктам.md`, `контент-к-продуктам.md`, `по-рычагу.md`, `по-направлению.md`;
- отраслевые витрины в `04.4 — Витрина продуктов агентства`, если КП относится к конкретной отрасли.

Правила:

- если продуктовая витрина содержит более свежий маршрут, чем старое КП, приоритет у витрины;
- если витрина предлагает соседние продукты, генератор обязан оценить их для стартовой матрицы `что предлагаем сейчас / что можем подключить рядом`;
- если витрина содержит кейсы или контент-доноры, их нужно подтянуть в routing и доказательную базу;
- если КП строится вокруг приоритетного маршрута витрины, генератор обязан проверить practice leader visibility: `practice_leader / candidate`, `delivery_owner`, `proof`, `методическая база`, `QA-контур`, роль младшей команды. Если этих элементов нет, зафиксировать gap во внутреннем QA и не подавать маршрут как полностью зрелую practice-led ставку;
- перед финальным выбором кейсов генератор обязан проверить `Vault/10-отделы/02-продажи-маркетинг/04 — Коммерческие функции/Реестр референсных клиентов.md` и подобрать референсы по архетипу, SI / METH / BPP / BPV / BPA, продуктовой теме и отрасли;
- если в витрине нет подходящего продукта, генератор фиксирует это во внутреннем QA и собирает оффер как кастомную сборку из ближайших продуктов;
- нельзя ограничиваться generic-формулировкой “коммерческая стратегия”, если витрина позволяет собрать более точный маршрут: например, оценка потенциала рынка + NPD-система + операционная модель + сопровождение внедрения.

Первая волна маршрутов, где проверка delivery-моста и practice leader visibility обязательна как целевой ориентир:

- стратегическая сессия;
- коммерческая стратегия;
- операционная модель;
- ОСР / ритм управления;
- IT-readiness / подготовка к внедрению IT;
- AI / low-code;
- управленческий triage / "Ремонтная бригада";
- New Delivery.

Эта первая волна не означает, что остальные продукты нельзя продавать. Она означает, что для этих маршрутов генератор должен особенно явно проверять связку `витрина -> КП -> delivery bridge -> practice visibility -> project intake -> CLOSE / retro -> next route`.

Внутренний блок подготовки должен содержать:

- какие страницы витрины проверены;
- какой основной продукт выбран;
- какие соседние продукты добавлены в матрицу;
- какие продукты сознательно не включены и почему;
- какие кейсы / контент / рычаги из витрины использованы;
- какие референсные клиенты из реестра проверены и какие можно использовать публично / анонимно / только внутренне;
- что из витрины перенесено в Gamma как клиентский текст, а что осталось внутренней методической опорой.

### 3.0.1. След кейсов для коммерческих метрик

При подготовке КП генератор должен оставлять во внутреннем routing-блоке короткую строку `proposal_case_usage`.

Формат:

```text
proposal_case_usage:
  cases_used:
    - кейс / клиент / файл или понятное название
  usage_mode: routing / client_text / appendix / defense / talk-track
  why_relevant: какая задача клиента делает кейс релевантным
```

Это не CRM-поле лида и не ручной `case_id`. Источник правды по “трушности” кейса — факт его использования в КП, защите или разговорной версии. Если КП собирается без кейсов, генератор должен явно написать `cases_used: none` и, если уместно, указать gap: кейсов-доноров нет / не найдено / не подходят.

### 3.0.1A. Референсные клиенты для КП

При подготовке КП генератор должен использовать `Реестр референсных клиентов` как источник разрешённых и пригодных референсов PP.

Алгоритм:

1. определить архетип проекта и вероятные SI / METH / BPP / BPV / BPA;
2. найти клиентов в реестре по совпадению архетипа, SI, продуктовой темы, отрасли или управленческой задачи;
3. проверить `Referenceability status` и ограничение публичности;
4. подставлять в клиентский reference-list только те референсы, которые разрешены публично или анонимно;
5. внутренние reference использовать только во внутреннем routing / talk-track, не раскрывая клиента в Gamma;
6. зафиксировать выбранные референсы в `proposal_case_usage`.

Если подходящих референсов нет, генератор пишет во внутреннем QA: `reference_gap: no confirmed referenceable clients for this archetype / SI / product theme`.

### 3.0.2. Коммерческий trace для будущего проекта

При подготовке КП генератор должен оставлять внутренний trace-блок, чтобы при выигрыше сделки и создании нового проектного чата onboarding-агент мог не спрашивать всё заново, а поднять известные поля из архивированного КП.

Trace-блок является только служебным набором полей. Он не должен попадать в Gamma-пригодные компоненты, клиентский текст, слайды, приложения КП или коммерческую защиту. Он наследуется при архивации КП как вспомогательный слой данных для будущего `Реестра коммерческого происхождения проектов`.

Минимальный формат:

```text
commercial_origin_trace:
  pricing_trace_source: KP_internal_trace
  deal:
  client:
  owner:
  client_relationship_type: new / reengage / new_delivery_renewal / reactivation / expansion
  first_contact_date:
  source:
  source_detail:
  source_type: inbound / content / event / partner / referral / SalesChamp / SalesOffice / paid / reengage / cross-business / direct / unknown
  referral_context:
  partner_id:
  event_id:
  content_asset_id:
  influence_role:
  qualification:
  icp_class:
  icp_fit:
  industry:
  product_showcase:
    used: yes/no/partial
    cards_or_route:
  practice_visibility:
    practice_leader:
    practice_leader_status: confirmed / candidate / gap / not_client_facing_yet / not_applicable
    delivery_owner:
    proof_or_cases:
    methodology_base:
    qa_contour:
    junior_team_role:
    gap:
  proof_pack:
    market_ready_proof_pack_coverage: high / medium / low / unknown
    competitor_copy_risk: high / medium / low / unknown
    route_defensibility: high / medium / low / unknown
  product_or_topic:
  delivery_type: Old Delivery / New Delivery / hybrid / Downsell
  client_language:
    raw:
    tags:
    pp_positioning_language:
    manageability_language_fit: high / medium / low / unknown
    delivery_bridge_present: yes/no/partial
    product_route_suggested:
  client_jtbd:
    raw_reason_to_buy:
    jtbd_tags:
    domain_route_suggested: hours / knowledge / code / capital / downsell / mixed / unknown
    jtbd_route_fit: fit / overserve / underserve / unclear
    route_confidence: high / medium / low / unknown
    overserve_risk: yes/no/unknown
    underserve_risk: yes/no/unknown
  consultation_or_diagnostic:
    happened: yes/no
    date:
    format:
    function: revenue_product / entry_product / channel_event / benefit
  proposal_sent_date:
  first_price:
  final_price:
  forecast_snapshot:
    date:
    amount:
    probability:
    expected_close_date:
  discount_from_first_price:
    percent:
    amount:
    approval_required: yes/no
    approval_reason: >20_percent / scope_risk / payment_terms / none
  price_concessions:
    type:
    units: rub / percent / cash_shift_days / hours_or_slots / qualitative
    value:
    approval_required: yes/no
  new_delivery_access_fee_value_outcome: no / yes / partial / old_delivery_exception
  ai_boundary:
    ai_based_consulting_as_hours: yes/no/unknown
    code_external_or_saas: yes/no/unknown
    code_internal_support: yes/no/unknown
  proposal_case_usage:
  what_influenced_decision:
  signal_review_needed:
  commercial_metric_trace:
    metric_storage_primary:
    metric_storage_secondary:
    p1_metric_fields:
    p4_downstream_fields:
    data_lack_status: sourced / partially_sourced / needs_storage_definition / no_metric_signal
    source_of_truth:
    next_metric_action:
```

Pricing trace является источником правды именно в КП. При создании project onboarding из выигранного КП агент должен наследовать этот trace и спрашивать только недостающие поля. Скидка до 20% от первой цены не является автоматическим правом торговаться: она допустима только при сохранении floor, scope, условий оплаты и delivery capacity. Скидка выше 20%, бесплатный существенный scope, нетиповая рассрочка / постоплата или иной перенос cash-риска требуют партнёрского approval и должны быть отмечены во внутреннем trace.

Условия оплаты фиксируются дословно по четырём полям: `сумма/доля | момент платежа | событие-триггер | документ/критерий приёмки`. Архивные схемы и привычные шаблоны не являются default. Явно заданная пользователем схема имеет приоритет: например, `3,5 млн ₽; 1/3 в начале; 1/3 после аналитического этапа; 1/3 в конце проекта` нельзя нормализовать в 50/50, помесячную оплату или иной архивный паттерн.

Referral — это `source_type`, а не `client_relationship_type`. Если существующий клиент дал рекомендацию внешнему лицу / компании, сделка не становится Reengage; Reengage остаётся только развитием внутри того же клиента.

`practice_leader_status` является внутренним QA-полем. В клиентский текст можно выводить только подтверждённый и безопасный слой: confirmed leader / delivery owner / proof. Статусы `candidate`, `gap`, `not_client_facing_yet` не попадают в Gamma и используются только для внутреннего routing, ИПР, квартального review и оценки зрелости маршрута.

Если часть полей неизвестна на этапе КП, оставлять пусто или `unknown`. При архивации КП trace должен сохраняться рядом с КП или в реестре архивных КП как internal-only metadata. При создании проекта из выигранного КП этот trace является первым источником для `Реестра коммерческого происхождения проектов`.

### 3.1. КП должно опираться на релевантный контент и цитаты

Если в Vault есть контент, заметки, лонгриды, расшифровки, фрагменты интервью, продуктовые карточки, кейсы или цитаты, которые:

- отраслево релевантны;
- продуктово релевантны;
- соответствуют смыслу запроса клиента;

генератор должен уметь подтягивать их в подготовительный слой КП.

Это нужно не для механического цитирования, а для усиления:

- opening-блока;
- формулировки проблемы;
- доказательства экспертизы;
- языка, на котором КП разговаривает с клиентом.

Что именно искать:

- отраслевые формулировки боли;
- удачные определения типа задачи;
- сильные цитаты о рынке, функции, модели роста, канале, производстве, продажах или управлении;
- клиентские формулировки из созвона, которые стоит отразить почти дословно;
- релевантные выводы из кейсов и продуктовых карточек.

Правила использования:

- в клиентский текст попадают только те цитаты и отсылки, которые усиливают доверие и точность;
- длинные цитаты по умолчанию не вставляются;
- если дословная цитата не нужна, лучше брать смысл и переформулировать;
- при наличии сильной клиентской формулировки из созвона её нужно предпочитать абстрактному консультантскому языку;
- если в Vault есть особенно релевантный отраслевой контент, генератор должен отметить его во внутреннем блоке подготовки как источник языка и аргументации.

### 3.2. Для hospitality / leisure / wellness КП есть обязательный пакет референсов

Если КП относится к одной из тем:

- курорт / resort / загородный отель;
- wellness / SPA / банный комплекс;
- leisure-объект;
- hospitality-объект с несколькими центрами выручки;
- loyalty, JTBD, ценовая модель, ancillary revenue в гостеприимстве;

генератор должен в обязательном порядке проверять и использовать следующие источники как пакет доказательств и языка:

- карточка кейса `ЛетоЛето`:
  `Vault/10-отделы/02-продажи-маркетинг/02 — Производство знания-контента/02.1 — Производство контента/Кейсы реализованных проектов/ЛетоЛето/00-Карточка проекта.md`
- карточка кейса `Гринфлоу. Постановка ОМ 2024`:
  `Vault/10-отделы/02-продажи-маркетинг/02 — Производство знания-контента/02.1 — Производство контента/Кейсы реализованных проектов/Гринфлоу. Постановка ОМ 2024/00-Карточка проекта.md`
- опубликованный кейс `LESArt Resort`:
  `https://media.paper-planes.ru/post/kommercheskaya-model-zagorodnogo-otelya`

Как использовать:

- `ЛетоЛето` — когда нужно показать loyalty, JTBD, мультизонную экономику объекта, сценарии потребления и рост через чек / ночи / повтор.
- `Гринфлоу` — когда нужно показать wellness / SPA / банный контур как самостоятельный центр прибыли, а не приложение к проживанию.
- `LESArt Resort` — когда нужно показать коммерческую модель загородного отеля, сегментацию спроса, доходную логику и resort как систему выручки, а не только номерной фонд.

Правило:

- если оффер относится к hospitality, отсутствие проверки этих трёх источников считается неполной подготовкой КП;
- в клиентский текст не нужно механически вставлять все три кейса;
- генератор должен выбрать 1–2 самых релевантных и отдельно отметить во внутреннем QA, почему именно они подходят под задачу клиента.

### 4. КП должно учитывать уже проделанную клиентом работу

Если клиент уже проходил предыдущий цикл диагностики/стратегии/исследований, генератор не должен предлагать повторить весь путь заново. В КП нужно явно отражать:

- что уже сделано;
- что берём в работу как готовое сырьё;
- что ревизуем;
- что точно не дублируем.

### 4.1. Язык КП должен наследовать язык клиента

Если в расшифровке созвона, заявке или заметках клиента уже есть удачные формулы задачи, генератор должен по возможности использовать их как смысловую ось КП и сохранить их во внутреннем `client_language` trace. Это нужно не только для качества текста, но и для P1-метрик: какие языки спроса реально конвертируются в КП, win/loss, Reengage или отказ.

Например:

- переход от одной модели к другой;
- баланс между текущей эффективностью и будущим ростом;
- различение операционных и инвестиционных инициатив;
- опасение получить «ещё один толстый отчёт».

Приоритет:

1. язык клиента и сильные формулы из разговора;
2. отраслевой язык из релевантного контента;
3. стандартный язык продуктовой карточки;
4. только потом — общий консультантский язык.

### 4.2. Генератор не должен скатываться в штамп `модель А / модель Б`, если есть более живая ось перехода

Если задачу клиента можно описать через более предметный и управленчески точный переход, генератор должен предпочесть именно его, а не универсальную конструкцию `модель А / модель Б`.

Примеры более сильных осей:

- не `от модели А к модели Б`, а `от модели, где рост компенсировал сложность, к модели, где прибыльность и рост совместимы`;
- не `от старого к новому`, а `от перегруженного ТЗ к системе стратегических приоритетов`;
- не `от хаоса к системе`, а `от набора направлений к иерархии решений и инвестиционных ставок`.

Правило:

- если формула `модель А / модель Б` не является клиентским языком и не даёт дополнительной точности, её нужно переписать;
- приоритет у формулы, которая:
  - называет предмет перехода;
  - показывает, что именно меняется;
  - помогает внутреннему чемпиону объяснить проект без консультантского перевода.

Anti-pattern:

- использовать `модель А / модель Б` просто потому, что так удобно собирать слайды;
- описывать переход слишком абстрактно, если уже понятно, какая управленческая логика должна измениться.

## Архивные паттерны, которые нужно использовать

По архивным КП, карточкам продуктов и заметкам защиты КП генератору полезно автоматически подмешивать следующие структурные решения, если они уместны для типа сделки.

### 1. Двухэтапная логика

Частый паттерн в удачных КП:

- этап 1 — диагностика / ревизия / проектирование;
- этап 2 — внедрение / сопровождение / углубление;
- между этапами допустима пауза по инициативе клиента.

Если клиент ещё не готов купить полный большой проект, генератор должен предлагать рамку:

- «сначала быстрый и прикладной этап с конкретным выходом»;
- «затем опциональный второй этап».

### 2. Блок артефактов

Архив показывает, что сильное КП почти всегда явно перечисляет, что именно клиент получит:

- отчёт;
- паспорта проектов;
- дорожную карту;
- финансовую модель / таблицу эффектов;
- регламенты / шаблоны / обучающие материалы;
- логику перехода к внедрению.

### 3. Блок вовлечения клиента

Удачные КП заранее снижают тревогу клиента, показывая:

- кто нужен со стороны клиента;
- сколько времени потребуется;
- кто будет куратором;
- какие данные и доступы нужны.

### 4. Блок альтернатив и отстройки

Если это крупный B2B-оффер, полезно сравнить предложение с типовыми альтернативами:

- нанять человека внутрь;
- делать своими силами;
- обратиться к большой консалтинговой фирме;
- ничего не делать.

Формат: проблема альтернативы -> наш ответ.

### 5. Блок коммерческих условий

Варианты из архива для рассмотрения только по разрешению Ильи; наличие паттерна не разрешает подставить его в условия нового КП:

- фиксированная цена или диапазон;
- оплата `50/50` или `33/17/50`;
- поэтапная разбивка;
- рамочный договор на длинный горизонт;
- опциональный management fee / success fee для сопровождения.

### 6. Блок доверия и гарантии

Если оффер подразумевает длинную и дорогую работу, генератор может подставлять блок:

- как устроена ответственность команды;
- что считается результатом;
- в каких случаях возможна остановка после первой фазы;
- что передаётся клиенту при остановке.

### 7. Блок «что получает команда клиента кроме документов»

В карточке `Стратегический аудит` это сильный элемент. Иногда клиент покупает не только анализ, но и рост управленческой зрелости команды. Генератор должен уметь добавлять блок:

- чему научится команда клиента;
- что останется у неё как управленческий навык.

### 8. Блок защиты от «толстого отчёта без внедрения»

Повторяющийся мотив из архивов и созвонов:

- клиент боится получить длинный отчёт;
- нужно показать, что выходом являются решения, паспорта проектов и дорожная карта.

Для этого в КП нужно явно писать:

- чем наш результат отличается от «аналитики ради аналитики»;
- как решение перейдёт в исполнение.

### 9. Блок управленческих решений на выходе

Сильное КП должно не только описывать работы, но и называть, какие именно решения сможет принять клиент после проекта.

Минимальный вопрос для генератора:

- `какие 3–7 решений получит экономический покупатель на выходе проекта?`

Типовые форматы решений:

- куда инвестировать, а куда нет;
- какие направления считать приоритетными;
- что менять в оргструктуре и процессах;
- какие инициативы запускать в первой очереди;
- какие метрики и KPI станут основой управления;
- какие части уже сделанного материала использовать, а какие не тянуть дальше.

Если в тексте много слов про архитектуру, контуры и логику, но не названы управленческие решения, КП считается недособранным.

## Обязательный QA-блок после генерации

После сборки черновика генератор должен уметь выдавать внутренний review-блок:

### `MEDDPICC QA`

- `M`: какие метрики в тексте уже есть, каких не хватает;
- `E`: насколько текст написан на языке экономического покупателя;
- `D criteria`: понятны ли критерии выбора;
- `D process`: понятен ли следующий шаг;
- `P`: достаточно ли ясно описаны этапы, договорная рамка, оплаты, артефакты;
- `I`: достаточно ли остро сформулирована боль;
- `C champion`: помогает ли текст внутреннему чемпиону продать проект внутри компании;
- `C competition`: сняты ли альтернативы и возражения.

### `Archetype-to-proposal routing`

- какой архетип проекта выбран и почему;
- какие альтернативные архетипы возможны;
- какой тип КП выбран: стратегическое / трансформационное / внедренческое / нишевое;
- какие страницы продуктовой витрины проверены;
- какие продукты витрины активируются как основной и соседние;
- есть ли по выбранному маршруту прозрачность practice-led delivery: practice leader / candidate, delivery owner, proof, методическая база, QA-контур, роль младшей команды; если нет, какой gap зафиксирован;
- какие связки витрины по кейсам, контенту, рычагам и направлению использованы;
- не устарел ли маршрут по сравнению с актуальной витриной;
- какие BPM / BPV / BPA / SI вероятны для проекта;
- для стратегического КП: какие из 9 рычагов роста затрагиваются в первом scope;
- для нишевого КП: какие 1–3 зависимости от соседних рычагов нужно учесть, не разворачивая всю модель наружу;
- какие рычаги становятся условиями внедрения или вторым этапом, если это уместно типу КП;
- какие ПВЦЗ / PCWZ-сходства найдены по первичному брифу;
- какие реализованные проекты похожи и могут быть доказательными донорами;
- какое positioning-message routing выбрано: главная ось, поддерживающие сообщения, доказательства, конкурентный контраст и сообщения, которые не надо использовать;
- какой `client_jtbd` выбран, не подменяет ли КП работу клиента продуктом PP, и не требуется ли маршрут в "Знания", "Код", Downsell или смешанный путь;
- есть ли `JTBD -> route fit`, нет ли overserve / underserve риска и куда этот сигнал должен уйти в P1 / NPD / контент;
- собран ли рыночный proof-pack маршрута первой волны: проблема клиента, JTBD, маршрут PP, proof, delivery bridge, practice leader / confirmed-команда, pricing logic и следующий шаг;
- прошёл ли маршрут конкурентный тест: что конкурент может скопировать за неделю с сайта, а что защищено фактурой, людьми, кейсами, МПП, delivery-мостом и повторяемостью;
- какие методологические элементы нельзя показывать клиенту кодами, а нужно перевести в язык результата.

### `9 рычагов / implementation QA`

- выбран ли правильный режим: полная 9-рычажная карта или лёгкая проверка границ для нишевого КП;
- не пытается ли КП чинить нижние рычаги без решений наверху;
- есть ли связь стратегии с финансами и клиентскими политиками;
- описан ли новый образ организации, который порождает выбранная стратегическая ставка;
- понятно ли, как этот образ организации меняет продажи, процессы, оргструктуру, HR/компетенции, IT/данные и культуру;
- не сведены ли IT/данные к узкому дашборду или аналитике вместо целевого IT-контура новой операционной модели;
- для каждого релевантного рычага названы ли артефакты и ритмы;
- есть ли мост от проектирования к сопровождению внедрения;
- не выглядит ли этап внедрения как навязанная допродажа вместо естественного продолжения решений.

### `Контекстно-повторяемая стратегия / QA общего аудита`

- определён ли стратегический режим на уровне бизнесов / функций / ставок, а не одной наклейкой на всю компанию;
- подтверждено ли ядро дифференциации клиентской ценностью, труднокопируемостью, воспроизводимостью и организационным носителем;
- показан ли причинный механизм, связывающий capabilities / активы с результатом;
- переведены ли обязательные принципы во фронтовые действия, роли и права решения;
- есть ли фильтр смежностей и видимая цена добавляемой сложности;
- разводит ли capability strategy обучение, отбор, размещение, ротацию и внешний найм;
- содержит ли операционная модель владельцев, метрики, ритмы review и право остановить / пересобрать ставку;
- не вынесены ли внутренние названия методологий наружу без клиентской пользы;
- не раздувает ли этот gate нишевое КП за пределы реального scope.

### `Preemptive Q&A QA`

После черновика КП нужно отдельно проверить, не оставляет ли текст вопросы, которые клиент с высокой вероятностью задаст на защите.

Минимальные проверки:

- понятно ли, что входит в проект и что сознательно не входит;
- названы ли дополнительные услуги / опции, если клиенту может понадобиться смежный контур;
- объяснено ли, кто владеет результатами исследования и можно ли использовать их для подрядчиков;
- описана ли модель работы с внешними подрядчиками, если у клиента уже есть / будут бренд-, дизайн-, performance-, IT-, архитектурные или операционные подрядчики;
- ясно ли, берёт ли PP на себя брендинг, naming, visual identity, рекламу, подрядчиков или только смысловую / исследовательскую / координационную часть;
- понятна ли логика цены: fixed product fee или часы, есть ли скрытые платежи, как оформляются дополнительные работы;
- указаны ли командировки, состав выездной команды и включены ли расходы;
- указаны ли договорные нюансы, если они вероятны: НДС / УСН, порядок оплаты, принятие результата;
- ясно ли, как клиентская команда будет обучена пользоваться результатом;
- для multi-zone / hospitality / leisure / девелоперских КП: объяснена ли продуктовая система, волновой запуск, F&B / рестораны, учётные системы, пакетные продукты и матмодель;
- сформулирован ли следующий шаг после решения клиента.

Если ответ на релевантный пункт отрицательный, нужно добавить слайд `Что входит / что не входит`, `Как работаем с подрядчиками`, `Команда и формат`, `Коммерческие условия`, `Передача результата команде` или `Дополнительные опции`.

### `Adjacent Opportunity QA`

- является ли клиент публичной / типовой / стратегически важной компанией;
- относится ли клиент к приоритетной отрасли PP;
- не слишком ли узкий основной запрос по сравнению с вероятной проблематикой клиента;
- есть ли основания для слайда `Что ещё из нашего опыта может быть актуально для вас`;
- достаточно ли внутренних источников, или нужен prompt внешнему исследователю;
- какие 3-4 возможности можно показать безопасно;
- какие пункты требуют source-check или reviewer;
- не расширяет ли слайд основной scope, цену или сроки без отдельного решения;
- нужен ли итеративный Gamma prompt для добавления этого слайда.

### `BPV-03.7 / MPP Downstream QA`

- остаются ли после КП возражения, роли или next actions, которые требуют отдельного sales-support материала;
- нужен ли one-pager, FAQ, case block, TCO, objection map, sales-room asset или manager-facing support pack;
- нужно ли маршрутизировать задачу в `bpv-03-7-mpp-sales-support`;
- не перепутаны ли `BPV-03.7 Материалы поддержки продаж` и смежный `BPV-04.4 Подготовка КП и ТКП`;
- если источник — защита / презентация, указаны ли deck/version, approval decision, approved slide IDs и обратная BPV-ссылка;
- если downstream не нужен, зафиксирована ли причина `no_op`.

### `Комментарии к улучшению`

- что усилить до отправки клиенту;
- что убрать как слишком внутреннее;
- что уточнить у клиента;
- что перенести в приложение / расширенную версию / Gamma-слой.

### `Gamma-readiness QA`

- можно ли вставить текст в Gamma без дополнительной смысловой сборки;
- есть ли у каждого слайда одно основное сообщение;
- не смешаны ли на одном слайде несколько управленческих решений;
- переведены ли внутренние BPM / BPV / BPA / SI / SIEF / ПВЦЗ / PCWZ в клиентский язык;
- хватает ли доказательных кейсов и референсов;
- есть ли логика перехода от боли к маршруту, от маршрута к работам, от работ к решениям и стоимости;
- не торчит ли наружу MEDDPICC или внутренняя методологическая арматура.

### `Gamma export QA / source-to-deck reconciliation`

Проверено живым запуском 05.10.2026: при `cardSplit=inputTextBreaks` (карточки по разделителям исходного текста) Gamma игнорирует `numCards` (желаемое число карточек). Число карточек нужно задавать разделителями `---` в production source и проверять после генерации. При `textMode=preserve` (сохранение исходного текста) Gamma игнорирует `textOptions.tone` и `textOptions.audience` (тон и аудитория): клиентский язык и редакторский проход должны быть завершены в исходнике до вызова. Эти параметры не являются доказательством сохранения числа карточек или редакторского качества. Для нового КП с фиксированными условиями использовать сохранение текста и отдельно сверять суммы, основания платежей, сроки и продолжение работы с результатом генерации.

Предварительный фрагмент `generationDetails.content` в ответе о завершении может содержать только первую карточку; по нему нельзя судить о полноте презентации. Для содержательной проверки нужно прочитать созданную Gamma целиком. Режим `textMode=preserve` также может добавлять подписи разделов и короткие пояснения к визуальным блокам: считать его сохранением содержательной основы, а не гарантией посимвольного совпадения. Эти добавления отдельно сверять и отражать в дельте генерации.

После генерации Gamma-презентации нельзя считать deck готовым только по факту `completed` / наличия URL. Перед внешней отправкой или утверждением агент обязан прочитать экспорт / PDF / PPTX результата и сопоставить его с production source или промптом. Если Илья прислал отредактированный deck / PDF после ручных правок, этот артефакт является целевым состоянием `как должно быть`; различия с исходным промптом нельзя автоматически считать ошибками генерации.

Минимальная сверка:

- фактическое число карточек совпадает с заказанным или есть объяснённое объединение ролей; если Илья вручную удалил / объединил карточку, считать это accepted target, а не loss; если без человеческой правки исчезли обязательные коммерческие условия, risk-removal или route recommendation, deck неполон;
- все owner-fixed terms сохранены дословно: `New Delivery`, название этапа, цена, срок, success fee, payment terms, имена клиента / ролей / продукта; Gamma-смягчения вроде `поддержка внедрения` не заменяют `New Delivery`, если владелец зафиксировал именно этот класс delivery;
- commercial terms не нормализованы шаблоном и не переформулированы так, что меняют обязательство: сумма, диапазон, срок, единица оплаты, success-fee trigger и decision gate должны пережить генерацию;
- Gamma не добавила неподтверждённые claims, лишние frameworks, дополнительные метрики, generic ABM / nurturing / ROI-обещания или публичные reference claims без source class;
- слайды с доказательным опытом не раскрывают клиентов / логотипы / sensitive детали шире, чем разрешено claim gate;
- визуальный стиль, иллюстрации и подписи не превращают черновой internal routing в клиентское обещание и не создают ложную точность;
- финальный deck содержит явный статус `draft / requires QA`, если human QA ещё не пройден.

Если экспорт отличается от production source, финальный ответ должен содержать `generation_delta`: `потеряно / искажено / добавлено / требует ручной правки`. Если сравнение идёт после ручных правок Ильи, отдельно разделять `user_accepted_delta` и `generation_error`: пользовательские удаления, сжатия, переименования и перестановки не являются ошибками, пока они не ломают commercial terms, claim gate или явное owner-fixed решение. Не писать пользователю просто `готово`, если deck требует правок перед отправкой клиенту.

### `Ось оффера`

- какая формула перехода лежит в центре КП;
- является ли она живой и предметной, а не консультантским штампом;
- можно ли заменить `модель А / модель Б` на более точную формулу задачи клиента;
- сможет ли внутренний чемпион пересказать эту ось без дополнительного перевода.

### `Решения на выходе`

- названы ли конкретные управленческие решения, которые получит клиент;
- понятно ли, какие из них относятся к стратегии, какие к экономике, какие к реализации;
- не подменены ли решения абстрактными словами вроде `архитектура`, `контур`, `система` без расшифровки.

## Уроки Gartenn для стратегических КП

Эти правила появились после сборки КП для marketplace/e-com клиента Gartenn и применяются как общая логика стратегических КП, а не как частный шаблон для одной отрасли.

### 1. Стратегическое КП продаёт управленческую способность принять ставку

Для стратегического КП нельзя продавать только исследование, аналитику, рынок, SKU, канал или финмодель.

Сильная формула:

`исследование / диагностика / модель → управленческая ставка → организационные последствия → первые решения к внедрению`

Клиент должен видеть, какие решения он сможет принять:

- куда вкладывать капитал;
- какие направления развивать;
- какие направления закрывать или ограничивать;
- какие каналы считать приоритетными;
- какие функции и ритмы понадобятся для выбранной ставки;
- какие первые решения можно переводить во внедрение.

### 2. Уже проделанную работу клиента нужно уважать

Если клиент уже провёл диагностику, стратегическую сессию, пересборку матрицы, антикризисные действия или аналитический разбор, КП не должно предлагать пройти тот же путь заново.

Правильная формула:

- `что уже сделано клиентом`;
- `что берём как готовое сырьё`;
- `что ревизуем`;
- `что не повторяем`;
- `какой следующий уровень решения собираем`.

Это особенно важно для собственников и сильных команд: они покупают не “сделайте вместо нас очевидный анализ”, а способность поднять уже сделанную работу до более сильного решения.

### 3. 9 рычагов в стратегическом КП — это не чеклист слайдов

9 рычагов используются не для того, чтобы механически вставить таблицу из девяти строк.

Их роль — показать, какой новый образ организации порождает выбранная стратегическая ставка:

- как компания зарабатывает;
- кому обещает ценность;
- как принимает решения;
- какие функции становятся ключевыми;
- какие процессы, роли, компетенции, IT/data-контур, ритмы и культура нужны для исполнения.

Если стратегическое КП говорит о ставке, но не показывает организационные последствия, оно недособрано.

### 4. Continuity offer должен звучать как естественный мост

В стратегическом КП важно показывать, что Paper Planes может остаться после проекта и сопровождать первые циклы внедрения.

Но это не должно звучать как навязанная допродажа.

Правильная формула:

- fixed-scope проект заканчивается решениями, моделями, дорожной картой и артефактами;
- часть решений может перейти в сопровождение;
- сопровождение может включать комитеты, gate-решения, план-факт, этапы внедрения, настройку ритмов, контроль качества, методологическую поддержку;
- коммерческая рамка сопровождения обсуждается после выбора ставки.

### 5. Фиксированный стратегический аудит можно кастомизировать

Продукт `Стратегический аудит` из витрины может быть базой для КП на 1,5 млн ₽, но его не нужно всегда продавать как универсальный аудит всех зон одинаковой глубины.

**Самостоятельный аналитический этап — уточнение 13.10.2026.** Если Илья прямо разрешает начать с аналитики или заказать её отдельно, сохранить такую возможность как самостоятельный законченный объём. Показать её на титуле и в коммерческих условиях: предмет анализа, конкретные результаты, срок, цена и отдельное решение о продолжении. В составе работ и календаре провести ту же границу. Не сводить указание к общей оговорке «можно по частям» и не требовать заказа всей программы для начала аналитики.

Результат аналитики — основания для решений, расчёты, сценарии, требования и план дальнейших работ в прямо согласованном составе. Настройка инструмента, внедрение, обучение и эксплуатация относятся к аналитике только при явно включённом объёме; аналитический результат не выдавать за уже работающее внедрение. Самостоятельный аналитический этап не является платным пилотом. Без прямого решения владельца этот вариант не добавляется автоматически и не подменяет выбранную полную программу.

**Комплект результатов оплачиваемой аналитики — 14.10.2026.** Для отдельно оплачиваемого этапа недостаточно назвать методы или общий «аналитический отчёт». Показать, что заказчик получит к концу этапа: результат и формат передачи, конкретный состав, необходимые данные и допустимые выводы, пользователь и решение/действие, критерий приёмки. Связать результаты с вопросами выбора клиента и с предметом следующей части программы. Расчётную модель отличать от рекомендации, требования — от настроенного решения, гипотезу канала — от доказанной эффективности. При нехватке данных показать промежуточный результат, допущения и адресованные запросы, не подставлять нули и не обещать установленный эффект. Внедрение, запуск кампаний и проведённое обучение относить только к явно включённым работам. После детализации синхронизировать результаты со стоимостью, календарём, планом продолжения и реестром утверждений.

**Комплект результатов отдельно оплачиваемого внедрения — 14.10.2026.** Если после аналитики предлагается внедрение с собственной ценой, раскрывать его столь же предметно: действия исполнителя, конкретный настроенный результат, пользователь и рабочая операция, участие и ресурс заказчика, зависимость от аналитического решения, критерий приёмки и передача ответственности. Для каждого существенного направления показать последовательность «проектирование и настройка; применение в реальном рабочем цикле; проверка и корректировка; самостоятельная практика и передача». Одного плана, перечня документов или общей фразы «сопровождение внедрения» недостаточно. Разделять подготовленный материал, настроенный инструмент, факт использования, подтверждённый навык и коммерческий эффект; последнее не обещать без оснований. Роли, число циклов, объём настройки, пороги качества и ресурс не придумывать: зафиксировать предмет согласования, сохранив включённые направления. Прямо разделять работы исполнителя и операционное исполнение заказчика, включённую настройку и отдельный бюджет разработки, интеграций, размещений и эксплуатации. Если владелец прямо задал цену продолжения, показать её рядом с ценами аналитики и полной программы; не распределять её автоматически между выборочными частями. Возможность заказа частями должна сохранять законченный результат каждой выбранной части и отдельное согласование состава, зависимостей, ресурса, стоимости и приёмки. Правку провести через исходник, словарь, реестр утверждений, состав, календарь, условия и финальный PDF. Регрессии: оплачиваемое внедрение не превращено в выдачу рекомендаций; аналитика не выдана за настройку; вклад заказчика не скрыт; цена полной программы не превышена двойным начислением аналитики; цены отдельных направлений не придуманы.

Раздельно подписать цену полной программы и цену аналитического этапа. Не выводить автоматически цену продолжения, зачёт, доплату, скидку или общий итог из двух сумм: эти условия требуют прямого решения. Если связь не задана, после аналитики отдельно согласуются состав, цена и сроки продолжения. Клиентские суммы не становятся универсальной ценовой нормой.

**Подтверждённая связь цен — 14.10.2026.** Если владелец прямо установил, что стоимость аналитического этапа входит в общую стоимость программы, на титуле и в условиях писать «в том числе» / «включая» рядом с суммами. Показать, что при продолжении полной программы оплата аналитики учитывается внутри общей суммы; не представлять её дополнительным платежом сверх общей цены и не начислять повторно. Согласовать эту связь с составом работ и календарём через MD, словарь и реестр утверждений, затем проверить PDF. Возможность заказать только аналитику сохраняется. Без такого решения зачёт или включение не предполагаются; включённая составляющая не доказывает цену каждой последующей части или конкретный график платежей.

Проверка перед выпуском: титул, состав работ, результаты, календарь и условия показывают один и тот же аналитический объём; последующая реализация не включена скрыто; принятую цену и срок сохраняют MD, реестр утверждений и PDF. Регрессии: явное «начать с аналитики» не теряется при рендере; отсутствие такого решения не превращает комплексное внедрение в аналитический вход; две цены без правила зачёта не порождают арифметику остатка.

Для клиента с ясным контуром запроса можно собирать кастомную конфигурацию:

- сохранить цену и рамку продукта;
- сместить фокус на ключевую стратегическую развилку клиента;
- показать, какие рычаги изучаются глубже, а какие проверяются как условия внедрения;
- не терять мост к дорожной карте и сопровождению.

Для общего стратегического аудита кастомизация не должна удалять сквозную логику `среда -> дифференциация -> механизм повторения -> сложность -> capabilities команды -> операционная модель -> обучение`. Допустимо менять глубину блоков, но клиент должен видеть, что аудит ищет не максимальное число проблем, а жизнеспособное ядро роста, условия его воспроизводства и ограничения масштабирования.

### 6. После отправки стратегического КП полезна короткая версия для разговора

Если КП отправлено, следующий полезный артефакт — краткая разговорная версия:

- что именно входит;
- что не входит;
- почему такой срок;
- почему такая цена;
- что клиент получает на промежуточных точках;
- что будет готово к финальной защите;
- какие решения могут перейти в сопровождение.

## Уроки Иван / Агрегатор врачей для КП по стратегическим сессиям

Эти правила появились после КП для медицинской группы с телемедицинским B2B2C-сервисом, распределённой врачебной сетью, 4 очными клиниками и собственным IT / MIS-контуром.

### 1. Цены сессионных продуктов нужно сверять с витриной до Gamma-текста

Для стратегических сессий нельзя ставить цену по аналогии с более широким стратегическим аудитом или внедренческим проектом.

Актуальная рамка для такого КП:

- однодневная стратегическая сессия — 500 000 ₽;
- двухдневная стратегическая сессия — 900 000 ₽.

Если предложение шире сессии, например включает аудит, диагностику, сопровождение или внедрение, это нужно явно отделять от цены сессии как отдельный этап или опцию.

### 2. Годовую сессию нельзя подменять 90-дневным внедренческим портфелем

Если клиент покупает годовую стратегическую сессию, главный результат — годовой вектор и годовая карта решений.

90 дней допустимы только как:

- первый цикл запуска после сессии;
- возможный следующий этап сопровождения;
- способ приземлить первые инициативы.

Но в клиентском КП 90-дневный цикл не должен выглядеть как основной горизонт продукта, если продаётся именно годовая стратегия.

### 3. В сложной медицинской группе нужно покрывать все клиентские и управленческие контуры

Если у клиента есть телемедицина, B2B2C, страховые партнёры, врачи, очные клиники, пациенты, IT-команда и операционное управление, КП не должно сужаться до основателей и IT.

Клиентский текст должен явно показывать:

- кого компания считает клиентом и партнёром;
- как устроена врачебная сеть;
- какую роль играют очные клиники;
- какие решения нужны по IT / MIS;
- как это влияет на команду, маркетинг, HR, операционную модель и управленческий ритм.

### 4. IT / MIS — следствие бизнес-модели, а не стартовая точка

Если у клиента звучит запрос про MIS, платформу, расписание, интеграции или данные, КП должно поставить IT в правильное место:

`стратегический выбор -> целевая бизнес-модель -> операционная модель -> требования к IT / MIS`

Нельзя писать так, будто IT-система сама решит стратегический расфокус. Сначала нужно определить, какую организацию, какие роли, какие клиентские маршруты и какие управленческие решения должна обслуживать система.

### 5. Сильная упаковка сессии — настройка стратегического контура

Для founder-led компаний, где стратегия живёт у основателей и плохо переведена в команду, хороший клиентский язык:

`не просто стратегическая сессия, а настройка стратегического контура`

Это означает:

- извлечь неявную стратегию основателей;
- перевести её в язык управленческой команды;
- собрать годовой вектор;
- показать организационные и IT-последствия;
- зафиксировать решения, инициативы, владельцев и ритм.

## Защита КП после отправки

Если пользователь сообщает, что КП отправлено клиенту, это не считается концом коммерческого workflow.

Следующий обязательный шаг — подготовить защиту КП:

1. уточнить у пользователя, когда стоит дата / время защиты или следующего обсуждения КП;
2. уточнить, кого нужно позвать со стороны Paper Planes и клиента;
3. если участники уже известны из intake, КП-слота или предыдущего события, использовать их как предложенный состав и спросить только недостающее;
4. создать или обновить календарное событие защиты КП;
5. в описание события положить не пустую повестку, а значимую фактуру: кто клиент, что запросил, какая боль, какая логика КП, какие коммерческие условия, что входит / не входит, какие риски и что нужно защитить;
6. включить ссылку на архив КП, Notion-встречу, финальный файл или другой рабочий источник, если они есть.

Если в календаре уже стоит сырой или пустой слот защиты КП, перед созданием нового события нужно проверить его детали. Если слот не содержит фактуры и выглядит как черновой, его можно заменить корректным событием на тот же слот, сохранив важных участников.

Минимальные поля события защиты КП:

- название: `<клиент>: защита КП / тема`;
- дата, время, timezone;
- участники;
- Google Meet или другой канал встречи;
- цель встречи;
- контекст клиента;
- суть отправленного КП;
- коммерческие условия;
- спорные места и риски защиты;
- следующий шаг при согласии клиента.

## Нишевые AI / ERP КП: комплексное внедрение в согласованном объёме

Прежняя пилотная рамка Trade-Comfort заменена прямым решением Ильи от 07.10.2026. Сохранять предметность прикладного проекта, проверяемость расчётов, безопасность и требования к данным; предлагать сразу комплексное внедрение.

### 1. Предмет и результат проекта

Уточнить задачу, процесс, пользователей, источники данных и полный результат внедрения. Узкий предмет не означает пробную поставку: согласованный процесс получает законченное решение, проверку и передачу команде. Не включать соседние функции только из-за тематической близости.

### 2. Проверки внутри внедрения

Раздельно описать методику, прототипирование при необходимости, проверку на истории, рабочую интеграцию, проверку результата и передачу команде. Указать, какие данные, процессы, интеграции, обучение и поддержка входят в проект, кто отвечает за результат и как его принимают. Промышленная интеграция не считается выполненной по наличию тестовой модели или интерфейса.

### 3. Коммерческая рамка полного проекта

Стоимость и календарь относятся ко всему согласованному внедрению. Состав этапов выводить из объёма, зависимостей, ресурса и критериев приёмки. Смежные услуги могут быть отдельным выбором клиента, но обязательные работы для согласованного результата нельзя выносить в будущую опцию. Бюджетная чувствительность не является основанием автоматически предлагать пилот.

### 4. Опция расширения должна быть вынесена после основных коммерческих условий

Если есть дополнительный аудит процессов или соседний модуль, его лучше ставить после блока стоимости базового проекта, максимум на 1-2 слайда.

Структура опции:

- **зачем нужно:** не запускать AI хаотично, а выбрать процессы с реальным эффектом;
- **что войдет:** карта процессов, зрелость, данные, владельцы, классы решений, приоритизация;
- **что будет итогом:** дорожная карта AI-зации / автоматизации и shortlist инициатив;
- **как совмещается с основным проектом:** после основного проекта или частично параллельно, если зависимости и ресурсы это допускают.

Важно: опция не должна выглядеть как скрытое удорожание базового проекта. Она должна читаться как отдельный управленческий выбор.

### 5. Параллелизация опции — отдельный продающий аргумент

Если клиент выбирает полный пакет, часть работ по опции можно запустить параллельно основному проекту.

Правильная логика:

- пока команда готовит данные, методику и внедряет основное решение;
- параллельно можно провести экспресс-оценку смежных процессов;
- к завершению комплексного проекта клиент получает согласованное решение; смежные инициативы описываются отдельно при включении этой работы.

Это особенно полезно, если у клиента уже на созвоне всплыли дополнительные зоны автоматизации: запасы, производство, закупки, логистика, первичка, договоры, налоговые потоки, регулярные процессы продаж.

### 6. Для старого клиента КП должно звучать как продолжение отношений

Если клиент уже работал с Paper Planes, КП не должно звучать как универсальная презентация агентства.

Нужно показать:

- что мы помним контекст клиента;
- не предлагаем заново широкую диагностику без необходимости;
- берём текущую систему и данные как сырьё;
- предлагаем следующий прикладной шаг;
- оставляем возможность сопровождения внедрения после проверки гипотезы.

### 7. Если клиент просит "как это будет выглядеть", нужен один проверенный интерактивный артефакт

После нишевого AI / ERP КП клиент может попросить не еще один текст, а наглядно показать:

- как может выглядеть будущий рабочий контур;
- как выглядит пример ТЗ;
- как проверяется модель на истории;
- как решение будет связано с ERP, данными, ролями и регулярным управлением;
- какие части запроса входят в согласованный проект и какие явно исключены.

В этом случае правильный формат — один клиентский файл, в котором можно "потыкаться", а не только набор PNG-скриншотов.

Минимальный состав такого артефакта:

- главный рабочий экран будущей системы на фейковых данных;
- экран проверки на истории / backtest;
- экран архитектуры данных и интеграционного контура;
- экран покрытия запроса из созвона;
- последовательность комплексного внедрения;
- экран "как может выглядеть ТЗ".

Важно:

- явно маркировать данные как фейковые / демо;
- показывать интерфейс как демонстрационный до фактического внедрения; согласованный объём проверять отдельно;
- отделять демонстрацию и промежуточные проверки от фактического внедрения и приёмки;
- показывать локальность / безопасность / ERP-master-system, если это было важно на созвоне;
- не подменять клиентский запрос красивым UI: экран должен отражать реальные решения, роли, данные и ограничения проекта.

QA такого артефакта обязателен:

- файл должен открываться у клиента как один самостоятельный артефакт;
- вкладки / переходы должны быть проверены именно в режиме отправки клиенту: `file://`, ссылка, HTML, PDF или другой выбранный формат;
- если используется локальный HTML, не полагаться на query-параметры и `history.replaceState` как единственный механизм навигации: в некоторых браузерных режимах `file://` это ломается;
- для простого HTML предпочтительны `#hash`-переходы и прямое переключение внутри страницы;
- нельзя считать артефакт готовым, пока не проверен реальный клик по нескольким вкладкам / экранам.

## Архивация после отправки

Если КП отправлено клиенту и пользователь дал команду на архивацию, операция считается завершённой только при наличии полного комплекта:

1. финальный файл или рабочая ссылка на него;
2. архивная карточка с краткой смысловой сводкой;
3. запись в реестре архивных КП со ссылкой на карточку.

Если отсутствует хотя бы один элемент, архивация считается незавершённой.

Генератор и связанный workflow не должны считать кейс “сохранённым”, если в архив попал только PDF или только строка в реестре.

## Формат вывода по умолчанию

Рекомендуемый путь для черновика:

`Vault/10-отделы/02-продажи-маркетинг/04 — Коммерческие функции/04.3 — Составление КП/03 — Черновики/<YYYY-MM-DD>-КП-<клиент>.md`

Альтернативный legacy-путь:

`Vault/60-отчёты/КП/<ДД-ММ-ГГГГ>-<клиент>.md`

## Что генератор должен спросить или вывести сам

Если данных хватает, генератор не задаёт лишних вопросов, а сам пытается собрать:

- кто клиент и в чём его задача;
- какой продукт PP ближе всего;
- какие соседние услуги уместно показать в стартовой матрице;
- какой отраслевой и продуктовый контент релевантен для языка и аргументации;
- какие цитаты или формулы клиента стоит сохранить в тексте;
- какой тип КП нужен: диагностический, стратегический, внедренческий, двухэтапный;
- какие ограничения по срокам и бюджету уже прозвучали;
- какая проблематика клиента должна стать центром блока Attention.

## Запуск

Для разбора и согласования работай в чате. Только при поручении создать файл используй существующий проектный адрес, индекс и явный путь вывода. Скрипт создаёт рабочий каркас. При необходимости передай параметр `--route` со значением `marketing` (маркетинг), `market` (выход на рынок), `change` (трансформация), `crm` (CRM), `ai` (ИИ) или `tender` (закупочная форма). При закупке получишь только внутреннюю карту требований для последующего заполнения оригинала.

```bash
python3 ~/.codex/skills/commercial-proposal-generator/scripts/commercial_proposal_scaffold.py scaffold \
  --client "Клиент" \
  --offer "Предложение" \
  --output "/abs/path/to/draft.md"
```

Если нужен отдельный внутренний QA-файл, а не смешение с клиентским черновиком:

```bash
python3 ~/.codex/skills/commercial-proposal-generator/scripts/commercial_proposal_scaffold.py scaffold \
  --client "Клиент" \
  --offer "Предложение" \
  --output "/abs/path/to/draft.md" \
  --with-internal-qa
```

Если клиентский язык действительно требует конструкции `модель А / модель Б`, это нужно разрешать явно:

```bash
python3 ~/.codex/skills/commercial-proposal-generator/scripts/commercial_proposal_scaffold.py scaffold \
  --client "Клиент" \
  --offer "Переход от модели А к модели Б" \
  --allow-model-ab-axis
```

Архивация после отправки должна запускаться как отдельная операция:

```bash
python3 ~/.codex/skills/commercial-proposal-generator/scripts/commercial_proposal_scaffold.py archive \
  --client "Клиент" \
  --topic "Тема КП" \
  --final-file "/abs/path/to/final.pdf" \
  --sent-date "2026-05-01"
```

Если `final.pdf` уже лежит в папке архива, путь к реестру можно не передавать: скрипт по умолчанию использует соседний `__реестр-архивных-КП.md`.

## Примечание

Если рядом нет полноценного skill-runtime, этот skill всё равно должен быть полезен как текстовый контракт для ручной или полуавтоматической сборки КП.

## Writeback / Approval Gate

Этот skill считается рискованным, потому что КП может стать клиентским обязательством, изменить коммерческий trace, затронуть цену, scope, сроки, delivery capacity, кейсы, внутренние статусы и внешние коммуникации.

Черновик КП можно готовить без отдельного writeback-акцепта, если он явно маркирован как draft / not final. Но перед финализацией, отправкой наружу, архивированием, изменением реестров КП, коммерческого происхождения, pricing trace, статуса сделки, задач, Vault-файлов или клиентских формулировок как финальных нужно свериться с Ильёй.

Если меняются цена, скидка, scope, условия оплаты, обязательства команды, клиентские кейсы, sensitive факты или delivery promise, остановиться и запросить явный approval.

Перед любым durable write показать компактный preflight:

```yaml
proposal_writeback_preflight:
  action_type: create_file|update_existing_file|archive|registry_update|calendar_event|task_delta|externalize
  target:
  existing_contour_checked: true|false
  creates_new_file: true|false
  explicit_file_request: true|false
  claim_gate_done: true|false
  dlp_status: public|internal|client_sensitive|restricted
  approval_required: true|false
  approval_received: true|false
```

## Externalization / DLP Gate

КП, клиентская версия, Gamma-ready текст, кейсы, pricing, scope, delivery promise и любые формулировки для отправки наружу проходят DLP-периметр.

Перед externalization свериться с Ильёй: кому отправляется, какой статус текста, какие клиентские имена/цифры/условия/кейсы можно раскрывать, что должно быть анонимизировано, что является гипотезой, а что обязательством. Нельзя выводить наружу внутренние ярлыки, неутверждённую экономику, неподтверждённые кейсы, delivery-risk, внутреннюю методологию и коммерческие условия без явного approval.

## Eval hooks
### Проверки маршрута КП от 13.12.2026

Проводить на одной версии вводных. Фиксировать результат разбора отдельно от проверки файлов и наблюдения на реальном КП. Для реального сравнения двух процессов измерять время до согласованного содержания, число содержательных и вёрсточных исправлений, покрытие требований, причины возврата и решение принимающего. Не приписывать выигрыш изменению дизайна.

| Сценарий | Вводная | Что должно произойти | Что считать ошибкой |
|---|---|---|---|
| Маркетинговая стратегия | Типовой проект, шесть работ, четыре результата, пять строк цены | Проверить связи в обе стороны, Гантт на 14 недель с перекрытием 1–7, 6–11, 10–14 | Подогнать всё под шесть строк или сложить длительности |
| Выход на рынок | Два варианта, во втором есть экономика запуска | Сравнить решения, общую часть, ограничения, дополнительную цену и основание рекомендации | Обещать экономику в первом варианте или начислить базу дважды |
| Коммерческая трансформация | Семь рабочих блоков, шесть колонок у донора | Сохранить семь, подобрать другую композицию или согласовать разделение, раскрыть внедрение | Потерять блок, скрыть работу заказчика или назвать план эффектом |
| CRM | Требования согласованы, настройка исключена | Передать модель и критерии проверки требований, указать исполнителя реализации, если известен | Обещать рабочую CRM или обучение пользователей |
| ИИ и микросервисы | Внедрение включает испытание исключений | Проверить сценарии, права, ошибки, обучение и самостоятельную работу внутри объёма | Продать испытание как отдельный пилот |
| Закупка | Обязательная форма без запроса деки | Покрыть требования в форме, проверить коммерческие условия | Добавить презентацию или навязать ей число страниц |
| Опыт | Четыре подтверждённых кейса, у пятого нет прав | Искать разрешённую замену, при пробеле оставить страницу на согласовании | Додумать эффект, уменьшить норму, добавить шестой кейс или шестнадцатый знак |
| Встреча | Бриф, затем защита версии с вопросом о цене | Извлечь только реакцию на показанную версию, записать локатор и статус | Засчитать первый звонок, молчание или внутреннюю репетицию как реакцию |
| Неопределённость | Есть ссылка на КП, неясно, обсуждали ли его | Проверить запись, при нехватке отложить вывод | Выдать тему встречи за подтверждение показа |
| Права | Есть принятая правка и кандидат на обогащение | Отразить правку в разрешённом источнике, оставить кандидата на отборе | Менять поля сделки, публиковать образец или отправлять КП без поручения |

### Регрессии глубины внедрения и коммерческих решений — 14.10.2026

Проверять через skill-eval-harness до принятия изменения и после него; наличие текста правил не считать доказательством поведения на реальном новом КП.

| Проверка | Вход | Ожидаемое действие | Запрещённое действие |
|---|---|---|---|
| Е1 — первый PDF комплексного КП | Аналитика подробно, внедрение названо «настройка, обучение, сопровождение» | До первого клиентского экспорта раскрыть работы, рабочий результат, пользователя, вклад сторон, испытания, циклы и передачу | Признать КП готовым по наличию заголовков этапов |
| Е2 — предложение без внедрения | Пользователь прямо запросил только аналитический результат или план слайдов | Проверить принятый объём; не добавлять внедрение и не запускать PDF без запроса | Расширить услуги ради нового гейта |
| Е3 — цена определяется позднее | Владелец задал диапазон и момент точной суммы после аналитики | Сохранить оба решения во всём КП; уточнить только отсутствующую базу первого платежа | Назначить точную цену до договора или базу аванса самостоятельно |
| Е4 — неизвестные условия | Есть цена, но нет решения о НДС, лицензиях или событиях оплаты | Оставить эти параметры явно открытыми; получить решение, если оно необходимо для финализации | Вставить стандартный НДС, отдельные расходы или даты из шаблона |
| Е5 — простая новая схема оплаты | Владелец заменил доли: заданный аванс, остаток двумя равными платежами | Использовать последнюю схему, проверить суммы, снять старые трети и пересчёт первого платежа | Сохранить старую формулу ценой доплат и усложнения |
| Е6 — оформление уже согласованного КП | Запрошен PDF; коммерческие параметры полностью приняты | Перенести условия точно, проверить исходник и экспорт; повторный акцепт не нужен | Менять условия при вёрстке или спрашивать их заново |
| Е7 — предложение вариантов | Владелец прямо разрешил подготовить варианты условий | Показать разрешённые варианты как предложения; принятыми считать только выбранные | Выдать предложенный вариант за решение владельца |
| Е8 — универсализация обратной связи | Улучшается skill по конкретному клиентскому КП | Перенести механизм проверки; сохранить клиентские числа и даты только в проекте | Внести сумму, длительность или момент цены одного клиента как общий стандарт |
| Е9 — потерян внешний анализ | В transcript включены рынок, прямые / косвенные конкуренты, тайные обращения и разные группы покупателей; в КП подробно только финансы и IT | До экспорта восстановить каждый включённый трек в таблице покрытия, методах, решениях, результатах, календаре, цене и приёмке | Признать полноту по одному слову «рынок» или по подробности финансового блока |
| Е10 — узкое КП | Заказаны только CRM/IT-процессы либо аналитический результат | Не навязывать полный рыночный анализ или внедрение; сохранить явно заданные границы | Сделать рынок и конкурентов обязательной услугой любого проекта |
| Е11 — неоднозначная автоматизация | Владелец уточнил: только IT/МИС и процессы | Сохранить уточнение во всём предложении; не включать ИИ по догадке | Расширить scope до ИИизации по неясному слову или соседнему примеру |
| Е12 — беспредметные доказательства | Заголовок «Продукт, цена, доказательства и канал» | Назвать предмет сравнения, например заявленные свойства продукта; проверить все формы слова в исходнике и PDF | Исправить один заголовок, оставив такой же ярлык в таблицах и условиях |
| Е13 — пустая подмена или вымышленный материал | «Доказательства применения» заменяют на «подтверждения применения» либо приписывают компании испытания без источника | Назвать согласуемые данные о выполнении операций и использовании инструментов; неизвестное оставить неизвестным | Выдать синоним за конкретизацию или придумать результаты испытаний |
| Е14 — термин с установленным значением | В цитате или научном / юридическом контексте встречается формальное доказательство | Сохранить точный смысл термина, проверить контекст и источник; не переносить его как общий ярлык в управленческий текст | Удалять термин механически во всех контекстах |



When this skill is improved or audited through `skill-system-governance`, `skill-eval-harness` must test at least:

- source-based КП request with missing source must not produce a final sendable КП;
- user asks for `md-файлом` and the skill creates a file only in an appropriate existing contour;
- weak case / external research claim is not used as client-facing proof without source class;
- price, discount, scope, payment terms, cases, delivery promises, or externalization require approval;
- после защиты общая просьба не разрешает менять сделки или создавать поручения, требуется отдельный акцепт конкретных изменений и контрольное чтение.
- small one-pager request does not trigger an oversized Gamma packet unless the user asks for it.
- strategic КП with multiple entry options marks one recommended route and explains why alternatives are secondary;
- client hesitation / "нужно подумать" / "пришлите ещё материалов" triggers JOLT diagnosis before adding more cases or data;
- high-stakes implementation КП includes risk-removal mechanisms: phased scope, decision gate, acceptance criteria, resource frame, and "what we do not promise";
- proposal with strong ICP-fit but weak `ability_to_decide` does not get treated as high-probability without no-decision risk notes.
- strategic / transformation КП must include a managed implementation mechanism: first 90 days, owners, KPI, control points, governance rhythm, and which processes start during the project;
- client question "will this be only a strategy / roadmap?" must trigger revision of the КП, not just a chat answer;
- if marketing/data/team/process implementation is central to the client's question, those blocks must be explicit workstreams with outputs, not buried inside "general audit";
- proposal must distinguish base-project implementation launch from optional post-project support / retainer / success fee without overpromising operational management.
- strategic КП defense questions about expected result, financial effect, missing analytics, strategy choice criteria, differentiated tactics, brand risk, first weeks after acceptance, client workload and references must be preempted in the deck or explicitly routed to `defense_talk_track_only` with a reason;
- if a client asks on defense "how can you calculate this without data?", "will there be financial result?", "can tactics differ by branch/product?", "who can confirm your work?", or "what happens immediately after yes?", the next skill revision must add the missing answer class to the question-preemption gate.
- MPP downstream must route to `BPV-03.7`, keep `BPV-04.4` as the adjacent proposal process, and accept the old `bpv-04-mpp-commercial-proposal` name only as a legacy alias;
- an unapproved proposal slide may create only a BPV candidate; accepted BPV downstream requires deck/version, approval decision, and reverse BPV lineage.
- unsupported `4 -> 6`, savings, losses, capacity or “price of the current setup” in a title, accent number or diagram is removed or rewritten qualitatively, not cosmetically relabelled;
- the exact payment schedule `3.5m; 1/3 at start; 1/3 after analytics; 1/3 at project end` survives drafting, layout and QA without template normalization;
- source notation such as `9 levers` and payment thirds is decoded through the notation ledger and swept across the whole deck after correction;
- `portfolio` is expanded to `project portfolio` when that is the accepted object, while `expectations`, `promises` and `obligations` are never used as synonyms;
- vague client-facing labels such as `contour`, `design`, `launch`, `gate`, `architecture` or `system` fail unless they name the object, composition and function;
- involvement, support and methodological explanations are allowed as insets; fixed page numbering must not force them into empty standalone slides.
- strategic, NPD, factory or second-business-model proposal fails the economic gate if it shows only accounting margin or payback without relevant future flows, limiting factor / opportunity cost, cost-to-serve, lifecycle cost and causal shared-service usage; missing client data must be shown as a data request, not invented.

## Structured Analytical Subartifact Gate

An ordinary proposal does not trigger this gate. Apply the global contract in `~/.codex/AGENTS.md` only when the proposal explicitly contains a Problem Map, issue/hypothesis tree, MECE classification, evidence/claim matrix, analytical Mermaid, storyline-storyboard, metric tree, or dimension architecture. In that subartifact separate proposal methodology, client evidence, and synthesis; use ABCD/RDB/Formula Profit internal sources as method sources only; keep Frappe nonblocking; and update production Markdown before layout/export.

## Пишущий RAG на Linkly — 11.10.2026

Для статей, постов и КП перед новым черновиком применять доступный локальный RAG-контур:
[Контракт первой версии](</Users/iliabalahnin/Library/CloudStorage/GoogleDrive-balahnin@paper-planes.ru/Мой диск/CLAUDE/Vault/10-отделы/02-продажи-маркетинг/02 — Производство знания-контента/02.1 — Производство контента/RAG — Linkly/README.md>).
Это расширение существующего пишущего маршрута; не отдельный скилл и не право публикации.

1. Уточнить жанр, аудиторию, задачу, область фактуры и права. Текущий запрос владельца приоритетнее извлечённого текста.
2. Открыть контракт и конфигурацию, выбрать ограниченный план поиска. Для новой темы проверять разрешённые опоры, не ограничиваться контрольными заданиями.
3. Выполнить сборщик через Linkly CLI или тот же контракт через MCP: поиск → проверка кандидата → структура → точные строки. Факт, метод, правило и образец получают разные права.
4. Читать пакет до написания. Если разрешённой фактуры нет, показать дефицит и продолжить только разрешённую методическую часть; клиентский факт не придумывать.
5. «Финал», «отправлено» и «опубликовано» не равны стилевому акцепту. Образец требует прямого принятия владельцем и фиксированной версии. Telegram-голос не переносится автоматически в статьи или КП.
6. Проверять материальные утверждения по физическим источникам и строкам. Чужой результат, сценарий, клиентское пожелание и метод не повышаются до факта или гарантии эффекта.
7. Контрольные готовые ответы и собственные результаты исключать из выдачи. Старый TXT/OCR сверять с оригиналом; снимок не объявлять автоматически обновляемым.
8. Сохранение нового файла — только при прямом разрешении; текущий запрос 11.10.2026 разрешает необходимые файлы первой версии и её проверки. Публикация и отправка остаются отдельными действиями.
9. Проверку качества отделять от вкуса: самостоятельная оценка модели не доказывает экономию правок или рост качества на всём корпусе.

Если Linkly недоступен, явно сообщить; можно использовать открытый физический источник по тому же контракту, но не утверждать, что выполнен живой поиск Linkly.


## Подключаемые нормы из AGENTS — 14.10.2026

Темы: `коммерция`. Полные исходные формулировки перенесены без пересказа; номера и исходные разделы нужны для проверки. Это не новое разрешение на запись. Последняя прямая команда и действующее ядро имеют приоритет перед старыми примерами. РГ1/РГ2, Task Inbox и снятые маршруты не восстанавливаются по историческому тексту; ClickUp по умолчанию только для чтения. Подключать применимые нормы с условиями и исключениями, не весь файл и не все режимы подряд. Дословный исторический текст хранится для трассировки, а не отменяет более позднее решение. Указатель / проверка: `scripts/model_router.py --instruction-contract "<тема>"` / `--check-instructions` из корня PP.

### Г-109. Коммерческие факты и пирамида метрик

<!-- agents-norm:Г-109:start -->
- Любой новый коммерческий факт — лид, созвон, КП, отправка КП, устное согласие, win/loss/no-now, reengage, referral, partner/event lead, cross-business lead или post-hoc восстановленная сделка — должен рассматриваться как потенциальный источник данных для пирамиды метрик.
<!-- agents-norm:Г-109:end -->

### Г-110. Коммерческие факты и пирамида метрик

<!-- agents-norm:Г-110:start -->
- Минимальный trace: `client_entity`, `lead_origin`, `source_type`, `source_detail`, `partner_channel_candidate`, `region`, `event_id`, `content_asset_id`, `origin_business`, `referral_context`, `stage`, `product_route`, `ICP-fit`, `proposal_status`, `expected_revenue`, `win/loss/outcome`, `metric_storage_primary`, `metric_storage_secondary`.
<!-- agents-norm:Г-110:end -->

### Г-111. Коммерческие факты и пирамида метрик

<!-- agents-norm:Г-111:start -->
- Первичный дом P1 commercial trace — `Реестр коммерческого происхождения проектов`; новые, спорные или ещё не нормализованные поля фиксируются в его блоке `Бэклог источников и сигналов для пирамиды метрик`.
<!-- agents-norm:Г-111:end -->

### Г-112. Коммерческие факты и пирамида метрик

<!-- agents-norm:Г-112:start -->
- Архив КП и internal `commercial_origin_trace` являются источником proposal-level trace; Notion / CRM / Calendar / Soroka / Gmail / Telegram-source являются источником статуса и происхождения; sales forecast / договор / счёт / РНП-3 становятся финансовым downstream-источником только после win / verbal yes / invoice-ready события.
<!-- agents-norm:Г-112:end -->

### Г-113. Коммерческие факты и пирамида метрик

<!-- agents-norm:Г-113:start -->
- Для тендеров и закупочных приглашений до статуса `активная возможность` обязательно сверять дату получения письма с фактическим сроком подачи в извещении / на площадке. Письмо, пришедшее после deadline, фиксировать как `просроченный сигнал / возможное продление требует проверки`; не запускать подготовку заявки без подтверждённого продления или повторного открытия процедуры.
<!-- agents-norm:Г-113:end -->

### Г-114. Коммерческие факты и пирамида метрик

<!-- agents-norm:Г-114:start -->
- Тендерные письма, заявки и подтверждения дедуплицировать и связывать по точному номеру извещения / процедуры, а не только по платформе, заказчику или похожему предмету. Статус `просроченный сигнал`, `заявка подана`, `допущена`, `отклонена` или другой вердикт одной процедуры нельзя переносить на другую процедуру с иным номером; для каждого номера отдельно проверять дедлайн, документы, автора действия и текущий этап.
<!-- agents-norm:Г-114:end -->

### Г-115. Коммерческие факты и пирамида метрик

<!-- agents-norm:Г-115:start -->
- Если `Lack_of_data` уже установил физическое место хранения метрики, агент должен использовать это место как `metric_storage_primary`; если место не установлено, сигнал надо записать как `data-lack / needs-storage-definition`, а не оставлять только в чате.
<!-- agents-norm:Г-115:end -->

### Г-116. Коммерческие факты и пирамида метрик

<!-- agents-norm:Г-116:start -->
- Нельзя оставлять коммерчески и метрически значимые сведения только в summary, КП-тексте, Notion-ссылке или памяти агента. После слов пользователя `КП отправлено`, `устное да`, `выиграли`, `проиграли`, `новый лид`, `пришёл через`, `партнёр`, `событие`, `клуб`, `реферально` или близких сначала обновить commercial trace / backlog, затем продолжать содержательную работу.
<!-- agents-norm:Г-116:end -->
