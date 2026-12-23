[English](README.md) | **Українська**

[![CI](https://github.com/ZavarOvek/tg-corpus/actions/workflows/ci.yml/badge.svg)](https://github.com/ZavarOvek/tg-corpus/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

# tg-corpus — Telegram-канал → чистий текстовий корпус

Інструмент командного рядка, що збирає з публічного Telegram-каналу очищений
текстовий корпус без дублів для лінгвістичних досліджень.

## Архітектура

Дві окремі стадії:

1. **fetch** (мережа) через Telethon вивантажує сирі
   повідомлення у JSONL, зберігаючи метадані (id, дата, перегляди, поширення,
   позначка репосту).
2. **clean** (офлайн) фільтрує, очищує текст, прибирає дублі й експортує.
   Його можна запускати знову з іншими налаштуваннями, не скачуючи канал
   повторно.

## Можливості

- Очищення: емодзі й піктограми, URL-адреси, @згадки, символи нульової
  ширини, нормалізація пробілів (хештеги за замовчуванням
  лишаються)
- Видалення підпису (`--strip-signature`): багато каналів завершують кожен
  пост однаковим рядком («Підписуйтесь», авторський підпис), і він спотворює
  частоти слів. Рядок визначається із самих повідомлень каналу; канали без
  такого підпису лишаються як є
- Фільтрація: порожні/службові повідомлення, репости (опційно), мінімальна
  кількість слів
- Дедуплікація: без урахування регістру й пунктуації, лишає перше
  (хронологічно найраніше) входження
- Хронологічний порядок відновлюється з порядку Telegram API (від новіших
  до старіших)
- Експорт у JSONL (повні метадані), CSV (сумісний з Excel) та звичайний
  текст по одному повідомленню на рядок, який читає
  [ua-freq-dict](https://github.com/ZavarOvek/ua-freq-dict)
- Статистика відсіяного з причинами

## Встановлення

```bash
pip install .
```

## Використання

**1. Отримай API-ключі** на https://my.telegram.org, збережи їх у файл
`.env` у теці проєкту (він у `.gitignore`, ніколи не коміть його):

```
TG_API_ID=12345
TG_API_HASH=abcdef...
```

```bash
tg-corpus fetch @якийсь_канал -o raw.jsonl --limit 5000
```

`.env` завантажується автоматично з поточної теки, а якщо там його немає, то з
найближчої теки вище. Звичайні змінні оточення теж працюють, наприклад у CI.

При першому запуску Telethon спитає номер телефону й код входу, потім
збереже локальний файл `.session` (теж у `.gitignore`, не коміть і його).

**2. Побудуй корпус (офлайн, можна повторювати):**

```bash
tg-corpus clean raw.jsonl -o corpus/ --min-words 3 --drop-forwards --strip-signature
```

Без ключів можна спробувати на зразку з репозиторію:

```bash
tg-corpus clean examples/raw_sample.jsonl -o /tmp/demo --strip-signature
```

```
detected sign-off, stripped: 'Підписуйтесь на «Мовну лабораторію».'
total: 8  kept: 5
dropped: no_text=1, too_short=1, duplicate=1
written: /tmp/demo/corpus.jsonl
written: /tmp/demo/corpus.csv
written: /tmp/demo/corpus.txt
```

![Вивід tg-corpus clean](docs/screenshot.png)

## Як бібліотека

```python
from tgcorpus import run_pipeline
from tgcorpus.io import read_jsonl

raw = sorted(read_jsonl("raw.jsonl"), key=lambda r: r["date"])  # найстаріші спершу
result = run_pipeline(raw, min_words=3, drop_forwards=True)
print(result.stats)  # Counter із причинами відсіву
texts = [r["text"] for r in result.records]
```

## Обмеження та плани розвитку

Дедуплікація точна (після нормалізації); детекція близьких дублів
(edit-distance / shingles) у планах. Підпис шукається як точний
повтор рядка, тож якщо канал щоразу формулює його інакше, він лишиться в тексті. Підписи до медіа збираються, самі медіафайли ні. Поважай
умови використання Telegram і збирай дані лише з публічних каналів, з якими
тобі дозволено працювати.

## Тестування

Увесь пайплайн очищення покритий тестами на синтетичних даних, для яких
не потрібні мережа й ключі:

```bash
pip install -e '.[dev]'
pytest
ruff check .
```

## Ліцензія

MIT
