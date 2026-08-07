<img width="1004" height="805" alt="image" src="https://github.com/user-attachments/assets/68f24d1e-26a3-466a-ba5f-89ec8eb38939" />

```
# 1. Создаем папку и ставим права
sudo mkdir -p /opt/copytxt
sudo chmod 755 /opt/copytxt

# 2. Создаем виртуальное окружение
python3 -m venv /opt/copytxt/venv

# 3. Скачиваем файлы (main.py и requirements.txt)
curl -o /opt/copytxt/main.py "https://raw.githubusercontent.com/bigtehnik/sharetxt/refs/heads/main/main.py"
curl -o /opt/copytxt/requirements.txt "https://raw.githubusercontent.com/bigtehnik/sharetxt/refs/heads/main/requirements.txt"

# 4. Переходим в папку проекта (это критически важно для запуска uvicorn)
cd /opt/copytxt

# 5. Активируем виртуальное окружение
source venv/bin/activate

# 6. Обновляем pip внутри venv и ставим зависимости
pip install --upgrade pip
pip install -r requirements.txt

# 7. Запускаем сервер (!!! Заменит на свой IP/Port)
uvicorn main:app --reload --host 192.168.55.55 --port 8000


```

```
fastapi
uvicorn
requests
httpx
```

```
from fastapi import FastAPI
from fastapi.responses import HTMLResponse
from pydantic import BaseModel
import os

app = FastAPI()

FILE = "clipboard.txt"


class Clipboard(BaseModel):
    text: str


def load_text():
    if os.path.exists(FILE):
        with open(FILE, "r", encoding="utf-8") as f:
            return f.read()
    return ""


def save_text(text: str):
    with open(FILE, "w", encoding="utf-8") as f:
        f.write(text)


@app.get("/api/text")
async def get_text():
    return {"text": load_text()}


@app.post("/api/text")
async def post_text(data: Clipboard):
    save_text(data.text)
    return {"status": "ok"}


@app.get("/", response_class=HTMLResponse)
async def index():
    return """
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Онлайн буфер</title>
<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    body {
        min-height: 100vh;
        background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%);
        background-attachment: fixed;
        color: #fff;
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 20px;
        position: relative;
        overflow-x: hidden;
    }

    body::before {
        content: "";
        position: fixed;
        top: -50%;
        left: -50%;
        width: 200%;
        height: 200%;
        background: radial-gradient(circle, rgba(99, 102, 241, 0.15) 0%, transparent 40%),
                    radial-gradient(circle at 80% 20%, rgba(236, 72, 153, 0.1) 0%, transparent 40%);
        pointer-events: none;
        z-index: 0;
    }

    .container {
        width: 100%;
        max-width: 900px;
        background: rgba(255, 255, 255, 0.05);
        backdrop-filter: blur(20px);
        -webkit-backdrop-filter: blur(20px);
        border: 1px solid rgba(255, 255, 255, 0.1);
        border-radius: 24px;
        padding: 40px;
        box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
        position: relative;
        z-index: 1;
        animation: fadeIn 0.6s ease-out;
    }

    @keyframes fadeIn {
        from { opacity: 0; transform: translateY(20px); }
        to { opacity: 1; transform: translateY(0); }
    }

    .header {
        display: flex;
        align-items: center;
        gap: 14px;
        margin-bottom: 28px;
    }

    .logo {
        width: 48px;
        height: 48px;
        background: linear-gradient(135deg, #6366f1, #8b5cf6);
        border-radius: 14px;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 24px;
        box-shadow: 0 8px 20px rgba(99, 102, 241, 0.4);
    }

    h2 {
        font-size: 26px;
        font-weight: 700;
        letter-spacing: -0.5px;
        background: linear-gradient(135deg, #fff 0%, #a5b4fc 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
    }

    .subtitle {
        font-size: 13px;
        color: rgba(255, 255, 255, 0.5);
        margin-top: 4px;
        font-weight: 400;
    }

    textarea {
        width: 100%;
        height: 420px;
        background: rgba(0, 0, 0, 0.3);
        color: #f3f4f6;
        border: 1px solid rgba(255, 255, 255, 0.08);
        border-radius: 16px;
        padding: 20px;
        font-size: 16px;
        font-family: "SF Mono", Monaco, Consolas, "Courier New", monospace;
        line-height: 1.6;
        resize: vertical;
        outline: none;
        transition: all 0.3s ease;
    }

    textarea:focus {
        border-color: rgba(99, 102, 241, 0.5);
        background: rgba(0, 0, 0, 0.4);
        box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.15);
    }

    textarea::placeholder {
        color: rgba(255, 255, 255, 0.3);
    }

    .buttons {
        margin-top: 20px;
        display: flex;
        gap: 12px;
        flex-wrap: wrap;
    }

    button {
        flex: 1;
        min-width: 140px;
        background: rgba(255, 255, 255, 0.06);
        color: #fff;
        border: 1px solid rgba(255, 255, 255, 0.1);
        padding: 14px 22px;
        border-radius: 12px;
        cursor: pointer;
        font-size: 15px;
        font-weight: 600;
        font-family: inherit;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        position: relative;
        overflow: hidden;
    }

    button:hover {
        transform: translateY(-2px);
        background: rgba(255, 255, 255, 0.1);
        border-color: rgba(255, 255, 255, 0.2);
        box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
    }

    button:active {
        transform: translateY(0);
    }

    .btn-save {
        background: linear-gradient(135deg, #6366f1, #8b5cf6);
        border-color: transparent;
        box-shadow: 0 8px 20px rgba(99, 102, 241, 0.3);
    }

    .btn-save:hover {
        background: linear-gradient(135deg, #7c7ff5, #9d78f7);
        box-shadow: 0 12px 28px rgba(99, 102, 241, 0.45);
    }

    .btn-clear {
        background: rgba(239, 68, 68, 0.1);
        border-color: rgba(239, 68, 68, 0.3);
        color: #fca5a5;
    }

    .btn-clear:hover {
        background: rgba(239, 68, 68, 0.2);
        border-color: rgba(239, 68, 68, 0.5);
    }

    .btn-copy {
        background: rgba(16, 185, 129, 0.1);
        border-color: rgba(16, 185, 129, 0.3);
        color: #6ee7b7;
    }

    .btn-copy:hover {
        background: rgba(16, 185, 129, 0.2);
        border-color: rgba(16, 185, 129, 0.5);
    }

    .status {
        margin-top: 18px;
        padding: 12px 18px;
        border-radius: 10px;
        font-size: 14px;
        font-weight: 500;
        display: flex;
        align-items: center;
        gap: 8px;
        opacity: 0;
        transform: translateY(-10px);
        transition: all 0.3s ease;
    }

    .status.show {
        opacity: 1;
        transform: translateY(0);
    }

    .status.success {
        background: rgba(16, 185, 129, 0.15);
        color: #6ee7b7;
        border: 1px solid rgba(16, 185, 129, 0.3);
    }

    .status.error {
        background: rgba(239, 68, 68, 0.15);
        color: #fca5a5;
        border: 1px solid rgba(239, 68, 68, 0.3);
    }

    .counter {
        position: absolute;
        top: 12px;
        right: 16px;
        font-size: 12px;
        color: rgba(255, 255, 255, 0.4);
        font-family: "SF Mono", Monaco, monospace;
    }

    .textarea-wrap {
        position: relative;
    }

    @media (max-width: 600px) {
        .container { padding: 24px; border-radius: 18px; }
        h2 { font-size: 20px; }
        textarea { height: 320px; font-size: 15px; padding: 16px; }
        button { min-width: 100%; }
        .buttons { flex-direction: column; }
    }
</style>
</head>
<body>

<div class="container">
    <div class="header">
        <div class="logo">📋</div>
        <div>
            <h2>Онлайн буфер обмена</h2>
            <div class="subtitle">Синхронизация между устройствами в реальном времени</div>
        </div>
    </div>

    <div class="textarea-wrap">
        <textarea id="text" placeholder="Введите текст..."></textarea>
        <div class="counter" id="counter">0 символов</div>
    </div>

    <div class="buttons">
        <button class="btn-save" onclick="save()">
            <span>💾</span><span>Сохранить</span>
        </button>
        <button class="btn-copy" onclick="copy()">
            <span>📄</span><span>Копировать</span>
        </button>
        <button class="btn-clear" onclick="clearText()">
            <span>🗑</span><span>Очистить</span>
        </button>
    </div>

    <div class="status" id="status"></div>
</div>

<script>
const textarea = document.getElementById("text");
const status = document.getElementById("status");
const counter = document.getElementById("counter");

let lastText = "";
let statusTimer = null;

function updateCounter() {
    const len = textarea.value.length;
    counter.textContent = `${len} ${pluralize(len, "символ", "символа", "символов")}`;
}

function pluralize(n, one, few, many) {
    const mod10 = n % 10, mod100 = n % 100;
    if (mod10 === 1 && mod100 !== 11) return one;
    if (mod10 >= 2 && mod10 <= 4 && (mod100 < 10 || mod100 >= 20)) return few;
    return many;
}

function showStatus(message, type = "success") {
    if (statusTimer) clearTimeout(statusTimer);
    status.textContent = message;
    status.className = `status show ${type}`;
    statusTimer = setTimeout(() => {
        status.classList.remove("show");
    }, 2000);
}

async function load() {
    try {
        const r = await fetch("/api/text");
        const j = await r.json();
        if (document.activeElement !== textarea) {
            textarea.value = j.text;
            lastText = j.text;
            updateCounter();
        }
    } catch (e) {
        console.error("Load error:", e);
    }
}

async function save() {
    try {
        await fetch("/api/text", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ text: textarea.value })
        });
        lastText = textarea.value;
        showStatus("✔ Сохранено");
    } catch (e) {
        showStatus("✖ Ошибка сохранения", "error");
    }
}

function clearText() {
    if (textarea.value && !confirm("Очистить весь текст?")) return;
    textarea.value = "";
    updateCounter();
    save();
}

function copy() {
    if (!textarea.value) {
        showStatus("Буфер пуст", "error");
        return;
    }
    if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(textarea.value)
            .then(() => showStatus("✔ Скопировано в буфер"))
            .catch(fallbackCopy);
    } else {
        fallbackCopy();
    }
}

function fallbackCopy() {
    try {
        textarea.select();
        textarea.setSelectionRange(0, 99999);
        document.execCommand("copy");
        window.getSelection().removeAllRanges();
        showStatus("✔ Скопировано в буфер");
    } catch (e) {
        showStatus("✖ Не удалось скопировать", "error");
    }
}

textarea.addEventListener("input", updateCounter);

setInterval(() => {
    if (textarea.value !== lastText) save();
}, 500);

setInterval(load, 2000);

load();
updateCounter();
</script>

</body>
</html>
"""
```
