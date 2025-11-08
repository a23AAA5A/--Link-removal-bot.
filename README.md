# --Link-removal-bot.
import os
import time
import requests
from flask import Flask, request, jsonify
import re

app = Flask(__name__)

# توکن ربات از متغیر محیطی گرفته می‌شود
TOKEN = os.getenv("RUBIKA_TOKEN")
API_URL = f"https://botapi.rubika.ir/v3/{TOKEN}"

# تابع حذف پیام
def delete_message(chat_id, message_id, retries=3):
    url = f"{API_URL}/deleteMessage"
    payload = {
        "chat_id": chat_id,
        "message_id": message_id
    }

    for attempt in range(retries):
        try:
            resp = requests.post(url, json=payload)
            if resp.status_code == 429:
                time.sleep(1)
                continue
            return resp.json().get("ok", False)
        except requests.RequestException:
            time.sleep(1)
    return False

# تابع تشخیص لینک یا آدرس
def contains_link(text):
    if not text:
        return False
    patterns = [
        r"@\w+",  # هر چیزی که با @ شروع بشه
        r"https?://", r"ftp://", r"www\.",  # لینک‌ها
        r"\b[\w\d\-]+\.(com|ir|org|net|info|biz|co|me|tv|us|app|site|store)\b",
        r"(rubika|t\.me|instagram|telegram|aparat|linktr)\.ir"
    ]
    for pattern in patterns:
        if re.search(pattern, text, re.IGNORECASE):
            return True
    return False

# endpoint دریافت پیام
@app.route("/receiveUpdate", methods=["POST"])
def receive_update():
    data = request.get_json()
    if not data or "update" not in data:
        return jsonify({"error": "invalid payload"}), 400

    update = data["update"]
    chat_id = update.get("chat_id")
    msg = update.get("new_message", {})
    text = msg.get("text") or msg.get("file_caption")
    message_id = msg.get("message_id")

    if contains_link(text):
        deleted = delete_message(chat_id, message_id)
        return jsonify({"status": "deleted" if deleted else "failed"})
    return jsonify({"status": "no_link"})
