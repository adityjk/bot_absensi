# bot_absensi

Same Telegram attendance bot as `bot-absensi`, kept as a second copy (`bot.py` and `absensi/bot.py`). The two repos diverged by accident; this one is the duplicate.

Kept for reference only. If you continue the idea, continue it in one place and delete the other — two copies of a bot with a group chat id means two different sources of truth.

## Run it

Same dependencies as `bot-absensi`: `python-telegram-bot` plus a bot token in the environment.

## Known limits

- Duplicate of `bot-absensi`; no docs, no tests, attendance kept in memory.
- `data_karyawan.json` is the only data file, so history starts fresh on every clone.

## License

Not declared.
