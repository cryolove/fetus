# fetus
local ai assistant


# Fetus — локальный ИИ-ассистент для умного дома

## Что это?
Fetus — это **локальный** ИИ-ассистент, который управляет умным домом (ТВ, свет, ПК) через **голос** и **текст**. Работает **без облаков** и **подписок**.

## Возможности
- 📺 Управление ТВ (Broadlink RM4)
- 💡 Управление светом (Yeelight)
- 💻 Управление ПК (громкость, YouTube, скриншоты, стрим)
- 🎤 Голосовое управление (Whisper)
- 🧠 Локальный ИИ (Ollama: gemma2, qwen)
- 📱 PWA-приложение (устанавливается на телефон)

## Технологии
- **Backend:** Python, FastAPI, Uvicorn
- **Frontend:** HTML, CSS, JavaScript (PWA)
- **ИИ:** Ollama (gemma2:2b, qwen2.5:3b)
- **Голос:** Whisper (openai-whisper)
- **Умный дом:** Broadlink, Yeelight
- **Сеть:** HTTPS (самоподписанный сертификат), PWA

## Как запустить
1. Установи зависимости: pip install fastapi uvicorn whisper broadlink yeelight pillow
2. Запусти Ollama: ollama serve
3. Запусти сервер: python app_server.py
4. Открой `https://127.0.0.1:8000`
