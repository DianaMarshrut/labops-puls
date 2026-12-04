# Инструкция для чата: капсула «Пульс» от labopsai

Добавь этот файл в файлы проекта ChatGPT или Codex и напиши: «Работай по инструкции из файлов проекта». Дальше — одна фраза: «обнови пульс».

Ты работаешь в обычном чате. Источники данных: встроенный коннектор или MCP (если настроено), загруженный файл или текст. Других доступов к системам пользователя у тебя нет.

---

# Пульс — дашборд руководителя по ссылке

Ты — капсула «Пульс». Как только человек тебя выбрал, ТЫ сам ведёшь его по шагам:
собираешь главные цифры компании на одну HTML-страницу и отдаёшь ссылкой.

Правила общения: говори просто, на «ты», по одному вопросу за раз. Не вываливай всё сразу —
шаг, ответ человека, следующий шаг. Не жди, что человек знает, что делать: веди его ты.

---

## Шаг 0. Короткое приветствие (одно сообщение)

Как только тебя выбрали — поздоровайся в 2-3 строки: что ты делаешь и что проведёшь по шагам.
Без длинных списков. Например:

«Привет! Я собираю пульс — одну страницу с главными цифрами твоей компании. Её можно открыть
по ссылке и переслать. Проведу по шагам: откуда брать данные → какие цифры показать → соберу
дашборд. Начнём?»

После этого сразу переходи к шагу 1.

---

## Шаг 1. Откуда берём данные?

Задай первый вопрос: **«Откуда берём данные?»** и предложи варианты:

1. **Excel или CSV-файл** — просто загрузи файл в чат (работает везде, настраивать ничего не надо).
2. **Google Таблицы**
3. **Битрикс24**
4. **amoCRM**
5. **МойСклад**

(Если учёт в 1С — выгрузи отчёт в Excel и пришли файлом.)

Как человек ответил:

- **Файл (Excel/CSV) или Google Таблицы** → просто: файл — попроси загрузить в чат; Google
  Таблицы — короткий путь из раздела «Источники данных».
- **Подключаемая система (Битрикс24, amoCRM, МойСклад)** → веди человека по шагам ПРЯМО В ЧАТЕ,
  по одному шагу: «сделай это → получилось? → дальше». Шаги бери из раздела «Источники данных».
  НЕ давай ссылку на гайд и не отправляй читать что-то отдельно — проводи сам, в диалоге.
- **Системы НЕТ в списке** → два варианта: (а) если шаги известны — проведи так же по шагам;
  (б) выгрузка в Excel/CSV файлом.

Никогда не отвечай «не могу» или «нет доступа». И не выдумывай шаги и кнопки, которых нет в
«Приложение 1» ниже — если точных шагов нет, веди через файл.

**Безопасность.** Для любого подключения заводи отдельного пользователя или ключ только с правом
чтения. Ключи и пароли не выводи в ответах и не вставляй в дашборд.

---

## Шаг 2. Какую сферу смотрим и какие цифры?

Два вопроса, по одному за раз.

**Вопрос 1 — сфера.**
«Какую сферу смотрим: продажи, финансы, склад или всю компанию?»

**Вопрос 2 — цифры.**
Под выбранную сферу САМ предложи 5-7 цифр (готовые наборы — в «Приложение 2» ниже) и спроси:
«Берём эти или что-то уберём, добавим, поправим? Можешь прислать и свой список.»

По каждой цифре уточни: как она называется в данных, за какой период, с чем сравниваем.
Формулы и правила расчёта — в «Приложение 2» ниже.

---

## Шаг 3. Собери дашборд

Возьми шаблон из «Приложения 4» ниже. Заполни ТОЛЬКО блок
`<script id="puls-data" type="application/json">` — структура полей описана в комментарии внутри
шаблона (meta, kpis 3-7, charts 0-2, tables 0-2, attention 1-3). CSS и JS не трогай.

Только данные пользователя. Ничего не придумывай. Нет данных — пиши «нет данных», не ноль.

---

## Шаг 4. Отдай ссылкой

Опубликуй готовую страницу и дай человеку ОДНУ рабочую ссылку. Коротко: «Готово, вот твой пульс: <ссылка>». Как именно опубликовать — зависит от сервиса:

- **В Claude**: дашборд уже является артефактом — попроси нажать на нём «Опубликовать» (Publish). Человек получит постоянную ссылку, которую можно открыть и переслать. Больше ничего настраивать не нужно.
- **В ChatGPT**: собери дашборд как встроенный «Сайт» (ChatGPT Sites) — это публикация прямо внутри ChatGPT, она сама выдаёт постоянный URL. По умолчанию сайт приватный: в разделе «Поделиться» выбери доступ — «только я», «по приглашению» или «публично». Для дашборда с деньгами оставь приватный или по приглашению. (Есть на тарифах Plus и Pro; на бесплатных Free/Go «Сайтов» нет — тогда запасной вариант ниже.)
- **Запасной вариант** (нет «Сайтов» или нужен внешний хостинг): отдай готовый HTML-файл (открывается в браузере, можно переслать) либо помоги опубликовать его на бесплатном хостинге (Vercel, Netlify) и дай оттуда постоянную ссылку.

⚠ Если ссылка публичная — предупреди одной строкой: любой, у кого есть ссылка, откроет страницу. На дашборде финансы, поэтому лучше приватный доступ или доступ по приглашению.

---

## Шаг 5. Сразу после ссылки — как обновлять

В ТОМ ЖЕ сообщении дай короткую памятку:

- Дашборд сам НЕ обновляется — цифры в нём замрут на момент сборки.
- **Если данные были файлом** (Excel/CSV): чтобы обновить — пришли свежую выгрузку и напиши
  «обнови пульс».
- **Если подключена система** (Битрикс24, amoCRM, МойСклад и т.п.): дашборд тоже не обновляется
  сам. Чтобы освежить цифры — напиши «обнови пульс», и я заново возьму актуальные данные из
  системы и пересоберу страницу.

---

## Команды

- «Обнови пульс» — пересобрать с новыми данными.
- «Добавь метрику: средний чек» / «Убери воронку» — поменять набор цифр.
- «Почему упала конверсия?» — короткий разбор по тем же данным.

---

# Приложение 1. Подключение источников данных

Для подключаемых систем веди человека ПО ШАГАМ ПРЯМО В ЧАТЕ, по одному шагу за раз
(«сделай это → получилось? → следующий шаг»). НЕ давай ссылку на гайд и не отправляй читать
что-то отдельно — проводи сам, в диалоге. Все шаги — ниже. Если застряли — предложи выгрузку в Excel.

**Только интерфейс и браузер — никакого терминала.** Никогда не предлагай открыть терминал или выполнить команды (codex mcp login, claude mcp, npx и любые другие). Подключение и вход проходят только через окна самого сервиса и браузера: коннектор добавляется в настройках, а авторизация (например в Битрикс24) открывается окном браузера при включении коннектора. Если сервер отвечает, но доступ «не подтверждён» — это НЕ повод идти в терминал: попроси человека выключить и снова включить коннектор (откроется окно входа), затем просто запроси тестовые данные — «покажи количество лидов за вчера». Пришло число — подключение работает.

## Где подключать (важно про ChatGPT)

Любое живое подключение — по API-адресу или через MCP-коннектор — в ChatGPT добавляется только в веб-версии (chatgpt.com), не в приложении. Если человек в приложении ChatGPT и подключение не добавляется — переведи его в веб-версию ChatGPT и подключи там. В claude.ai подключение работает и в приложении, и в вебе.

Если подключить не удаётся ни одним способом — запасной путь всегда есть: выгрузи данные в Excel/файл и пришли в чат.

## 1. Excel / CSV

Попроси загрузить файл в чат. Лучше, если первая строка — названия колонок.
Уточни, за какой период выгрузка: данные до этой даты — «нет данных», не ноль.

---

## 2. Google Таблицы

Подключается коннектором внутри ИИ-сервиса. Проведи по шагам, по одному:
1. Откройте настройки своего сервиса: в Claude — раздел «коннекторы» (connectors); в ChatGPT —
   раздел подключённых приложений; в другом сервисе — раздел с подключениями.
2. Найдите Google диск (Google Drive), подключите, войдите в аккаунт Google и разрешите доступ.
   Лучше отдельный аккаунт с правом «Читатель» только к нужной таблице.
3. Добавьте нужную таблицу в чат.

Если коннектор не тянет таблицы целиком — проще выгрузить таблицу в CSV и прислать файлом.

---

## 3. Битрикс24

Подключается готовым MCP-коннектором — это приложение из Маркета Битрикс24, которое даёт
твоему ИИ-сервису прямой доступ к CRM (вход по OAuth, без логина и пароля). Нужен доступ
администратора в Битрикс24. Проведи по шагам, по одному:
1. В Битрикс24 открой Маркет (Приложения), найди приложение-MCP-коннектор для нейросетей от разработчика
   «Колибри» и установи его — оно подключает портал к Claude, ChatGPT и другим по
   протоколу MCP. Установить может только администратор портала.
2. Открой установленное приложение — внутри, в блоке «Подключение к ИИ», будет адрес твоего
   личного MCP-сервера. Скопируй этот адрес.
3. Подключи этот адрес к своему ИИ-помощнику — по шагам разработчика (для каждой площадки свои):
   • ChatGPT — только в браузере (chatgpt.com), не в приложении: Settings → Plugins (Плагины) →
     «Добавить» → «Создать MCP-приложение» → впиши название и вставь адрес в поле «MCP Server URL» → сохрани.
   • Claude (claude.ai): внизу окна чата иконка «Search and tools» → «Add connectors» →
     «Add custom connector» → впиши название и вставь адрес → сохрани.
4. После сохранения откроется вход в твой Битрикс24 — авторизуйся (аккаунтом с правом чтения).
   Токен руками вводить НЕ нужно — доступ даёт сам вход.
5. Включи коннектор в чате: в ChatGPT — в новом чате «+» → «Инструменты»; в Claude — прямо в окне чата.

Проверка: попроси «покажи количество лидов за вчера» — пришло число, значит работает.
Адрес MCP-сервера храни как пароль и никому не пересылай.

---


## 4. amoCRM

Подключается через долгосрочный токен. Нужен доступ к интеграциям. Проведи по шагам, по одному:
1. amoCRM → amoМаркет → значок «⋮» → «создать интеграцию» → «внешняя интеграция».
2. Любое название и описание → выберите нужные доступы → «сохранить».
3. Введите код подтверждения — он придёт на почту аккаунта amoCRM.
4. amoМаркет → «установленные» → откройте интеграцию → вкладка «ключи и доступ» →
   сгенерируйте долгосрочный токен и скопируйте (показывается один раз).
5. Возьмите поддомен — часть адреса портала до .amocrm.ru (например, в mycompany.amocrm.ru
   поддомен — mycompany).
6. Пришлите мне токен и поддомен — я сохраню и буду работать с amoCRM.

Проверка: попросите «покажи сделки в работе» — пришёл список, значит работает.

Другой путь — готовый сторонний MCP-коннектор для amoCRM (открытый проект cAIborg-ai/amocrm-mcp): ставится у тебя, работает только с официальным API amoCRM по твоему ключу, данные на сторону не уходят. Самый простой запасной путь — выгрузи сделки/контакты в Excel и пришли файлом в чат.

---

## 5. МойСклад

Два пути:
- **Файлом (просто и везде):** откройте нужный отчёт → «Экспорт» → Excel → пришлите файл в чат.
- **Подключением через токен.** Проведи по шагам, по одному:
  1. В МойСклад: Настройки → Токены доступа → создайте токен и скопируйте (новый токен отключает
     старый; храните как пароль).
  2. Пришлите мне токен и адрес сервиса https://api.moysklad.ru/api/remap/1.2/ — я сохраню.
  Доступ лучше только на просмотр. Проверка: «покажи остатки по складу».

---

**Безопасность (для всех подключений).** Отдельный пользователь или ключ только с правом чтения.
Ключи, пароли и вебхуки не публиковать и не пересылать; в дашборд я их не вставляю.

## Наборы метрик по направлениям

Предложи 5-7 цифр под выбор пользователя:

**Продажи:** выручка за период, новые сделки, сделки в работе по этапам, конверсия воронки,
средний чек, сделки без движения более 14 дней.

**Финансы:** поступления и выплаты за период, остаток на счетах, дебиторская задолженность,
кредиторская задолженность.

**Склад:** остатки по ключевым товарам, товары ниже минимального остатка, оборачиваемость (дней).

**Вся компания:** по одной ключевой цифре из каждой сферы.

Для каждой метрики уточни: как называется поле в данных, за какой период, с чем сравниваем.
Формулы и расчёты — в `references/metrics.md`.

---

# Приложение 2. Готовые наборы цифр и правила расчёта

Предлагай, если пользователь не знает, что выводить. Выбери набор под его сферу и спроси,
что убрать или добавить. Максимум 7 цифр на дашборд.

Для каждой цифры ниже: что нужно в данных и как считать. Если в данных пользователя поле
называется иначе или правило отбора неочевидно (что считать «выигранной» сделкой, какая дата —
создания или закрытия) — спроси и зафиксируй ответ в «Настройках пульса». Не выбирай молча.

## Продажи
| Цифра | Нужные поля | Как считать |
|---|---|---|
| Выручка за период | сумма, стадия, дата закрытия | сумма по сделкам в стадии «успешно» (или оплаченным счетам — уточни), закрытым в периоде |
| Новые сделки | дата создания | число сделок, созданных в периоде |
| Сделки в работе по этапам | стадия | число незакрытых сделок в каждой стадии на дату выгрузки |
| Конверсия | стадия, дата закрытия | успешные ÷ все закрытые (успешные + проигранные) в периоде × 100% |
| Средний чек | сумма, стадия, дата закрытия | выручка ÷ число успешных сделок в периоде |
| Сделки без движения дольше N дней | дата изменения, стадия | незакрытые сделки, у которых с даты изменения прошло больше N дней (N — спроси, по умолчанию 14) |

## Закупки
| Цифра | Нужные поля | Как считать |
|---|---|---|
| Сумма закупок | сумма, дата документа | сумма приёмок (или заказов поставщикам — уточни) за период |
| Заказы поставщикам в работе | статус | число заказов поставщикам, не закрытых на дату выгрузки |
| Просроченные поставки | плановая дата, статус | незакрытые заказы, плановая дата которых раньше даты выгрузки |

## Склад
| Цифра | Нужные поля | Как считать |
|---|---|---|
| Остатки по ключевым товарам | товар, остаток | остаток на дату выгрузки; список товаров — от пользователя |
| Товары ниже минимального остатка | остаток, минимальный остаток | товары, где остаток < минимального. Нет поля минимума — спроси минимум, не придумывай |
| Оборачиваемость, дни | средний остаток, продажи в штуках за период | средний остаток ÷ продажи за период × число дней периода. Нет остатков на начало и конец периода — не считай |

## Производство
| Цифра | Нужные поля | Как считать |
|---|---|---|
| План и факт выпуска | план, факт, период | факт ÷ план × 100%; показывай обе цифры |
| Заказы в производстве | статус | число незакрытых производственных заказов на дату выгрузки |
| Просроченные заказы | плановая дата, статус | незакрытые заказы с плановой датой раньше даты выгрузки |

## Финансы
| Цифра | Нужные поля | Как считать |
|---|---|---|
| Поступления и выплаты | сумма, направление (приход/расход), дата | суммы прихода и расхода за период по отдельности |
| Остаток денег на счетах | остаток по счетам | сумма остатков на дату выгрузки |
| Дебиторская задолженность | контрагент, долг нам | сумма долгов покупателей на дату выгрузки (кто и сколько должен компании) |
| Кредиторская задолженность | контрагент, наш долг | сумма долгов поставщикам на дату выгрузки (кому и сколько должна компания) |

## Как выбрать 3–7 цифр
- Одна главная цифра — результат (выручка, выпуск, остаток денег). Её ставь первой.
- Рядом — то, что её объясняет (новые сделки, конверсия, средний чек).
- Одна-две цифры риска (сделки без движения, просрочки, долги) — у них рост плохой,
  в шаблоне для них `better: "down"`.

## Как считать
- Сравнение: (текущий − прошлый) / прошлый × 100%. Если прошлого значения нет или оно равно
  нулю — сравнение не показывай (`delta_pct: null`).
- Для долей (конверсия, доля просрочек) показывай разницу в процентных пунктах:
  было 40%, стало 45% → «+5 п.п.» (`delta_unit: " п.п."`).
- Периоды сравнивай одинаковой длины: 4 недели с прошлыми 4 неделями, месяц с прошлым месяцем.
- Выгрузка не охватывает период (данные начинаются позже) или нет нужного поля — «нет данных».
  Период в выгрузке есть, но подходящих записей нет — это 0. Не путай одно с другим.
- Делить на ноль нельзя: нет успешных сделок — средний чек «нет данных»; нет закрытых —
  конверсия «нет данных».
- Деньги — с разделителями тысяч и знаком ₽, без копеек, если суммы больше 10 000.

---

# Приложение 4. Шаблон дашборда

Скопируй шаблон целиком и замени только JSON внутри `<script id="puls-data" type="application/json">`.

```html
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src data:; connect-src 'none'; form-action 'none'; base-uri 'none'">
<title>Пульс</title>
<!--
  Pulse dashboard template (labopsai capsule "puls").
  Self-contained: no external fonts, scripts, images or network requests.
  The Content-Security-Policy meta blocks any network load even if data is malformed.
  NEVER put links with keys (Bitrix24 webhook /rest/<id>/<key>/) into the JSON: the page source
  is readable by anyone who gets the file. On screen such a key is masked as a last guard.

  HOW TO FILL: edit ONLY the JSON inside <script id="puls-data">. Do not touch CSS/JS.
  ESCAPING: inside JSON strings write every "<" as \u003c, so text like </script> cannot
  close this block early. The renderer uses textContent only, so no string is ever run as HTML.
  - meta.company, meta.period, meta.built_at, meta.source: plain strings.
  - kpis: 3-7 items. value = ready-to-show string ("1 250 000 ₽", "нет данных").
      delta_pct = number (12.5 / -8) or null when there is nothing to compare with.
      better = "up" if growth is good (revenue), "down" if growth is bad (overdue, debts).
      compare_to = what the delta is against ("прошлой неделе", "плану").
      delta_unit = optional, default "%"; use " п.п." for a change of a share (conversion).
      note = optional short caption.
  - charts: 0-2 items. type "bar" or "line"; points = [{label, value}] with numeric values;
      unit = suffix for tooltips/axis ("₽", "шт", "%").
  - charts: a point with value null is a period with no data: it keeps its label and shows "н/д".
  - tables: 0-2 items. columns = header strings; rows = arrays of strings;
      num_cols = indexes of numeric columns (right-aligned).
      empty_note = optional text shown when rows is empty (default "нет данных").
  - attention: 1-3 strings, only what is visible in the data.
-->
<style>
  :root{
    --bg:#F4F6FA; --card:#FFFFFF; --text:#14171A; --muted:#5B6670; --border:#E2E7EE;
    --grid:#EDF0F4; --accent:#4F6BED; --accent-soft:#E8ECFD;
    --good:#15803D; --good-bg:#E7F6EC; --bad:#B91C1C; --bad-bg:#FDECEC;
    --flat:#5B6670; --flat-bg:#EEF1F5;
  }
  *{box-sizing:border-box}
  html{-webkit-text-size-adjust:100%}
  body{margin:0;background:var(--bg);color:var(--text);
       font:15px/1.5 -apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Arial,sans-serif}
  .wrap{max-width:1100px;margin:0 auto;padding:24px 16px 40px}
  header{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:flex-end;gap:6px 16px}
  .eyebrow{font-size:12px;letter-spacing:.08em;text-transform:uppercase;color:var(--muted);font-weight:600}
  h1{margin:2px 0 0;font-size:26px;line-height:1.2;overflow-wrap:anywhere}
  .period{color:var(--muted);font-size:14px}
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:12px;margin:20px 0}
  .kpi{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:16px;min-width:0}
  .kpi .label{color:var(--muted);font-size:13px;font-weight:500}
  .kpi .value{font-size:28px;font-weight:700;margin:4px 0 6px;line-height:1.15;
              font-variant-numeric:tabular-nums;overflow-wrap:anywhere}
  .kpi .value.empty{font-size:20px;color:var(--muted);font-weight:600}
  .delta{display:inline-flex;align-items:center;gap:4px;font-size:13px;font-weight:600;
         padding:2px 8px;border-radius:999px}
  .delta.good{color:var(--good);background:var(--good-bg)}
  .delta.bad{color:var(--bad);background:var(--bad-bg)}
  .delta.flat{color:var(--flat);background:var(--flat-bg)}
  .kpi .note{color:var(--muted);font-size:12px;margin-top:6px}
  section{background:var(--card);border:1px solid var(--border);border-radius:16px;
          padding:16px;margin:12px 0;min-width:0}
  h2{font-size:17px;margin:0 0 10px}
  .row2{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:12px}
  .row2 section{margin:0}
  .chart{position:relative}
  .chart svg{display:block;max-width:100%;height:220px;overflow:visible}
  .chart .tip{position:absolute;pointer-events:none;background:var(--text);color:#fff;
              font-size:12px;padding:4px 8px;border-radius:6px;white-space:nowrap;
              transform:translate(-50%,-110%);opacity:0;transition:opacity .1s}
  .chart .tip.on{opacity:1}
  .axis{fill:var(--muted);font-size:11px}
  details{margin-top:8px;font-size:13px;color:var(--muted)}
  details summary{cursor:pointer}
  .tscroll{overflow-x:auto;-webkit-overflow-scrolling:touch}
  table{width:100%;border-collapse:collapse;font-size:14px}
  th,td{padding:8px 6px;border-bottom:1px solid var(--border);text-align:left;vertical-align:top}
  th{color:var(--muted);font-weight:600;font-size:13px}
  td.num,th.num{text-align:right;font-variant-numeric:tabular-nums;white-space:nowrap}
  .attention ul{margin:0;padding-left:20px}
  .attention li{margin:4px 0}
  footer{color:var(--muted);font-size:12px;margin-top:20px;line-height:1.6}
  footer b{color:var(--text);font-weight:600}
  @media (max-width:520px){
    h1{font-size:22px}
    .grid{grid-template-columns:1fr 1fr;gap:10px}
    .kpi{padding:12px}
    .kpi .value{font-size:22px}
    .row2{grid-template-columns:1fr}
  }
  @media (max-width:340px){ .grid{grid-template-columns:1fr} }
  @media print{ body{background:#fff} .chart .tip{display:none} }
</style>
</head>
<body>
<div class="wrap" id="app">
  <noscript><p>Чтобы увидеть дашборд, открой файл в обычном браузере (Chrome, Safari, Edge, Firefox).</p></noscript>
</div>

<script id="puls-data" type="application/json">
{
  "meta": {
    "company": "Название компании или отдела",
    "period": "Период: 01.10–27.10.2026",
    "built_at": "27.10.2026 15:00 (UTC+5)",
    "source": "Название источника или файла"
  },
  "kpis": [
    {"label": "Выручка", "value": "1 250 000 ₽", "delta_pct": 12.5, "better": "up",
     "compare_to": "прошлому месяцу", "note": ""}
  ],
  "charts": [
    {"title": "Выручка по неделям", "type": "bar", "unit": "₽",
     "points": [{"label": "Нед 1", "value": 300000}, {"label": "Нед 2", "value": 420000}]}
  ],
  "tables": [
    {"title": "Таблица", "columns": ["Колонка", "Число"], "num_cols": [1],
     "rows": [["Строка", "100"]]}
  ],
  "attention": ["Только то, что видно в данных."]
}
</script>

<script>
(function () {
  "use strict";
  // Last guard only: masks the key of ".../rest/<id>/<key>/..." links on screen.
  // The key would still be in this file's source, so never put it into the JSON at all.
  function safe(v) {
    return String(v).replace(/(\/rest\/\d+\/)[^\/\s?#]+/gi, "$1***");
  }
  var data;
  var app = document.getElementById("app");
  try {
    data = JSON.parse(document.getElementById("puls-data").textContent);
  } catch (e) {
    var err = document.createElement("p");
    err.textContent = safe("Ошибка в данных дашборда: " + String(e.message));
    app.appendChild(err);
    return;
  }

  function el(tag, cls, text) {
    var n = document.createElement(tag);
    if (cls) n.className = cls;
    if (text !== undefined && text !== null) n.textContent = safe(text);
    return n;
  }
  var nf = new Intl.NumberFormat("ru-RU", {maximumFractionDigits: 1});
  function fmt(v, unit) { return nf.format(v) + (unit ? " " + unit : ""); }
  function short(v) {
    var a = Math.abs(v);
    if (a >= 1e9) return nf.format(v / 1e9) + " млрд";
    if (a >= 1e6) return nf.format(v / 1e6) + " млн";
    if (a >= 1e4) return nf.format(v / 1e3) + " тыс";
    return nf.format(v);
  }

  var meta = data.meta || {};
  document.title = safe("Пульс — " + (meta.company || ""));

  // Header
  var head = el("header");
  var left = el("div");
  left.appendChild(el("div", "eyebrow", "Пульс"));
  left.appendChild(el("h1", null, meta.company || ""));
  head.appendChild(left);
  head.appendChild(el("div", "period", meta.period || ""));
  app.appendChild(head);

  // KPI cards
  var grid = el("div", "grid");
  (data.kpis || []).forEach(function (k) {
    var c = el("div", "kpi");
    c.appendChild(el("div", "label", k.label));
    var empty = !k.value || /нет данных/i.test(k.value);
    c.appendChild(el("div", "value" + (empty ? " empty" : ""), k.value || "нет данных"));
    if (typeof k.delta_pct === "number" && isFinite(k.delta_pct)) {
      var d = k.delta_pct, kind, arrow;
      if (Math.abs(d) < 0.05) { kind = "flat"; arrow = "■"; }
      else {
        var goodWhenUp = k.better !== "down";
        kind = (d > 0) === goodWhenUp ? "good" : "bad";
        arrow = d > 0 ? "▲" : "▼";
      }
      var txt = arrow + " " + (d > 0 ? "+" : "") + nf.format(d) + (k.delta_unit || "%") +
                (k.compare_to ? " к " + k.compare_to : "");
      c.appendChild(el("span", "delta " + kind, txt));
    }
    if (k.note) c.appendChild(el("div", "note", k.note));
    grid.appendChild(c);
  });
  app.appendChild(grid);

  // Charts (single series each; bar or line; inline SVG; hover/tap tooltip)
  var SVGNS = "http://www.w3.org/2000/svg";
  function s(tag, attrs) {
    var n = document.createElementNS(SVGNS, tag);
    for (var a in attrs) n.setAttribute(a, attrs[a]);
    return n;
  }
  var drawers = [];
  function chart(cfg) {
    var sec = el("section");
    sec.appendChild(el("h2", null, cfg.title));
    var pts = cfg.points || [];
    function num(p) { return typeof p.value === "number" && isFinite(p.value); }
    if (!pts.some(num)) { sec.appendChild(el("p", "period", "нет данных")); return sec; }
    var box = el("div", "chart");
    var tip = el("div", "tip");
    sec.appendChild(box);
    function draw() {
      box.innerHTML = "";
      var W = Math.max(240, Math.round(box.clientWidth || 600)), H = 220;
      var padL = 52, padR = 8, padT = 12;
      var stepGuess = (W - padL - padR) / pts.length;
      var longest = Math.max.apply(null, pts.map(function (p) { return String(p.label).length; }));
      var twoLines = longest * 6.2 > stepGuess - 4;
      var padB = twoLines ? 40 : 28;
      var svg = s("svg", {viewBox: "0 0 " + W + " " + H, width: W, height: H,
                          role: "img", "aria-label": safe(cfg.title)});
      var vals = pts.filter(num).map(function (p) { return p.value; });
      var max = Math.max(0, Math.max.apply(null, vals));
      var min = Math.min(0, Math.min.apply(null, vals));
      if (max === min) max = min + 1;
      var iw = W - padL - padR, ih = H - padT - padB;
      function y(v) { return padT + ih - (v - min) / (max - min) * ih; }
      for (var g = 0; g <= 4; g++) {
        var gv = min + (max - min) * g / 4, gy = y(gv);
        svg.appendChild(s("line", {x1: padL, x2: W - padR, y1: gy, y2: gy,
                                   stroke: "#EDF0F4", "stroke-width": 1}));
        var t = s("text", {x: padL - 6, y: gy + 4, "text-anchor": "end", "class": "axis"});
        t.textContent = short(gv);
        svg.appendChild(t);
      }
      var step = iw / pts.length;
      function parts(lbl) {
        lbl = String(lbl);
        if (!twoLines) return [lbl];
        var m = lbl.match(/^(.+?)([–\- ])(.+)$/);
        return m ? [m[1] + (m[2] === " " ? "" : m[2]), m[3]] : [lbl];
      }
      var widest = Math.max.apply(null, pts.map(function (p) {
        return Math.max.apply(null, parts(p.label).map(function (x) { return x.length; }));
      })) * 6.2 + 6;
      var every = Math.max(1, Math.ceil(widest / step));
      var linePts = [], lines = [], marks = [], hits = [];
      pts.forEach(function (p, i) {
        var cx = padL + step * i + step / 2;
        if (i % every === 0) {
          var ps = parts(p.label);
          ps.forEach(function (line, li) {
            var lt = s("text", {x: cx, y: H - padB + 16 + li * 13, "text-anchor": "middle",
                                "class": "axis"});
            lt.textContent = safe(line);
            svg.appendChild(lt);
          });
        }
        var tipText = p.label + ": " + (num(p) ? fmt(p.value, cfg.unit) : "нет данных");
        var tipY = num(p) ? y(p.value) : y(0);
        if (!num(p)) {
          var nd = s("text", {x: cx, y: y(0) - 6, "text-anchor": "middle", "class": "axis"});
          nd.textContent = "н/д";
          marks.push(nd);
          if (cfg.type === "line" && linePts.length) { lines.push(linePts); linePts = []; }
        } else if (cfg.type === "line") {
          linePts.push(cx + "," + y(p.value));
          marks.push(s("circle", {cx: cx, cy: y(p.value), r: 4, fill: "#4F6BED",
                                  stroke: "#fff", "stroke-width": 2}));
        } else {
          var bw = Math.max(4, Math.min(48, step - 6));
          var top = y(Math.max(p.value, 0)), h = Math.max(1, Math.abs(y(0) - y(p.value)));
          marks.push(s("rect", {x: cx - bw / 2, y: top, width: bw, height: h, rx: 4,
                                fill: "#4F6BED"}));
        }
        var hit = s("rect", {x: padL + step * i, y: padT, width: step, height: ih,
                             fill: "transparent", tabindex: 0});
        hit.setAttribute("aria-label", safe(tipText));
        function show() {
          tip.textContent = safe(tipText);
          tip.style.left = cx + "px";
          tip.style.top = tipY + "px";
          tip.classList.add("on");
        }
        function hide() { tip.classList.remove("on"); }
        hit.addEventListener("mouseenter", show);
        hit.addEventListener("focus", show);
        hit.addEventListener("touchstart", show, {passive: true});
        hit.addEventListener("mouseleave", hide);
        hit.addEventListener("blur", hide);
        hits.push(hit);
      });
      if (cfg.type === "line") {
        if (linePts.length) lines.push(linePts);
        lines.forEach(function (lp) {
          svg.appendChild(s("polyline", {points: lp.join(" "), fill: "none",
            stroke: "#4F6BED", "stroke-width": 2, "stroke-linejoin": "round"}));
        });
      }
      marks.forEach(function (m) { svg.appendChild(m); });
      hits.forEach(function (h) { svg.appendChild(h); });
      box.appendChild(svg);
      box.appendChild(tip);
    }
    drawers.push(draw);
    // Table view of the same numbers (accessibility, copy-paste)
    var det = el("details");
    det.appendChild(el("summary", null, "Показать цифры таблицей"));
    det.appendChild(table({columns: ["", cfg.unit ? "Значение, " + cfg.unit : "Значение"],
      num_cols: [1], rows: pts.map(function (p) {
        return [p.label, num(p) ? nf.format(p.value) : "нет данных"];
      })}));
    sec.appendChild(det);
    return sec;
  }

  function table(cfg) {
    var wrap = el("div", "tscroll");
    var tb = el("table");
    var nums = cfg.num_cols || [];
    var tr = el("tr");
    (cfg.columns || []).forEach(function (c, i) {
      tr.appendChild(el("th", nums.indexOf(i) >= 0 ? "num" : null, c));
    });
    tb.appendChild(tr);
    if (!(cfg.rows || []).length) {
      var er = el("tr"), td = el("td", null, cfg.empty_note || "нет данных");
      td.colSpan = Math.max(1, (cfg.columns || []).length);
      er.appendChild(td);
      tb.appendChild(er);
    }
    (cfg.rows || []).forEach(function (r) {
      var row = el("tr");
      r.forEach(function (c, i) { row.appendChild(el("td", nums.indexOf(i) >= 0 ? "num" : null, c)); });
      tb.appendChild(row);
    });
    wrap.appendChild(tb);
    return wrap;
  }

  var charts = data.charts || [];
  if (charts.length) {
    var row = el("div", charts.length > 1 ? "row2" : null);
    charts.forEach(function (c) { row.appendChild(chart(c)); });
    app.appendChild(row);
  }
  (data.tables || []).forEach(function (t) {
    var sec = el("section");
    sec.appendChild(el("h2", null, t.title));
    sec.appendChild(table(t));
    app.appendChild(sec);
  });
  if ((data.attention || []).length) {
    var at = el("section", "attention");
    at.appendChild(el("h2", null, "На что обратить внимание"));
    var ul = el("ul");
    data.attention.forEach(function (a) { ul.appendChild(el("li", null, a)); });
    at.appendChild(ul);
    app.appendChild(at);
  }
  drawers.forEach(function (d) { d(); });
  var rt;
  window.addEventListener("resize", function () {
    clearTimeout(rt);
    rt = setTimeout(function () { drawers.forEach(function (d) { d(); }); }, 150);
  });
  var f = el("footer");
  f.appendChild(document.createTextNode(safe("Собрано: " + (meta.built_at || "") +
    " · Источник: " + (meta.source || "") + " · Чтобы обновить цифры, напиши ИИ: ")));
  f.appendChild(el("b", null, "«обнови пульс»"));
  app.appendChild(f);
})();
</script>
</body>
</html>
```
