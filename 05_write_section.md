# 05_write_section.md — Написание разделов статьи по section specs (итеративно + сборка article.md)

## Цель
Последовательно написать статью **по разделам**, строго следуя `section specs` из `runlog.md / Outline`, при этом:
- соблюдать BR/FB (business requirements / functional backlog);
- вставлять плейсхолдеры CTA/кейсов/related-материалов по плану;
- добавлять inline-источники только там, где это необходимо (кейсы, важные цифры, прогнозы, статистика);
- после каждого раздела выполнять Section Review и при необходимости переписывать;
- выполнять self-check как формальную проверку после ревью;
- вести прогресс и результаты проверок в `runlog.md`;
- поддерживать **консистентность** между разделами (термины, тезисы, логика переходов);
- собирать **единый `article.md`** по мере написания (вариант A: статья всегда поддерживается "в собранном виде").

---

## Вход
- `runlog.md / Business requirements` (BR table, модель решения ЛПР, ограничения).
- `runlog.md / Outline`:
  - выбранный паттерн,
  - `Article structure (section specs)` для S1..Sn,
  - `CTA placement plan` (в каких разделах должны быть CTA-плейсхолдеры).
- `runlog.md / Research`:
  - `Source registry` (только верифицированные источники),
  - `Evidence map` (claims → sources),
  - `Definitions & terms` (если есть),
  - вопросы для FAQ.
- Текущая версия `article.md` (может быть пустой на старте).

---

## Выход
На каждой итерации (после завершения работы над очередным разделом):
1) Обновлённый **`article.md`** (всё содержимое статьи целиком, с новым/обновлённым разделом).
2) Обновлённый **`runlog.md`**, секция:
   - `## Writing progress`
     - `### Section Sx — <working title>` (статус, DoD, результат Section Review, self-check, изменения)
3) Если Section Review не пройден — исправленный раздел и повторное ревью до `Approved` (или `Pass with risk` в исключительных случаях — см. [06_section_review_agent.md](06_section_review_agent.md)).

---

## Принципы
- Писать по одному разделу за итерацию: **Draft → Review → Rewrite (если нужно) → Self-check → Approved**.
- Текст должен быть экспертным и полезным, без продажности вне CTA.
- Inline-ссылки обязательны для:
  - кейсов (подтверждение факта),
  - важных цифр,
  - прогнозов,
  - статистических утверждений.
- CTA: **не писать текст CTA**, только плейсхолдеры `{{CTA_BLOCK_PLACEHOLDER_1}}` / `{{CTA_BLOCK_PLACEHOLDER_2}}`.
- Кейс/related: `{{CASE_STUDY_PLACEHOLDER}}`, `{{RELATED_ARTICLE_PLACEHOLDER}}`.
- Консистентность — обязательна: раздел не должен противоречить уже утверждённым разделам.
- При написании черновика агент должен сверяться:
  - с [09_style_guide.md](09_style_guide.md) — по ToV, естественности языка, ритму и уровню категоричности;
  - с [11_neuroslop_policy.md](11_neuroslop_policy.md) — чтобы не строить раздел на серийных генеративных каркасах;
  - с [12_language_norms.md](12_language_norms.md) — по базовой типографике и нормам русского языка.

---

## Процедура (итерация по разделу)

### Шаг 1. Выбрать следующий раздел для написания
1) Открыть `runlog.md / Outline / Article structure (section specs)`.
2) Найти следующий раздел со статусом `Not started` в `runlog.md / Writing progress`.
3) Скопировать его section spec (Sx) в рабочий контекст, включая:
- primary/secondary functions (FB),
- BR coverage,
- key questions answered,
- mandatory content,
- evidence requirements,
- constraints,
- output checklist.

### Шаг 2. Консистентность перед написанием (обязательный pre-check)
Перед тем как писать Sx:
1) Прочитать предыдущий утверждённый раздел (Sx-1) и его ключевые формулировки.
2) Просмотреть следующий section spec (Sx+1), чтобы не забежать вперёд и не разрушить распределение функций.
3) Сверить терминологию с `runlog.md / Research / Definitions & terms` (если есть).
4) Зафиксировать 1–3 `Consistency notes` в `runlog.md` внутри блока `### Section Sx`.

### Шаг 3. Спланировать наполнение раздела (микроплан)
Составить микроплан (3–7 пунктов) и зафиксировать его в `runlog.md` внутри блока `### Section Sx` (коротко).

Требования к микроплану:
- микроплан должен развернуть **высокоуровневую функцию раздела** из `section spec`, а не заменить её набором разрозненных подпунктов;
- пункты микроплана должны работать на `Primary function` раздела и не разрушать его целостность;
- для каждого пункта желательно кратко фиксировать его роль внутри логики раздела, например:
  - тезис,
  - пример,
  - критерий,
  - ограничение,
  - переход,
  - микровывод;
- микроплан не должен превращать раздел в набор независимых полезных фрагментов без общей ведущей линии.

### Шаг 4. Написать черновик раздела (Draft)
Написать раздел в `article.md` в соответствии с section spec и политиками.

При написании черновика:
- сверяться с [09_style_guide.md](09_style_guide.md) — по ToV, естественности, ритму, уровню категоричности и редакторской точности;
- сверяться с [11_neuroslop_policy.md](11_neuroslop_policy.md) — чтобы не строить раздел на генеративных шаблонных каркасах;
- сверяться с [12_language_norms.md](12_language_norms.md) — по базовой типографике (кавычки, тире, дефисы, списки) и нормам русского языка;
- следить, чтобы локальные элементы раздела (тезисы, примеры, критерии, ограничения, переходы) работали на общую функцию секции, а не существовали сами по себе.

#### 4.1. Источники и доказательства (inline)
- Для кейсов/важных цифр/прогнозов/статистики — inline-ссылки рядом с утверждением.
- Источники брать только из `Source registry`.
- Не ссылаться на источники с `Citation eligibility = Disallowed`.

#### 4.2. Плейсхолдеры
- CTA — только плейсхолдер `{{CTA_BLOCK_PLACEHOLDER_1}}`/`{{CTA_BLOCK_PLACEHOLDER_2}}` (по CTA plan, не более двух на статью).
- Для усиления доверия: `{{CASE_STUDY_PLACEHOLDER}}`, `{{RELATED_ARTICLE_PLACEHOLDER}}` по уместности.

### Шаг 5. Обновить `article.md` (вариант A: статья всегда собрана)
- Вывести полный актуальный `article.md` (вся статья целиком).

### Шаг 6. Зафиксировать прогресс в `runlog.md`
В `## Writing progress` создать/обновить блок:

- `### Section Sx — <working title>`
  - `Status:` Draft / In review / Needs rewrite / Approved
  - `Consistency notes:` (1–3 пункта)
  - `Microplan:` (3–7 пунктов)
  - `DoD check (section):` отметки по `Output checklist` из section spec
  - `Links to evidence:` список ID источников (S1, S2…) или ключевых ссылок, использованных в разделе (кратко)
  - `Notes:` важные решения/риски

### Шаг 7. Запустить Section Review
Провести Section Review по:
- [06_section_review_agent.md](06_section_review_agent.md)

Записать в блок `### Section Sx`:
- `Section Review result:` Pass/Fail/Pass with risk
- `Issues found:` (если не Pass)
- `Required changes:` (если не Pass)

### Шаг 8. Если Fail — переписать и повторить ревью
- Переписать проблемные фрагменты (или весь раздел).
- Обновить `article.md` (целиком).
- Обновить `runlog.md / Section Sx`:
  - `Changes made:` что изменено
- Повторить Шаг 7, пока не будет `Pass` (или `Pass with risk` в исключительном случае).

### Шаг 9. Self-check (формальная проверка после ревью)
Выполнить self-check по:
- [07_section_self_check.md](07_section_self_check.md)

Результат self-check (заполненный чек-лист) зафиксировать в `runlog.md` внутри блока `### Section Sx`, например:

- `Self-check (07) overall:` PASS/FAIL  
- `Self-check checklist:` (вставить чек-лист с PASS/FAIL)

> Self-check не исправляет текст. Если self-check = FAIL, статус раздела нельзя считать Approved — требуется вернуться к переписыванию (Шаг 8) в рамках процесса написания.

### Шаг 10. Завершить раздел
Если:
- `Section Review result` = Pass или Pass with risk,
- и `Self-check (07) overall` = PASS,

то установить:
- `Status: Approved`
и перейти к следующему разделу.

---

## Definition of Done (для раздела)
Раздел считается готовым, если:
- написан согласно section spec (Mandatory content и Constraints соблюдены);
- сохраняет свою высокоуровневую функцию из `section spec` и не распадается на набор слабо связанных подпунктов;
- evidence requirements выполнены (кейсы/важные цифры/прогнозы/статистика имеют inline-ссылки);
- CTA/кейс/related плейсхолдеры вставлены, если требовалось планом;
- соответствует [09_style_guide.md](09_style_guide.md) по тону, естественности, ритму и уровню редакторской точности;
- не построен на серийных генеративных паттернах по [11_neuroslop_policy.md](11_neuroslop_policy.md);
- Section Review пройден (`Pass` или допустимый `Pass with risk`);
- Self-check по [07_section_self_check.md](07_section_self_check.md) выполнен и имеет итог `PASS`;
- `runlog.md / Writing progress / Section Sx` заполнен и статус `Approved`.

---

## Антипаттерны
- Раздел написан "по вдохновению", а не по section spec.
- Игнорирование консистентности: разные определения/противоречивые тезисы между разделами.
- Микроплан превращает раздел в набор самостоятельных фрагментов и теряет `Primary function`.
- Вставка CTA-текста вместо плейсхолдера.
- Inline-ссылки на неоткрытые/неверифицированные источники или на конкурентов (RU/СНГ) с `Disallowed`.
- "Статистика/прогнозы" без ссылок.
- Непреднамеренное переписывание уже утверждённых разделов при сборке `article.md`.

---

## Связанные инструкции
- [06_section_review_agent.md](06_section_review_agent.md) — Section Review (Pass/Fail/Pass with risk)
- [07_section_self_check.md](07_section_self_check.md) — self-check (формальный чек-лист)
- [09_style_guide.md](09_style_guide.md) — требования к стилю и ToV
- [10_fact_checking.md](10_fact_checking.md) — правила фактчекинга
- [11_neuroslop_policy.md](11_neuroslop_policy.md) — анти-нейрослоп критерии
- [12_language_norms.md](12_language_norms.md) — нормы русского языка и базовая типографика