# 🐂 BullTrend Bot — AI Stock Scanner for MOEX

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://share.streamlit.io)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Автоматизированный бот для анализа российских акций и поиска бычьих трендов.

## 🚀 Возможности

- 📊 **Сканирование рынка** — анализ 200+ акций MOEX за 360 дней
- 📈 **Технические индикаторы** — EMA(15/40), RSI(14), объёмы
- 📅 **Сезонные паттерны** — учёт исторических паттернов по месяцам
- 🔔 **Telegram-бот** — уведомления о сигналах и позициях
- 📱 **Веб-интерфейс** — красивый дашборд на Streamlit
- 📝 **Трекинг позиций** — автоматический учёт сделок и P&L

## 📦 Установка

```bash
# Клонируйте репозиторий
git clone https://github.com/yourusername/bulltrend-bot.git
cd bulltrend-bot

# Создайте виртуальное окружение
python -m venv venv
source venv/bin/activate

# Установите зависимости
pip install -r requirements.txt

# Скопируйте .env.example в .env и заполните токены
cp .env.example .env
nano .env
