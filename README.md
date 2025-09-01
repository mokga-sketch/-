import logging
import io
import asyncio
import pdfplumber
from telegram import Update
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ContextTypes

# Логирование (удобно для отладки)
logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    level=logging.INFO
)

# --- Функция для извлечения текста из PDF ---
def extract_text_from_pdf(file_bytes):
    text = ""
    with pdfplumber.open(io.BytesIO(file_bytes)) as pdf:
        for page in pdf.pages:
            page_text = page.extract_text()
            if page_text:
                text += page_text + "\n"
    return text.strip()

# --- /start ---
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Привет! Что мне законспектировать? Пришли PDF файл.")

# --- Обработка PDF ---
async def handle_pdf(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Обрабатываю PDF, подожди ⏳")

    file = await update.message.document.get_file()
    file_bytes = await file.download_as_bytearray()

    # Асинхронный вызов, чтобы не блокировать бота
    loop = asyncio.get_event_loop()
    text = await loop.run_in_executor(None, extract_text_from_pdf, file_bytes)

    if not text:
        await update.message.reply_text("Не удалось извлечь текст 😔 Возможно, это скан без текста.")
        return

    # Отправляем по кускам, если текст длинный
    for i in range(0, len(text), 4000):
        await update.message.reply_text(text[i:i+4000])

# --- MAIN ---
def main():
    application = Application.builder().token("8131600477:AAFbr7mse_prPHgGcHhF2VLpUHuZoOcK2BM").build()

    application.add_handler(CommandHandler("start", start))
    application.add_handler(MessageHandler(filters.Document.MimeType("application/pdf"), handle_pdf))

    application.run_polling()

if __name__ == "__main__":
    main()
