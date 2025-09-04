import os
import asyncio
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command
import sqlite3

# Берём токен из переменных окружения (Render)
API_TOKEN = os.getenv("8355676242:AAEOrxYW59cRfzeqNHlKnNfR32RHiAjSrcg")

bot = Bot(token=API_TOKEN)
dp = Dispatcher()

# Создаем базу для рангов
conn = sqlite3.connect("ranks.db")
cursor = conn.cursor()
cursor.execute("""
CREATE TABLE IF NOT EXISTS ranks (
    user_id INTEGER PRIMARY KEY,
    username TEXT,
    rank TEXT
)
""")
conn.commit()


def set_rank(user_id, username, rank):
    cursor.execute("REPLACE INTO ranks (user_id, username, rank) VALUES (?, ?, ?)", (user_id, username, rank))
    conn.commit()


def get_rank(user_id):
    cursor.execute("SELECT rank FROM ranks WHERE user_id = ?", (user_id,))
    row = cursor.fetchone()
    return row[0] if row else None


# Установить ранг
@dp.message(Command("setrank"))
async def cmd_setrank(message: types.Message):
    if not message.chat.type.endswith("group"):
        return await message.reply("Эта команда работает только в группе.")

    # ⚠️ Замени на свой Telegram ID (узнать у @userinfobot)
    if message.from_user.id not in [7306900698]:
        return await message.reply("У тебя нет прав для выдачи рангов.")

    args = message.text.split(maxsplit=2)
    if len(args) < 3:
        return await message.reply("Использование: /setrank @username Ранг")

    username = args[1].lstrip("@")
    rank = args[2]

    set_rank(message.from_user.id, username, rank)
    await message.reply(f"✅ Ранг @{username} установлен: {rank}")


# Посмотреть свой ранг
@dp.message(Command("myrank"))
async def cmd_myrank(message: types.Message):
    rank = get_rank(message.from_user.id)
    if rank:
        await message.reply(f"📌 Твой ранг: {rank}")
    else:
        await message.reply("❌ У тебя пока нет ранга.")


# Посмотреть ранг другого
@dp.message(Command("rank"))
async def cmd_rank(message: types.Message):
    args = message.text.split(maxsplit=1)
    if len(args) < 2:
        return await message.reply("Использование: /rank @username")

    username = args[1].lstrip("@")
    cursor.execute("SELECT rank FROM ranks WHERE username = ?", (username,))
    row = cursor.fetchone()

    if row:
        await message.reply(f"📌 Ранг @{username}: {row[0]}")
    else:
        await message.reply(f"❌ У @{username} нет ранга.")


async def main():
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())

