# 🔧 Troubleshooting — Решение проблем Plesk развертывания

## ❌ Ошибка: "Composer considers your application to be broken"

### Ошибка:
```
Установка зависимостей Composer
Composer considers your application to be broken: 
the /audit.marketingbureau.kz/composer.json file is invalid
```

**ИЛИ:**
```
Не удалось выполнить задачу "ext-laravel-task\laraveldeployremotetask"
```

### Причина:
Plesk **автоматически пытается развернуть как Laravel/PHP приложение**, но это **Next.js (Node.js) приложение**.

---

## ✅ Решение: 3 варианта (выберите один)

## ✅ Решение: 3 варианта (выберите один)

### 🥇 Вариант 1️⃣: Валидный composer.json уже в репозитории ✓ (РЕКОМЕНДУЕТСЯ)

✅ **В этом репозитории уже есть валидный `composer.json`** — просто обновите код:

```bash
cd /httpdocs
git pull origin main
npm install --legacy-peer-deps
npm run build
npm start &
```

**Composer.json настроен так, чтобы:**
- Пройти проверку Plesk ✓
- Не требовать никаких PHP зависимостей ✓
- Явно указать, что это Next.js приложение, не Laravel ✓

---

### 🥈 Вариант 2️⃣: Отключить Laravel/Composer в Plesk самостоятельно

Если Plesk все еще ругается:

**Шаг 1:** Войти в Plesk админ-панель
```
https://srv-plesk19.ps.kz:8443/
```

**Шаг 2:** Выбрать домен → **Hosting Settings**

**Шаг 3:** Найти и ОТКЛЮЧИТЬ:
- ❌ **Composer auto-deploy**
- ❌ **Laravel deployment**  
- ❌ **PHP handler** (если не нужна)

**Шаг 4:** Сохранить → **Apply** / **OK**

---

### 🥉 Вариант 3️⃣: Переделать Git деплой вручную

---

## � Что находится в репозитории

**Файл `composer.json`** специально создан для совместимости с Plesk:

```json
{
  "name": "seo-audit-marketing-bureau",
  "description": "SEO Audit Tool - Next.js Application (NOT Laravel)",
  "type": "application",
  "require": {}
}
```

**Он:**
- ✓ Валиден для Composer (не вызывает ошибок синтаксиса)
- ✓ Не требует никаких PHP зависимостей
- ✓ Явно указывает, что это Next.js, не Laravel
- ✓ Позволяет Plesk пройти проверку Composer без проблем

**Реальные зависимости** в `package.json` (для npm).

### 🥉 Вариант 3️⃣: Переделать Git деплой вручную

Если Plesk продолжает ругаться — удалить и переделать репозиторий:

**Шаг 1:** Удалить текущий репозиторий
- Домен → **Git** → **Remove Repository**

**Шаг 2:** Очистить директорию (опционально)
```bash
ssh user@srv-plesk19.ps.kz
cd /var/www/vhosts/marketingbureau.kz/audit.marketingbureau.kz/
rm -rf httpdocs/*
rm -rf httpdocs/.git
```

**Шаг 3:** Создать новый репозиторий в **Manual mode**
- Домен → **Git** → **Initialize Repository**
- **Deployment mode:** **Manual** (вручную, не автоматически)
- **URL:** `https://github.com/miras-orazhan/seo-audit-source.git`
- **Path:** `/httpdocs`
- **Сохранить**

**Шаг 4:** Запустить деплой вручную
```bash
ssh user@srv-plesk19.ps.kz

cd /var/www/vhosts/marketingbureau.kz/audit.marketingbureau.kz/httpdocs

# Обновить код
git pull origin main

# Установить зависимости
npm install --legacy-peer-deps

# Собрать приложение
npm run build

# Запустить
npm start &
```

**Готово!** Приложение запущено без ошибок Composer.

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
