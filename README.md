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

<img width="607" height="418" alt="image" src="https://github.com/user-attachments/assets/9ecd117b-041e-4548-b203-ae72f75e06b4" />

<img width="616" height="510" alt="image" src="https://github.com/user-attachments/assets/c180fc7f-b049-4c85-ad61-edbcf2ef74c9" />

<img width="588" height="674" alt="image" src="https://github.com/user-attachments/assets/a207bf07-8fc9-4948-8de1-60db39054189" />

<img width="606" height="633" alt="image" src="https://github.com/user-attachments/assets/7ea699d6-b704-4fdd-bd41-72e9e5912e8d" />

