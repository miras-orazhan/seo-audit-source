# 📖 Документация по развертыванию

Выберите хостинг и следуйте инструкциям.

## ⚡ РЕКОМЕНДУЕТСЯ: Vercel (Next.js оптимизирован)

**Для Next.js приложений это лучший выбор!**

| Документ | Содержание |
|----------|-----------|
| **[VERCEL_QUICK_START.md](./VERCEL_QUICK_START.md)** | ⚡ 5 минут — быстрое начало |
| **[VERCEL_DEPLOYMENT.md](./VERCEL_DEPLOYMENT.md)** | 📚 Полный пошаговый гайд |
| **[VERCEL_TROUBLESHOOTING.md](./VERCEL_TROUBLESHOOTING.md)** | 🔧 Решение проблем |

### 🚀 Начните отсюда:
```bash
# 1. Просмотрите быстрый старт
cat VERCEL_QUICK_START.md

# 2. Следуйте инструкциям
# - Откройте https://vercel.com/
# - Нажмите "New Project"
# - Выберите seo-audit-source репозиторий

# 3. Добавьте переменные окружения в Vercel Settings

# 4. Настройте DNS CNAME

# 5. Push в main
git push origin main

# 6. ✨ Готово! Приложение живое за 5-10 минут
```

---

## ⚙️ Альтернатива: Plesk (больше контроля, но сложнее)

| Документ | Содержание |
|----------|-----------|
| **[PLESK_QUICK_START.md](./PLESK_QUICK_START.md)** | ⚡ 5-10 минут — быстрое начало |
| **[DEPLOYMENT.md](./DEPLOYMENT.md)** | 📚 Полный пошаговый гайд |
| **[PLESK_TROUBLESHOOTING.md](./PLESK_TROUBLESHOOTING.md)** | 🔧 Решение Composer ошибок |

---

## 🔄 Сравнение Vercel vs Plesk

👉 **[HOSTING_COMPARISON.md](./HOSTING_COMPARISON.md)** — таблица сравнения

**TL;DR:** Используйте **Vercel** для Next.js — это намного проще! 🚀

---

## 📋 Файлы конфигурации

| Файл | Назначение |
|------|-----------|
| `.env` | Переменные окружения (не коммитить!) |
| `.env.example` | Пример переменных (для репозитория) |
| `next.config.ts` | Конфигурация Next.js |
| `package.json` | Зависимости и скрипты |
| `tsconfig.json` | Конфигурация TypeScript |
| `tailwind.config.ts` | Стили Tailwind CSS |
| `docker-compose.yml` | Локальное тестирование (опционально) |
| `deploy.sh` | Скрипт для Plesk деплоя |
| `composer.json` | Для совместимости Plesk |
| `vercel.json` | Конфигурация для Vercel (опционально) |

---

## 🆚 Быстрый выбор

### Выберите Vercel если:
- ✅ Хотите минимум забот
- ✅ Нужна максимальная скорость
- ✅ Важна глобальная CDN
- ✅ Это ваш первый проект
- ✅ Бюджет ограничен (бесплатно!)

### Выберите Plesk если:
- ✅ Уже есть сервер/хостинг
- ✅ Нужен полный контроль
- ✅ Хостируете много проектов
- ✅ Специальные требования к серверу

---

## 🚀 Дальнейшее развитие

После развертывания:

### Улучшить производительность:
- Добавить caching стратегии
- Оптимизировать images
- Минифицировать CSS/JS

### Добавить функции:
- Analytics dashboard
- User authentication
- Payment integration
- Email notifications

### Масштабирование:
- Database setup (Postgres/MongoDB)
- API rate limiting
- Load balancing
- Backup & recovery

---

## 💬 Поддержка

- **Vercel Support:** https://vercel.com/support
- **Plesk Support:** https://support.plesk.com/
- **Next.js Docs:** https://nextjs.org/docs
- **GitHub Issues:** Если найдете ошибку в docs

---

**Успешного развертывания!** 🎉
