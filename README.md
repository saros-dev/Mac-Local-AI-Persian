# M1 Pro Ollama Starter - راه‌اندازی LLM لوکال روی مک

یک ستاپ کامل و بهینه برای اجرای مدل‌های هوش مصنوعی لوکال روی **MacBook Pro M1 Pro ۱۶ گیگ رم** با تمرکز روی **زبان فارسی**.

## ویژگی‌ها
- نصب سریع Ollama + MLX (بهینه برای Apple Silicon)
- مدل‌های پیشنهادی برای ۱۶ گیگ رم
- رابط کاربری ChatGPT-like (Open WebUI)
- راهنمای RAG (اتصال به فایل‌های شخصی)
- پرامپت‌های بهینه فارسی
- بنچمارک سرعت روی M1 Pro

## مدل‌های پیشنهادی (۱۶ گیگ رم)

| مدل                  | اندازه   | سرعت تقریبی     | کاربرد                     | دستور دانلود          |
|----------------------|---------|------------------|---------------------------|-----------------------|
| qwen2.5:7b          | 7B     | ۳۰-۴۵ توکن/ثانیه | فارسی عالی، چت، reasoning | `ollama pull qwen2.5:7b` |
| llama3.3:8b         | 8B     | ۲۵-۴۰ توکن/ثانیه | تعادل خوب                 | `ollama pull llama3.3:8b` |
| qwen2.5:3b          | 3B     | ۶۰+ توکن/ثانیه  | تست سریع                  | `ollama pull qwen2.5:3b` |

## نصب سریع

```bash
# ۱. نصب Homebrew (اگر نداری)
 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# ۲. نصب Ollama
brew install ollama

# ۳. اجرای Ollama
ollama serve

# ۴. دانلود مدل
ollama pull qwen2.5:7b