# 🔧 Vercel Troubleshooting

## ❌ Проблема 1: "Invalid Configuration" (DNS)

### Ошибка:
```
Invalid Configuration
DNS Records

The DNS records at your DNS provider must match:
CNAME audit 566dfb898784d69d.vercel-dns-017.com.
```

### Решение:

#### Вариант 1️⃣: Использовать Vercel DNS (рекомендуется)

1. **В Vercel Domain settings:**
   - Нажать **Use Vercel Nameservers**
   - Скопировать Nameservers (обычно 4 штуки)

2. **На регистраторе домена** (где куплен marketingbureau.kz):
   - Найти настройки DNS / Nameservers
   - Заменить текущие Nameservers на Vercel'евы
   - Сохранить

3. **Подождать:**
   - Обычно 1-24 часа (часто быстрее)
   - Vercel проверяет каждые 15 минут

#### Вариант 2️⃣: Добавить CNAME вручную

Если хотите оставить текущий DNS:

1. **На регистраторе домена:**
   ```
   Тип:     CNAME
   Имя:     audit
   Значение: cname.vercel-dns-017.com
   Цель:    TTL: 3600 (или Auto)
   ```

2. **Сохраните**

3. **Проверьте DNS:**
   ```bash
   nslookup audit.marketingbureau.kz
   # Должен вернуть:
   # Non-authoritative answer:
   # audit.marketingbureau.kz canonical name = cname.vercel-dns-017.com
   ```

4. **В Vercel:**
   - Должно показать ✅ "Valid Configuration"
   - Если нет — нажать **Verify** или подождать

---

## ❌ Проблема 2: "No Deployment"

### Ошибка:
```
No Deployment
Your domain is properly configured, but you don't have 
a production deployment.
```

### Решение:

#### Вариант 1️⃣: Push в main (Рекомендуется)

```bash
# Убедитесь что все изменения залиты
git status

# Переключитесь на main
git checkout main

# Обновитесь с GitHub
git pull origin main

# Если нужны изменения — сделайте их
# Затем:
git add .
git commit -m "Prepare for production deployment"

# Push в main
git push origin main
```

**Vercel получит вебхук от GitHub и автоматически развернет приложение.**

#### Вариант 2️⃣: Использовать Vercel CLI

```bash
# Установить CLI
npm install -g vercel

# Развернуть на production
vercel --prod
```

#### Вариант 3️⃣: Явно промоутить deployment

1. **В Vercel Project → Deployments**
2. Найти последний deployment (Preview)
3. Нажать **Promote to Production**

---

## ✅ Проверка что всё работает

```bash
# Проверить DNS
nslookup audit.marketingbureau.kz

# Должен показать что-то вроде:
# Server:  1.1.1.1
# Address: 1.1.1.1
# Non-authoritative answer:
# audit.marketingbureau.kz canonical name = cname.vercel-dns-017.com

# Проверить что приложение доступно
curl https://audit.marketingbureau.kz
# Должен вернуть HTML приложения
```

---

## 📊 Где смотреть статус

**Vercel Project:**
1. **Domains** — статус DNS и домена
2. **Deployments** — список всех deployments
3. **Settings** → **Environment Variables** — переменные окружения
4. **Logs** — логи приложения

---

## 🔄 Workflow для будущих обновлений

После того как всё настроено:

```bash
# 1. Делаете изменения
# 2. Коммитите
git add .
git commit -m "Add new feature"

# 3. Push в main
git push origin main

# 4. ✨ Vercel автоматически:
#    - Получает изменения
#    - Собирает приложение
#    - Тестирует (если настроено)
#    - Развертывает на production

# 5. Сайт обновлен! 🚀
```

---

## ⚡ Полезные команды Vercel CLI

```bash
# Просмотр логов
vercel logs

# Просмотр логов функции
vercel logs --function api/audit

# Развернуть на production (из текущей ветки)
vercel --prod

# Развернуть preview (для тестирования)
vercel

# Список deployments
vercel list

# Информация о проекте
vercel project info
```

---

## 🎯 Если ничего не помогло

1. **Очистить кэш:**
   - Ctrl+Shift+Delete (на сайте)
   - Или используйте Incognito режим

2. **Перестроить:**
   - Vercel Project → Deployments → последний deployment → **Redeploy**

3. **Проверить логи:**
   - Vercel Project → Deployments → нажать на deployment → **Logs**

4. **Заново настроить DNS:**
   - Vercel Project → Domains → Remove
   - Add Domain снова
   - Выбрать Vercel DNS / CNAME

5. **Контактировать поддержку:**
   - https://vercel.com/support
   - Email: support@vercel.com

---

## 💡 Советы для успеха

✅ **Всегда** коммитьте в `main` перед push
✅ **Проверяйте** что `.git` репозиторий синхронизирован
✅ **Используйте** Environment Variables вместо .env в коде
✅ **Тестируйте** локально перед push: `npm run build && npm run start`
✅ **Мониторьте** Vercel Dashboard на предмет ошибок
