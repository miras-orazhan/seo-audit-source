# 🚀 Развертывание на Vercel (РЕКОМЕНДУЕТСЯ для Next.js)

## ✨ Почему Vercel лучше для Next.js:

- ⚡ Максимальная оптимизация для Next.js
- 🔄 Автоматический деплой при `git push`
- 📊 Встроенная аналитика и логирование
- 🌍 Глобальная CDN (быстро везде)
- ✅ Бесплатный план + SSL сертификат
- 🆓 Нет необходимости управлять сервером

---

## 📋 Шаг 1: Подготовка GitHub репозитория

Убедитесь, что у вас есть ветка `main` с актуальным кодом:

```bash
git checkout main
git pull origin main
git status
```

Должны быть:
- ✓ Файл `package.json` с скриптами
- ✓ Файл `next.config.ts`
- ✓ Директория `app/` или `pages/` (исходный код приложения)
- ✓ Файл `.env.example` (без реальных секретов в `main`)

---

## 🔗 Шаг 2: Связать Vercel с GitHub

### 2.1 Открыть Vercel
```
https://vercel.com/
```

### 2.2 Нажать "New Project"
- Авторизуйтесь через GitHub
- Выберите репозиторий: `seo-audit-source`

### 2.3 Настроить проект

**Framework Preset:** Выберите **Next.js** (должно автоматически определиться)

**Root Directory:** `/` (корневой)

**Build Command:** Оставить по умолчанию (обычно `next build`)

**Output Directory:** `.next`

---

## 🔐 Шаг 3: Добавить Environment Variables

**В Vercel проект → Settings → Environment Variables:**

```
TELEGRAM_BOT_TOKEN = 8775349338:AAG6I6VUuBGdRcZsfkOb36Z3gpRaG2igdqU
TELEGRAM_CHAT_ID = -5177248944
GOOGLE_APPS_SCRIPT_URL = https://script.google.com/macros/s/AKfycbzuuQ0FUzEBuidt6omEHKGQHkznLN1xf6Rv9VrSIcnEGqNRvaGX2TWA6TCL6P5k5Ezg2g/exec
NEXT_PUBLIC_GTM_ID = GTM-TPQ89ZS5
NEXT_PUBLIC_SITE_URL = https://audit.marketingbureau.kz
NODE_ENV = production
DATABASE_URL = file:/home/z/my-project/db/custom.db
```

**Для каждой переменной выберите:**
- Development ✓
- Preview ✓
- Production ✓

Это гарантирует что переменные доступны на всех этапах.

---

## 🌍 Шаг 4: Настроить пользовательский домен

### 4.1 В Vercel проект → Domains

Нажмите **Add Domain**

Укажите: `audit.marketingbureau.kz`

### 4.2 Следуйте инструкциям Vercel

Vercel покажет, что нужно сделать:

**Если Vercel управляет DNS (рекомендуется):**
- Выберите **Vercel DNS**
- Перейдите на регистратор домена (где куплен домен marketingbureau.kz)
- Установите Nameservers из Vercel
- Подождите 24 часа (обычно быстрее)

**Или (альтернатива) — добавить CNAME вручную:**

Если домен на другом DNS сервере:

**В регистраторе домена (где куплен marketingbureau.kz) добавить запись:**

| Тип | Имя | Значение |
|-----|-----|----------|
| **CNAME** | `audit` | `cname.vercel-dns-017.com` |

**Проверить DNS:**
```bash
nslookup audit.marketingbureau.kz
# Должен вернуть: cname.vercel-dns-017.com
```

---

## ✅ Шаг 5: Первый Production Deployment

### 5.1 Сделайте git push в main

```bash
git checkout main
git push origin main
```

### 5.2 Vercel автоматически:
1. ✓ Получит обновление от GitHub
2. ✓ Установит зависимости (npm install)
3. ✓ Собирет приложение (npm run build)
4. ✓ Развернет на Production

### 5.3 Проверьте статус

В Vercel проект → **Deployments** → смотрите статус:
- 🔵 Building...
- 🟢 Ready (готово!)

---

## 🚀 Готово!

Откройте в браузере:
```
https://audit.marketingbureau.kz
```

Должны работать:
- ✓ Главная страница
- ✓ SEO аудит
- ✓ Форма лидов
- ✓ Отправка в Telegram
- ✓ Google Sheets интеграция
- ✓ PDF экспорт
- ✓ SSL сертификат (🔒)

---

## 📊 Автоматический деплой при каждом push

Теперь каждый раз, когда вы делаете:

```bash
git push origin main
```

Vercel **автоматически**:
1. Получит изменения
2. Запустит сборку
3. Развернет новую версию
4. Обновит сайт за 1-2 минуты

---

## 🔧 Дополнительные команды

### Локальный тест перед деплоем:

```bash
# Установить зависимости
npm install --legacy-peer-deps

# Собрать локально
npm run build

# Протестировать production версию
npm run start
```

### Просмотр логов:

```bash
# Установить Vercel CLI
npm install -g vercel

# Просмотреть логи
vercel logs

# Или в веб-интерфейсе:
# Vercel → Deployments → нажать на deployment → Logs
```

### Откатить на предыдущую версию:

1. В Vercel → **Deployments**
2. Найти старый deployment
3. Нажать **Promote to Production**

---

## ⚙️ Продвинутые настройки

### Настроить Redirect с http на https:

**Vercel → Project Settings → Domains → Domain Configuration → SSL/TLS**
- Выберите: **Automatic**

### Добавить Security Headers:

**vercel.json:**
```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "Strict-Transport-Security",
          "value": "max-age=31536000; includeSubDomains; preload"
        },
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "SAMEORIGIN"
        }
      ]
    }
  ]
}
```

---

## 📞 Поддержка и документация

- **Vercel Docs:** https://vercel.com/docs
- **Next.js Docs:** https://nextjs.org/docs
- **Vercel Support:** https://vercel.com/support
