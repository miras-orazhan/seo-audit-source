# 🔧 Troubleshooting — Решение проблем Plesk развертывания

## ❌ Ошибка: "Composer considers your application to be broken"

### Проблема:
```
Не удалось выполнить задачу "ext-laravel-task\laraveldeployremotetask"
Composer considers your application to be broken: 
the /audit.marketingbureau.kz/composer.json file is invalid
```

### Причина:
Plesk **автоматически пытается развернуть как Laravel/PHP приложение**, но это **Next.js (Node.js) приложение**.

Plesk видит файл `.git` и думает, что нужно использовать Composer (PHP пакетный менеджер).

---

## ✅ Решение: Отключить Laravel/Composer в Plesk

### Шаг 1️⃣: Войти в Plesk админ-панель
```
https://srv-plesk19.ps.kz:8443/
```

### Шаг 2️⃣: Выбрать домен `audit.marketingbureau.kz`
- Перейти → **Hosting Settings**

### Шаг 3️⃣: Отключить автоматическое развертывание Laravel

Найти раздел **Application Settings** или **Web Development**:

- 🔴 **Composer auto-deploy:** ОТКЛЮЧИТЬ
- 🔴 **Laravel deployment:** ОТКЛЮЧИТЬ  
- 🔴 **PHP:** ОТКЛЮЧИТЬ (если нужно)

### Шаг 4️⃣: Убедиться, что Node.js ВКЛЮЧЕН

- 🟢 **Node.js:** ВКЛЮЧЕН
- 🟢 **Application mode:** Production
- 🟢 **Application root:** `/httpdocs`
- 🟢 **Startup file:** `npm start`

### Шаг 5️⃣: Сохранить и перезагрузить

Нажмите **Apply** / **OK** и дождитесь перезагрузки приложения.

---

## 📝 Дополнительно: Отключить Git auto-deploy и переделать вручную

Если проблема сохраняется:

### Вариант А: Переделать Git деплой

1. Удалить текущий репозиторий:
   - Домен → **Git** → **Remove Repository**

2. Создать новый репозиторий:
   - Домен → **Git** → **Initialize Repository**
   - **URL:** `https://github.com/miras-orazhan/seo-audit-source.git`
   - **Deployment mode:** **Manual** (вручную)
   - **Path:** `/httpdocs`
   - **Сохранить**

3. Вручную запустить деплой:
   ```bash
   ssh user@srv-plesk19.ps.kz
   cd /var/www/vhosts/marketingbureau.kz/audit.marketingbureau.kz/httpdocs
   git pull origin main
   npm install --legacy-peer-deps
   npm run build
   npm start &
   ```

### Вариант Б: Очистить директорию и загрузить вручную

1. Очистить `/httpdocs`:
   ```bash
   ssh user@srv-plesk19.ps.kz
   rm -rf /var/www/vhosts/marketingbureau.kz/audit.marketingbureau.kz/httpdocs/*
   ```

2. Клонировать репозиторий:
   ```bash
   cd /var/www/vhosts/marketingbureau.kz/audit.marketingbureau.kz/
   git clone https://github.com/miras-orazhan/seo-audit-source.git httpdocs
   cd httpdocs
   npm install --legacy-peer-deps
   npm run build
   npm start &
   ```

---

## 🔍 Проверить статус приложения

### В Plesk:
- Домен → **Node.js** → смотреть **Status** и **Memory usage**

### В логах:
- Домен → **Logs** → **Node.js**

Должны быть логи вроде:
```
npm start
npm run build
> next start
  ▲ Next.js 16.1.1
  - Local:        http://localhost:3000
  - Environments: .env
```

---

## ❓ Частые ошибки

| Ошибка | Решение |
|--------|---------|
| **Port 3000 already in use** | Убить старый процесс: `pkill -f "node\|npm"` |
| **EACCES: permission denied** | Изменить права: `chmod -R 755 /httpdocs` |
| **npm install fails** | Добавить флаг: `npm install --legacy-peer-deps --no-optional` |
| **Build error: pages/app not found** | Загрузить исходный код (нужна директория `app/`) |
| **502 Bad Gateway** | Node.js не запущен, проверить логи и процесс |

---

## 📞 Если ничего не помогло

**Контакт Plesk поддержку:**
- https://support.plesk.com/
- Email: support@plesk.com
- Телефон: +1-888-396-3684

**Или переделайте deploy вручную через SSH** — это надежнее всего.
