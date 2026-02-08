import os  
import logging  
from telegram import Update  
from telegram.ext import Updater, CommandHandler, CallbackContext  
  
# =========================  
# CONFIGURACIÓN  
# =========================  
  
TELEGRAM_TOKEN = os.getenv("TELEGRAM_TOKEN")  
  
if not TELEGRAM_TOKEN:  
    raise ValueError("TELEGRAM_TOKEN no está configurado en Render")  
  
# =========================  
# HANDLERS  
# =========================  
  
def start(update: Update, context: CallbackContext):  
    update.message.reply_text(  
        "🤖 Bot activo.\n"  
        "Comandos disponibles:\n"  
        "/ask texto\n"  
        "/imagen prompt\n"  
        "/video prompt"  
    )  
  
def handle_ask(update: Update, context: CallbackContext):  
    prompt = " ".join(context.args)  
    if not prompt:  
        update.message.reply_text("Usa: /ask <texto>")  
        return  
  
    # Placeholder seguro para Render  
    update.message.reply_text(  
        "🧠 IA en mantenimiento.\n"  
        f"Tu prompt fue:\n{prompt}"  
    )  
  
def handle_image(update: Update, context: CallbackContext):  
    prompt = " ".join(context.args)  
    if not prompt:  
        update.message.reply_text("Usa: /imagen <prompt>")  
        return  
  
    update.message.reply_text(  
        "🖼️ Generación de imágenes desactivada.\n"  
        "Render no tiene GPU ni localhost mágico."  
    )  
  
def handle_video(update: Update, context: CallbackContext):  
    prompt = " ".join(context.args)  
    if not prompt:  
        update.message.reply_text("Usa: /video <prompt>")  
        return  
  
    update.message.reply_text(  
        "🎬 Generación de video desactivada.\n"  
        "Esto requiere servidor con GPU."  
    )  
  
# =========================  
# MAIN  
# =========================  
  
def main():  
    logging.basicConfig(  
        format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",  
        level=logging.INFO  
    )  
  
    updater = Updater(token=TELEGRAM_TOKEN, use_context=True)  
    dp = updater.dispatcher  
  
    dp.add_handler(CommandHandler("start", start))  
    dp.add_handler(CommandHandler("ask", handle_ask))  
    dp.add_handler(CommandHandler("imagen", handle_image))  
    dp.add_handler(CommandHandler("video", handle_video))  
  
    logging.info("Bot iniciado correctamente")  
    updater.start_polling()  
    updater.idle()  
  
if __name__ == "__main__":  
    main()  
