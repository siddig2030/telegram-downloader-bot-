# telegram-downloader-bot-
يقوم البوت بحميل الفيديوهات من المواقع عن طريق ارسال الرابط 
import os
import asyncio
import logging
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, MessageHandler, CallbackQueryHandler, filters, ContextTypes
from telegram.error import BadRequest
import yt_dlp

logging.basicConfig(format='%(asctime)s - %(name)s - %(levelname)s - %(message)s', level=logging.INFO)
logger = logging.getLogger(__name__)

# ⚠️ إعدادات البوت (قم بتعديلها)
BOT_TOKEN = "PUT_YOUR_BOT_TOKEN_HERE"
CHANNEL_ID = "@YourChannelUsername"  # ضع معرف قناتك هنا (مثال: @MyTechChannel أو -1001234567890)

os.makedirs('downloads', exist_ok=True)

# --- 1. التحقق من الاشتراك الإجباري ---
async def is_subscribed(user_id, context: ContextTypes.DEFAULT_TYPE):
    try:
        member = await context.bot.get_chat_member(chat_id=CHANNEL_ID, user_id=user_id)
        return member.status in ['member', 'administrator', 'creator']
    except BadRequest:
        # إذا لم يكن البوت مشرفاً في القناة، نعتبر المستخدم مشتركاً لتجنب الأخطاء
        return True

async def check_subscription(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not await is_subscribed(update.effective_user.id, context):
        keyboard = [
            [InlineKeyboardButton("📢 اشترك في القناة", url=f"https://t.me/{CHANNEL_ID.replace('@', '')}")],
            [InlineKeyboardButton("✅ لقد اشتركت، تحقق", callback_data="check_sub")]
        ]
        reply_markup = InlineKeyboardMarkup(keyboard)
        await update.message.reply_text(
            "⚠️ عذراً، يجب عليك الاشتراك في قناتنا أولاً لاستخدام البوت.\n"
            "بعد الاشتراك، اضغط على زر 'تحقق'.",
            reply_markup=reply_markup
        )
        return False
    return True

# --- 2. دالة شريط التقدم ---
def progress_hook(d, context, chat_id, message_id):
    if d['status'] == 'downloading':
        percent = d['_percent_str'].strip()
        speed = d['_speed_str'].strip()
        text = f"⏳ جاري التحميل...\n📊 التقدم: {percent}\n🚀 السرعة: {speed}"
        
        # تحديث الرسالة بشكل غير متزامن
        try:
            loop = asyncio.new_event_loop()
            asyncio.set_event_loop(loop)
            loop.run_until_complete(
                context.bot.edit_message_text(chat_id=chat_id, message_id=message_id, text=text)
            )
        except Exception:
            pass # تجاهل أخطاء التحديث السريع

# --- 3. جلب المعلومات ---
def get_media_info(url):
    with yt_dlp.YoutubeDL({'quiet': True, 'no_warnings': True, 'noplaylist': True}) as ydl:
        return ydl.extract_info(url, download=False)

# --- 4. التحميل الفعلي مع شريط التقدم ---
def download_media(url, media_type, context, chat_id, message_id):
    if media_type == 'audio':
        ydl_opts = {
            'outtmpl': 'downloads/%(id)s.%(ext)s',
            'format': 'bestaudio/best',
            'postprocessors': [{'key': 'FFmpegExtractAudio', 'preferredcodec': 'mp3', 'preferredquality': '192'}],
            'noplaylist': True, 'quiet': True,
            'progress_hooks': [lambda d: progress_hook(d, context, chat_id, message_id)]
        }
    else:
        ydl_opts = {
            'outtmpl': 'downloads/%(id)s.%(ext)s',
            'format': 'bestvideo[height<=720][ext=mp4]+bestaudio[ext=m4a]/best[height<=720][ext=mp4]/best',
            'merge_output_format': 'mp4',
            'noplaylist': True, 'quiet': True,
            'progress_hooks': [lambda d: progress_hook(d, context, chat_id, message_id)]
        }
    
    with yt_dlp.YoutubeDL(ydl_opts) as ydl:
        info = ydl.extract_info(url, download=True)
        filename = ydl.prepare_filename(info)
        if media_type == 'audio':
            filename = filename.rsplit('.', 1)[0] + '.mp3'
        return filename

# --- معالجة الرسائل ---
async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not await check_subscription(update, context):
        return

    url = update.message.text.strip()
    if not url.startswith('http'):
        await update.message.reply_text("⚠️ الرجاء إرسال رابط صحيح.")
        return

    # رسالة الانتظار الأولية
    status_msg = await update.message.reply_text("⏳ جاري جلب معلومات الفيديو...")

    try:
        loop = asyncio.get_running_loop()
        info = await loop.run_in_executor(None, get_media_info, url)
        
        title = info.get('title', 'فيديو')[:50]
        duration = info.get('duration', 0)
        context.user_data['current_url'] = url

        keyboard = [
            [InlineKeyboardButton("🎥 تحميل فيديو (MP4)", callback_data='dl_video')],
            [InlineKeyboardButton("🎵 تحميل صوت (MP3)", callback_data='dl_audio')]
        ]
        
        await status_msg.edit_text(
            f"📌 *العنوان:* {title}\n⏱ *المدة:* {duration // 60}:{duration % 60:02d} دقيقة\n\nاختر الصيغة:",
            reply_markup=InlineKeyboardMarkup(keyboard),
            parse_mode='Markdown'
        )
    except Exception as e:
        logger.error(f"Error: {e}")
        await status_msg.edit_text("❌ حدث خطأ. تأكد من صحة الرابط.")

# --- معالجة الأزرار ---
async def button_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    if query.data == "check_sub":
        if await is_subscribed(query.from_user.id, context):
            await query.edit_message_text("✅ شكراً لاشتراكك! يمكنك الآن إرسال الروابط.")
            context.user_data.pop('current_url', None) # مسح الرابط القديم إن وجد
        else:
            await query.edit_message_text("❌ لم يتم رصد اشتراكك بعد. تأكد من الضغط على 'Join' في القناة ثم حاول مجدداً.")
        return

    url = context.user_data.get('current_url')
    if not url:
        await query.edit_message_text("⚠️ انتهت صلاحية الجلسة. أرسل الرابط مجدداً.")
        return

    media_type = 'video' if query.data == 'dl_video' else 'audio'
    await query.edit_message_text(f"⏳ جاري تحميل { 'الفيديو 🎥' if media_type == 'video' else 'الصوت 🎵' }...\n📊 التقدم: 0%")

    try:
        loop = asyncio.get_running_loop()
        filename = await loop.run_in_executor(
            None, 
            download_media, 
            url, 
            media_type, 
            context, 
            query.message.chat_id, 
            query.message.message_id
        )

        file_size_mb = os.path.getsize(filename) / (1024 * 1024)
        if file_size_mb > 48:
            await query.message.reply_text("⚠️ حجم الملف يتجاوز 50 ميجا (حد تيليجرام).")
            os.remove(filename)
            return

        # إرسال الملف
        with open(filename, 'rb') as file:
            if media_type == 'audio':
                await query.message.reply_audio(audio=file, caption="✅ تم تحميل الصوت بنجاح! 🎵")
            else:
                await query.message.reply_video(video=file, caption="✅ تم تحميل الفيديو بنجاح! 🎬")

        os.remove(filename)
        await query.message.delete() # حذف رسالة "جاري التحميل"

    except Exception as e:
        logger.error(f"Download Error: {e}")
        await query.edit_message_text("❌ حدث خطأ أثناء التحميل.")

# --- التشغيل ---
def main():
    if BOT_TOKEN == "PUT_YOUR_BOT_TOKEN_HERE":
        print("⚠️ خطأ: لم تقم بوضع توكن البوت!")
        return

    app = Application.builder().token(BOT_TOKEN).build()
    app.add_handler(CommandHandler("start", lambda u, c: u.message.reply_text("أرسل رابط فيديو للبدء 🚀")))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))
    app.add_handler(CallbackQueryHandler(button_handler))

    print("🚀 البوت يعمل الآن بميزات: شريط التقدم + الاشتراك الإجباري!")
    app.run_polling(drop_pending_updates=True)

if __name__ == '__main__':
    main()
python-telegram-bot==20.7
yt-dlp
[phases.setup]
aptPkgs = ['ffmpeg']
