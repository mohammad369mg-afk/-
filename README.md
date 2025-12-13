import os
import random
import asyncio
from datetime import datetime, timedelta
from telegram import Update, ChatPermissions, InlineKeyboardButton, InlineKeyboardMarkup, InputMediaPhoto
from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, ContextTypes, filters, CallbackQueryHandler

TOKEN = ""8444486443:AAFKEchR-NVji8L1-XL1UCqYPMyC3VRV3NQ""
if not TOKEN:
    raise ValueError("TELEGRAM_BOT_TOKEN environment variable is required")

MAX_WARN = 3
warns = {}
points = {}
profiles = {}
mute_timers = {}
guess_games = {}


def ensure_profile(user_id: int):
    if user_id not in profiles:
        profiles[user_id] = {
            "bio": "",
            "joined": datetime.utcnow().isoformat(),
            "medals": []
        }


async def is_admin(update: Update, user_id: int) -> bool:
    try:
        admins = await update.effective_chat.get_administrators()
        return user_id in [a.user.id for a in admins]
    except Exception:
        return False


def get_target_id(update, context):
    if update.message.reply_to_message:
        return update.message.reply_to_message.from_user.id
    if context.args:
        arg = context.args[0]
        if arg.isdigit():
            return int(arg)
    return None


# /start با منوی شیشه‌ای
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    ensure_profile(update.effective_user.id)
    keyboard = [
        [InlineKeyboardButton("📘 ربات چه قابلیت دارد؟", callback_data="menu_page1")]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_photo(
        photo="https://i.imgur.com/SR8jANZ.jpeg",
        caption="سلام، خوش اومدی 👋\nبرای دیدن امکانات ربات روی دکمه زیر بزن:",
        reply_markup=reply_markup
    )


# منوی صفحه 1 - مدیریت
async def menu_page1(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    text = (
        "🛠 *قابلیت‌های مدیریتی:*\n"
        "• /warn — اخطار دادن\n"
        "• /mute — سکوت\n"
        "• /unmute — لغو سکوت\n"
        "• /ban — بن\n"
        "• /unban — آن‌بن\n"
        "• حذف اتومات بعد از ۳ اخطار\n"
        "\nبرای ادامه دکمه‌های زیر را بزنید 👇"
    )
    keyboard = [
        [InlineKeyboardButton("🎉 صفحه سرگرمی", callback_data="menu_page2")],
        [InlineKeyboardButton("📊 امتیاز و رتبه", callback_data="menu_page3")],
        [InlineKeyboardButton("🔙 برگشت", callback_data="back_start")]
    ]
    await query.edit_message_media(
        media=InputMediaPhoto(media="https://i.imgur.com/nLYYvLD.jpeg", caption=text, parse_mode="Markdown"),
        reply_markup=InlineKeyboardMarkup(keyboard)
    )


# منوی صفحه 2 - سرگرمی
async def menu_page2(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    text = (
        "🎉 *بخش سرگرمی:*\n"
        "• /joke — ارسال جوک\n"
        "• /quote — جمله انگیزشی\n"
        "• /roll — تاس\n"
        "• /coin — شیر و خط\n"
        "• /hug — آغوش\n"
        "• /guess — بازی حدس عدد\n"
        "\nدنبال چی هستی؟ 😎"
    )
    keyboard = [
        [InlineKeyboardButton("📘 مدیریت", callback_data="menu_page1")],
        [InlineKeyboardButton("📊 امتیازها", callback_data="menu_page3")],
        [InlineKeyboardButton("🔙 برگشت", callback_data="back_start")]
    ]
    await query.edit_message_media(
        media=InputMediaPhoto(media="https://i.imgur.com/O2H0aww.jpeg", caption=text, parse_mode="Markdown"),
        reply_markup=InlineKeyboardMarkup(keyboard)
    )


# منوی صفحه 3 - امتیاز
async def menu_page3(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    text = (
        "📊 *بخش امتیاز و رتبه:*\n"
        "• /points — دیدن امتیاز\n"
        "• /leaderboard — جدول رتبه‌بندی\n"
        "• /profile — پروفایل شما\n"
        "• /setbio — تنظیم بیو\n"
        "• امتیاز دادن اتومات با فعالیت\n"
        "\nاین بخش رو خیلیا دوست دارن 😄"
    )
    keyboard = [
        [InlineKeyboardButton("📘 مدیریت", callback_data="menu_page1")],
        [InlineKeyboardButton("🎉 سرگرمی", callback_data="menu_page2")],
        [InlineKeyboardButton("🔙 برگشت", callback_data="back_start")]
    ]
    await query.edit_message_media(
        media=InputMediaPhoto(media="https://i.imgur.com/nf8EVbV.jpeg", caption=text, parse_mode="Markdown"),
        reply_markup=InlineKeyboardMarkup(keyboard)
    )


# برگشت به استارت
async def back_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    keyboard = [[InlineKeyboardButton("📘 ربات چه قابلیت دارد؟", callback_data="menu_page1")]]
    await query.edit_message_media(
        media=InputMediaPhoto(media="https://i.imgur.com/SR8jANZ.jpeg", caption="سلام دوباره 👋\nاین هم منوی اصلی:"),
        reply_markup=InlineKeyboardMarkup(keyboard)
    )


# /help
async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    help_text = (
        "📚 *راهنمای کامل دستورات*\n\n"
        "🔧 *مدیریت:*\n"
        "/warn — اخطار\n/mute [ثانیه] — سکوت\n/unmute — لغو سکوت\n/ban — بن\n/unban — آن‌بن\n\n"
        "📊 *امتیاز:*\n"
        "/points — امتیاز شما\n/leaderboard — رتبه‌بندی\n/profile — پروفایل\n/setbio — تنظیم بیو\n\n"
        "🎮 *سرگرمی:*\n"
        "/roll — تاس\n/coin — شیر خط\n/hug — آغوش\n/joke — جوک\n/quote — جمله انگیزشی\n/guess — بازی حدس عدد"
    )
    if update.message.chat.type != "private":
        try:
            await update.effective_user.send_message(help_text, parse_mode="Markdown")
            await update.message.reply_text("راهنما به پیوی شما ارسال شد ✅")
        except Exception:
            await update.message.reply_text(help_text, parse_mode="Markdown")
    else:
        await update.message.reply_text(help_text, parse_mode="Markdown")


# /warn
async def warn(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not await is_admin(update, update.effective_user.id):
        return await update.message.reply_text("⛔ فقط ادمین‌ها می‌تونن اخطار بدن.")
    target_id = get_target_id(update, context)
    if not target_id:
        return await update.message.reply_text("ریپلای کن یا آیدی بده.")
    chat_id = update.effective_chat.id
    warns.setdefault(chat_id, {})
    warns[chat_id][target_id] = warns[chat_id].get(target_id, 0) + 1
    count = warns[chat_id][target_id]
    if count >= MAX_WARN:
        try:
            await update.effective_chat.ban_member(target_id)
            await update.message.reply_text(f"🚫 کاربر بن شد (بعد از {MAX_WARN} اخطار).")
        except Exception:
            await update.message.reply_text("⛔ دسترسی کافی ندارم.")
        warns[chat_id][target_id] = 0
    else:
        remaining = MAX_WARN - count
        await update.message.reply_text(f"⚠️ اخطار ثبت شد — {count}/{MAX_WARN}. بعد از {remaining} اخطار دیگر، بن می‌شود.")


# /mute
async def mute(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not await is_admin(update, update.effective_user.id):
        return await update.message.reply_text("⛔ فقط ادمین‌ها می‌تونن میوت کنند.")
    target_id = get_target_id(update, context)
    if not target_id:
        return await update.message.reply_text("ریپلای کن یا آیدی بده.")
    duration = None
    for arg in context.args or []:
        try:
            duration = int(arg)
            break
        except ValueError:
            continue
    perms = ChatPermissions(can_send_messages=False)
    try:
        await update.effective_chat.restrict_member(target_id, perms)
        msg = "🔇 کاربر میوت شد"
        if duration:
            msg += f" به مدت {duration} ثانیه"
            mute_timers[(update.effective_chat.id, target_id)] = datetime.utcnow() + timedelta(seconds=duration)
        await update.message.reply_text(msg)
        if duration:
            await asyncio.sleep(duration)
            key = (update.effective_chat.id, target_id)
            if mute_timers.get(key) and mute_timers[key] <= datetime.utcnow():
                perms_un = ChatPermissions(can_send_messages=True, can_send_polls=True, can_add_web_page_previews=True)
                try:
                    await update.effective_chat.restrict_member(target_id, perms_un)
                    await update.message.reply_text("🔊 سکوت به پایان رسید.")
                    mute_timers.pop(key, None)
                except Exception:
                    pass
    except Exception:
        await update.message.reply_text("⛔ ربات دسترسی کافی ندارد.")


# /unmute
async def unmute(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not await is_admin(update, update.effective_user.id):
        return await update.message.reply_text("⛔ فقط ادمین‌ها می‌تونن لغو سکوت کنند.")
    target_id = get_target_id(update, context)
    if not target_id:
        return await update.message.reply_text("ریپلای کن یا آیدی بده.")
    perms = ChatPermissions(can_send_messages=True, can_send_polls=True, can_add_web_page_previews=True)
    try:
        await update.effective_chat.restrict_member(target_id, perms)
        await update.message.reply_text("🔊 کاربر از سکوت خارج شد.")
        mute_timers.pop((update.effective_chat.id, target_id), None)
    except Exception:
        await update.message.reply_text("⛔ ربات دسترسی کافی ندارد.")


# /ban
async def ban(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not await is_admin(update, update.effective_user.id):
        return await update.message.reply_text("⛔ فقط ادمین‌ها می‌تونن بن کنند.")
    target_id = get_target_id(update, context)
    if not target_id:
        return await update.message.reply_text("ریپلای کن یا آیدی بده.")
    try:
        await update.effective_chat.ban_member(target_id)
        await update.message.reply_text("🚫 کاربر بن شد.")
    except Exception:
        await update.message.reply_text("⛔ ربات دسترسی کافی ندارد.")


# /unban
async def unban(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not await is_admin(update, update.effective_user.id):
        return await update.message.reply_text("⛔ فقط ادمین‌ها می‌تونن آن‌بن کنند.")
    target_id = get_target_id(update, context)
    if not target_id:
        return await update.message.reply_text("ریپلای کن یا آیدی بده.")
    try:
        await update.effective_chat.unban_member(target_id)
        await update.message.reply_text("✔ کاربر آزاد شد.")
    except Exception:
        await update.message.reply_text("⛔ ربات دسترسی کافی ندارد.")


# /profile
async def profile(update: Update, context: ContextTypes.DEFAULT_TYPE):
    uid = update.effective_user.id
    ensure_profile(uid)
    p = profiles[uid]
    chat_id = update.effective_chat.id
    pts = points.get(chat_id, {}).get(uid, 0)
    text = (
        f"👤 *پروفایل شما*\n\n"
        f"🆔 آیدی: `{uid}`\n"
        f"📝 بیو: {p['bio'] or '-'}\n"
        f"📅 عضو از: {p['joined'][:10]}\n"
        f"💎 امتیاز: {pts}\n"
        f"🏅 مدال‌ها: {', '.join(p['medals']) or '-'}"
    )
    await update.message.reply_text(text, parse_mode="Markdown")


# /setbio
async def setbio(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not context.args:
        return await update.message.reply_text("استفاده: /setbio متن بیو شما")
    uid = update.effective_user.id
    ensure_profile(uid)
    profiles[uid]["bio"] = " ".join(context.args)
    await update.message.reply_text("✔ بیو بروزرسانی شد.")


# /points
async def show_points(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    user_id = update.effective_user.id
    pts = points.get(chat_id, {}).get(user_id, 0)
    await update.message.reply_text(f"💎 امتیاز شما: {pts}")


# /leaderboard
async def leaderboard(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    chat_points = points.get(chat_id, {})
    if not chat_points:
        return await update.message.reply_text("هنوز امتیازی ثبت نشده.")
    sorted_users = sorted(chat_points.items(), key=lambda x: x[1], reverse=True)[:5]
    text = "🏆 *رتبه‌بندی برتر:*\n"
    for i, (uid, pts) in enumerate(sorted_users, 1):
        text += f"{i}. کاربر `{uid}` — {pts}💎\n"
    await update.message.reply_text(text, parse_mode="Markdown")


# /roll
async def roll(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(f"🎲 نتیجه: {random.randint(1, 6)}")


# /coin
async def coin(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(f"🪙 نتیجه: {random.choice(['شیر', 'خط'])}")


# /hug
async def hug(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not context.args:
        return await update.message.reply_text("استفاده: /hug @username")
    await update.message.reply_text(f"🤗 {update.effective_user.first_name} به {context.args[0]} آغوش فرستاد!")


# /joke
async def joke(update: Update, context: ContextTypes.DEFAULT_TYPE):
    jokes = [
        "چرا گربه‌ها همیشه برنده می‌شوند؟ چون همیشه ۹ جان دارند!",
        "یک برنامه‌نویس وارد بار شد و گفت: یه قهوه لطفاً... اوه صبر کن، یه باگ پیدا کردم!",
        "چرا کامپیوتر سرما خورد؟ چون ویندوز رو باز گذاشته بود!",
        "برنامه‌نویس: ۹۹ باگ در کد... یکیش رو درست کردم... ۱۲۷ باگ در کد!",
        "چرا مرغ از خیابون رد شد؟ چون می‌خواست به اون طرف بره! 🐔",
    ]
    await update.message.reply_text(f"😂 {random.choice(jokes)}")


# /quote
async def quote(update: Update, context: ContextTypes.DEFAULT_TYPE):
    quotes = [
        "موفقیت = تلاش مداوم 💪",
        "هر روز یه فرصت جدیده 🌟",
        "باور کن، می‌تونی!",
        "شکست، شروع موفقیت است 🚀",
        "امروز بهترین روز زندگیته ✨",
    ]
    await update.message.reply_text(random.choice(quotes))


# /guess - بازی حدس عدد
async def guess_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    if chat_id in guess_games:
        return await update.message.reply_text("یک بازی در حال اجراست! عددی بین 1 تا 100 حدس بزن.")
    number = random.randint(1, 100)
    guess_games[chat_id] = {"number": number, "by": update.effective_user.id}
    await update.message.reply_text("🎮 بازی حدس عدد شروع شد!\nیک عدد بین 1 تا 100 انتخاب کردم. حدس بزن!")


# پیام‌های عادی
async def message_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not update.message or not update.message.text:
        return

    chat_id = update.effective_chat.id
    user_id = update.effective_user.id
    text = update.message.text

    points.setdefault(chat_id, {})
    points[chat_id][user_id] = points[chat_id].get(user_id, 0) + 1

    if chat_id in guess_games:
        try:
            guess = int(text)
            target = guess_games[chat_id]["number"]
            if guess == target:
                await update.message.reply_text(f"🎉 آفرین! عدد {target} بود! برنده شدی!")
                points[chat_id][user_id] = points[chat_id].get(user_id, 0) + 10
                del guess_games[chat_id]
            elif guess < target:
                await update.message.reply_text("📈 بیشتر!")
            else:
                await update.message.reply_text("📉 کمتر!")
        except ValueError:
            pass

    triggers = {
        "سلام": "سلام رفیق 👋",
        "خسته": "آرام باش 😌 یه استراحت بده به خودت",
        "ممنون": "خواهش می‌کنم 🙏",
    }
    for key, reply in triggers.items():
        if key in text.lower():
            await update.message.reply_text(reply)
            break


def main():
    app = ApplicationBuilder().token(TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("help", help_command))
    app.add_handler(CommandHandler("warn", warn))
    app.add_handler(CommandHandler("mute", mute))
    app.add_handler(CommandHandler("unmute", unmute))
    app.add_handler(CommandHandler("ban", ban))
    app.add_handler(CommandHandler("unban", unban))
    app.add_handler(CommandHandler("profile", profile))
    app.add_handler(CommandHandler("setbio", setbio))
    app.add_handler(CommandHandler("points", show_points))
    app.add_handler(CommandHandler("leaderboard", leaderboard))
    app.add_handler(CommandHandler("roll", roll))
    app.add_handler(CommandHandler("coin", coin))
    app.add_handler(CommandHandler("hug", hug))
    app.add_handler(CommandHandler("joke", joke))
    app.add_handler(CommandHandler("quote", quote))
    app.add_handler(CommandHandler("guess", guess_start))

    app.add_handler(CallbackQueryHandler(menu_page1, pattern="menu_page1"))
    app.add_handler(CallbackQueryHandler(menu_page2, pattern="menu_page2"))
    app.add_handler(CallbackQueryHandler(menu_page3, pattern="menu_page3"))
    app.add_handler(CallbackQueryHandler(back_start, pattern="back_start"))

    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, message_handler))

    print("🔥 BOT IS RUNNING...")
    app.run_polling()


if __name__ == "__main__":
    main()
