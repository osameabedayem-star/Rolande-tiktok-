“””
بوت تيليجرام لتنزيل فيديوهات تيك توك بدون علامة مائية
تثبيت: pip install python-telegram-bot yt-dlp
“””

import logging
import os
import yt_dlp
from telegram import Update
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ContextTypes

# ضع توكن البوت هنا أو في متغير بيئة

BOT_TOKEN = os.environ.get(“BOT_TOKEN”, “ضع_توكنك_هنا”)

logging.basicConfig(
format=”%(asctime)s - %(name)s - %(levelname)s - %(message)s”,
level=logging.INFO
)
logger = logging.getLogger(**name**)

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
await update.message.reply_text(
“👋 أهلاً! أنا بوت تنزيل تيك توك\n\n”
“📌 أرسل لي رابط أي فيديو تيك توك\n”
“⬇️ وسأرسله لك بدون علامة مائية وبأعلى جودة!\n\n”
“مثال:\nhttps://www.tiktok.com/@user/video/123456”
)

async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
await update.message.reply_text(
“📖 طريقة الاستخدام:\n\n”
“1️⃣ افتح تيك توك\n”
“2️⃣ اضغط على مشاركة الفيديو\n”
“3️⃣ انسخ الرابط\n”
“4️⃣ أرسله هنا\n\n”
“✅ سيصلك الفيديو بدون علامة مائية!”
)

def is_tiktok_url(url: str) -> bool:
return any(domain in url for domain in [
“tiktok.com”, “vm.tiktok.com”, “vt.tiktok.com”
])

async def download_tiktok(update: Update, context: ContextTypes.DEFAULT_TYPE):
url = update.message.text.strip()

```
if not is_tiktok_url(url):
    await update.message.reply_text(
        "❌ هذا الرابط غير صحيح!\n"
        "أرسل رابط تيك توك فقط مثل:\n"
        "https://www.tiktok.com/@user/video/..."
    )
    return

msg = await update.message.reply_text("⏳ جاري التنزيل، انتظر لحظة...")

output_path = f"tiktok_{update.message.message_id}.mp4"

ydl_opts = {
    "outtmpl": output_path,
    "format": "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best",
    "merge_output_format": "mp4",
    # إزالة العلامة المائية عبر واجهة API الداخلية
    "extractor_args": {
        "tiktok": {
            "api_hostname": "api22-normal-c-useast2a.tiktokv.com",
        }
    },
    "http_headers": {
        "User-Agent": (
            "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
            "AppleWebKit/537.36 (KHTML, like Gecko) "
            "Chrome/120.0.0.0 Safari/537.36"
        ),
    },
    "quiet": True,
    "no_warnings": True,
}

try:
    with yt_dlp.YoutubeDL(ydl_opts) as ydl:
        info = ydl.extract_info(url, download=True)
        title = info.get("title", "فيديو تيك توك")

    await msg.edit_text("📤 جاري الإرسال...")

    with open(output_path, "rb") as video_file:
        await update.message.reply_video(
            video=video_file,
            caption=f"✅ {title}\n\n🤖 @YourBotUsername",
            supports_streaming=True,
        )

    await msg.delete()

except yt_dlp.utils.DownloadError as e:
    logger.error(f"Download error: {e}")
    await msg.edit_text(
        "❌ فشل التنزيل!\n"
        "تأكد أن الرابط صحيح وأن الفيديو عام (غير خاص)"
    )
except Exception as e:
    logger.error(f"Unexpected error: {e}")
    await msg.edit_text("⚠️ حدث خطأ غير متوقع، حاول مرة أخرى")
finally:
    if os.path.exists(output_path):
        os.remove(output_path)
```

def main():
app = Application.builder().token(BOT_TOKEN).build()

```
app.add_handler(CommandHandler("start", start))
app.add_handler(CommandHandler("help", help_command))
app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, download_tiktok))

logger.info("✅ البوت يعمل...")
app.run_polling(allowed_updates=Update.ALL_TYPES)
```

if **name** == “**main**”:
main()