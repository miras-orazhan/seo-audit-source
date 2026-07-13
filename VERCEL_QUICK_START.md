# ⚡ Vercel Quick Start (5 минут)

## 🎯 Абсолютно необходимое

### 1️⃣ Перейти на Vercel
```
https://vercel.com/
```

### 2️⃣ Нажать "New Project" 
- Авторизуйтесь через GitHub
- Выберите: `seo-audit-source`
- Framework: **Next.js** (автоматически)
- Нажмите **Deploy**

✨ **Vercel начнет сборку!**

### 3️⃣ Добавить переменные окружения

Во время развертывания (или потом в Settings → Environment Variables):

```
TELEGRAM_BOT_TOKEN = 8775349338:AAG6I6VUuBGdRcZsfkOb36Z3gpRaG2igdqU
TELEGRAM_CHAT_ID = -5177248944
GOOGLE_APPS_SCRIPT_URL = https://script.google.com/macros/s/AKfycbzuuQ0FUzEBuidt6omEHKGQHkznLN1xf6Rv9VrSIcnEGqNRvaGX2TWA6TCL6P5k5Ezg2g/exec
NEXT_PUBLIC_GTM_ID = GTM-TPQ89ZS5
NEXT_PUBLIC_SITE_URL = https://audit.marketingbureau.kz
DATABASE_URL = file:/home/z/my-project/db/custom.db
```

### 4️⃣ Настроить домен

**Vercel Project → Domains:**
- Нажать **Add Domain**
- Укажите: `audit.marketingbureau.kz`
- Выберите **Vercel DNS** (проще)
- Обновите Nameservers на регистраторе домена

Или добавьте **CNAME** вручную:
```
Тип: CNAME
Имя: audit
Значение: cname.vercel-dns-017.com
```

### 5️⃣ Сделайте push в main

```bash
git push origin main
```

**Готово!** Vercel автоматически развернет приложение.

---

## ✅ Проверка

Откройте в браузере:
```
https://audit.marketingbureau.kz
```

Или смотрите статус в Vercel → **Deployments**

---

## 🔄 Теперь на каждый push:

```bash
git push origin main
# ↓
# Vercel получает обновление
# ↓
# Автоматический деплой
# ↓
# Новая версия живая! 🚀
```

---

## ❓ Если что-то не сработало

### Нет Production Deployment:
- Проверить что код в ветке **main**
- Убедиться что `package.json` и `next.config.ts` в корне
- В Vercel → **Deployments** → смотреть логи ошибок

### DNS не работает:
- Подождать 24 часа для распространения DNS
- Проверить: `nslookup audit.marketingbureau.kz`
- Убедиться что правильно добавлена CNAME запись

### Переменные окружения не загружены:
- Project Settings → Environment Variables
- Убедитесь что выбраны: Development, Preview, Production

---

## 📚 Дополнительно

Для полной документации: [VERCEL_DEPLOYMENT.md](./VERCEL_DEPLOYMENT.md)
