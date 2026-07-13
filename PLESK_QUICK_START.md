# 🚀 Быстрый старт развертывания на Plesk (ps.kz)

## Абсолютно необходимое (5 минут)

### 1. Войти в Plesk панель
```
https://srv-plesk19.ps.kz:8443/
```

### 2. Создать домен
- **Sites & Domains** → **Add Domain**
- Домен: `audit.marketingbureau.kz`
- Document root: `httpdocs`
- SSL: Let's Encrypt ✓

### 3. Включить Node.js
- Выбрать домен → **Node.js** → **Enable**
  ```
  Node.js version: 20.x
  Application mode: Production
  Application root: /httpdocs
  Startup file: npm start
  ```

### 3.5. ⚠️ ВАЖНО: Отключить Laravel/Composer

**Этот репозиторий — это Next.js приложение, не Laravel!**

Репозиторий содержит специальный `composer.json` для совместимости с Plesk.

В **Hosting Settings** найти и **ОТКЛЮЧИТЬ**:
- ❌ Composer auto-deploy
- ❌ Laravel deployment
- ❌ PHP автозагрузка (если не нужна)

**ИЛИ** просто убедитесь что Node.js включен — должно сработать.

### 4. Добавить переменные окружения
В **Node.js** → **Environment Variables** добавить:
```
TELEGRAM_BOT_TOKEN=8775349338:AAG6I6VUuBGdRcZsfkOb36Z3gpRaG2igdqU
TELEGRAM_CHAT_ID=-5177248944
GOOGLE_APPS_SCRIPT_URL=https://script.google.com/macros/s/AKfycbzuuQ0FUzEBuidt6omEHKGQHkznLN1xf6Rv9VrSIcnEGqNRvaGX2TWA6TCL6P5k5Ezg2g/exec
NEXT_PUBLIC_GTM_ID=GTM-TPQ89ZS5
NEXT_PUBLIC_SITE_URL=https://audit.marketingbureau.kz
NODE_ENV=production
PORT=3000
DATABASE_URL=file:/home/z/my-project/db/custom.db
```

### 5. Создать Git репозиторий в Plesk

#### 5.1 Выберите расположение кода:
- **Удаленный репозиторий** ← **ВЫ ЗДЕСЬ**
  - GitHub, GitLab, Bitbucket или свой сервер
- **Локальный репозиторий**
  - Код на вашем компьютере (развертывание вручную)

#### 5.2 Настройка репозитория:
- Домен → **Git** → **Initialize Repository**
- Заполните поля:

| Поле | Значение |
|------|----------|
| **URL-адрес репозитория** | `https://github.com/miras-orazhan/seo-audit-source.git` |
| **Имя репозитория** | `seo-audit` |
| **Режим развертывания** | **Автоматически** ← выберите это |
| **Путь сервера** | `/httpdocs` |
| **Ветка** | `main` |

#### 5.3 Включите дополнительные действия развертывания:
✓ Включить **Custom deployment script**

**Скрипт:**
```bash
#!/bin/bash
set -e
echo "[1/4] Installing dependencies..."
npm install --legacy-peer-deps
echo "[2/4] Building application..."
npm run build
echo "[3/4] Starting application..."
npm start &
echo "[4/4] Deployment complete!"
```

Или просто:
```bash
bash /httpdocs/deploy.sh
```

**Сохраните** → Plesk автоматически сделает `git clone`

### 6. Добавить Nginx конфигурацию
В **Apache & nginx Settings** → **Additional nginx directives:**
```nginx
location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 60s;
    proxy_send_timeout 60s;
}

location /_next/static/ {
    proxy_pass http://127.0.0.1:3000;
    expires 1y;
    add_header Cache-Control "public, immutable";
}

add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Content-Type-Options nosniff always;
```

### 7. Настроить GitHub Webhook (автоматический деплой)
- В Plesk → **Git** → скопировать **Webhook URL**
- В GitHub: репозиторий → **Settings** → **Webhooks** → **Add webhook**
  ```
  Payload URL: https://srv-plesk19.ps.kz:8443/modules/git/public/web-hook.php?uuid=22f5f09c-a143-80e4-1162-68d83dd7077c
  Content type: application/json
  Events: Push events
  Active: ✓
  ```

✅ **Готово!** Каждый `git push` будет автоматически развертываться на Plesk.

---

## 📋 Проверка

Откройте в браузере:
```
https://audit.marketingbureau.kz
```

Должны работать:
- ✓ Главная страница
- ✓ Форма отправки лидов
- ✓ Отправка в Telegram
- ✓ Загрузка в Google Sheets
- ✓ PDF экспорт
- ✓ SSL сертификат (🔒)

---

## 🔧 Ручной деплой (если нужно)

```bash
# SSH на сервер
ssh user@srv-plesk19.ps.kz

# Перейти в директорию
cd /var/www/vhosts/marketingbureau.kz/audit.marketingbureau.kz/httpdocs

# Запустить деплой
bash deploy.sh
```

---

## 📊 Мониторинг

**Логи приложения:**
- Plesk → домен → **Logs** → **Node.js**

**Webhook статус:**
- GitHub → репозиторий → **Settings** → **Webhooks** → **Recent Deliveries**

**Статус приложения:**
- Plesk → домен → **Node.js** → смотреть статус и использование памяти

---

## ⚠️ Если что-то пошло не так

Если получите ошибки развертывания:

👉 **[Смотрите PLESK_TROUBLESHOOTING.md](./PLESK_TROUBLESHOOTING.md)**

Там решения для самых частых проблем:
- Composer error
- Port already in use
- npm install fails
- 502 Bad Gateway
- И другое...
