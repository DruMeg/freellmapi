# FreeLLMAPI на Render: Інструкція з деплою

## Зміст
1. [Підготовка](#1-підготовка)
2. [Деплой через Render Dashboard](#2-деплой-через-render-dashboard)
3. [Налаштування після деплою](#3-налаштування-після-деплою)
4. [Автоматичний деплой через render.yaml](#4-автоматичний-деплой-через-renderyaml)
5. [Важливі зауваження](#5-важливі-зауваження)

---

## 1. Підготовка

### Згенеруйте ENCRYPTION_KEY
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```
Збережіть цей ключ — він знадобиться при налаштуванні.

### Завантажте код у Git-репозиторій
```bash
git init
git add .
git commit -m "Initial commit for Render deployment"
git remote add origin https://github.com/ваш-логін/freellmapi.git
git push -u origin main
```

> **Важно:** Не комітьте `.env` файл або реальні ключі до Git!

---

## 2. Деплой через Render Dashboard

### Крок 1: Створіть Web Service
1. Увійдіть на [dashboard.render.com](https://dashboard.render.com)
2. Натисніть **New +** → **Web Service**
3. Підключіть ваш Git-репозиторій (GitHub/GitLab)
4. Виберіть потрібний репозиторій

### Крок 2: Налаштуйте сервіс
| Параметр | Значення |
|----------|----------|
| **Name** | `freellmapi` |
| **Runtime** | `Docker` |
| **Dockerfile Path** | `./Dockerfile` |
| **Plan** | Free (або Starter/Professional) |
| **Health Check Path** | `/api/ping` |

### Крок 3: Додайте змінні середовища
| Key | Value |
|-----|-------|
| `NODE_ENV` | `production` |
| `HOST` | `0.0.0.0` |
| `ENCRYPTION_KEY` | (ваш 64-символьний hex-ключ) |

### Крок 4: Додайте Persistent Disk
1. У розділі **Disks** натисніть **Add Disk**
2. **Name**: `freellmapi-data`
3. **Mount Path**: `/app/server/data`
4. **Size**: `1 GB`

### Крок 5: Створіть сервіс
Натисніть **Create Web Service** і зачекайте ~5 хвилин.

---

## 3. Налаштування після деплою

### Перший вхід
1. Відкрийте URL вашого сервісу (наприклад, `https://freellmapi.onrender.com`)
2. Ви побачите сторінку входу/реєстрації
3. **Перший акаунт** створюється через веб-інтерфейс:
   - Якщо з того ж IP, що й сервер — реєстрація без коду
   - Якщо з іншого пристрою — знайдіть **one-time setup code** у логах Render:
     - Render Dashboard → ваш сервіс → **Logs**
     - Шукайте рядок: `Setup code: XXXX-XXXX`

### Додавання API-ключів
1. Увійдіть у дашборд
2. Перейдіть у **Keys** → **Add Key**
3. Додайте ваші ключі для потрібних провайдерів

### Оновлення коду
Просто запушити зміни в Git — Render автоматично перебудує та перезапустить сервіс.

---

## 4. Автоматичний деплой через render.yaml

1. Файл `render.yaml` уже в корені проєкту
2. Підключіть репозиторій до Render:
   - **New +** → **Blueprint**
   - Виберіть репозиторій
   - Render автоматично прочитає `render.yaml` і створить сервіс

> **Примітка:** Навіть із Blueprint, `ENCRYPTION_KEY` потрібно встановити вручну.

---

## 5. Важливі зауваження

### ⚠️ ENCRYPTION_KEY
**Обов'язковий у production.** Якщо не встановити, сервер не запуститься.
Якщо зміните ключ після створення даних — старі API-ключі стануть недоступними.

### 💾 Persistent Disk
SQLite зберігає базу даних у `/app/server/data`. **Без Disk-у всі дані зникнуть**
при кожному новому деплої!

### 🌐 Free Plan обмеження
- **Web Service** "засинає" після 15 хвилин бездіяльності
- Перший запит після сну може займати ~30 секунд (холодний старт)
- **Persistent Disk** не "засинає" — дані зберігаються
- Трафік: 100 ГБ/міс (безкоштовно)

### 🚀 Starter Plan ($7/міс)
- Без сну — завжди онлайн
- 512 MB RAM (замість 512 MB free)

### 📝 Port
Render автоматично встановлює змінну `PORT`. Ваш сервер читає `process.env.PORT`,
тому все працює "з коробки".

---

## Швидкий чеклист

- [ ] Згенеровано `ENCRYPTION_KEY` і додано в Environment Variables
- [ ] Додано `HOST=0.0.0.0` в Environment Variables
- [ ] Додано Persistent Disk з mount path `/app/server/data`
- [ ] Змінні середовища для API-провайдерів (якщо є)
- [ ] Health Check Path встановлено на `/api/ping`
- [ ] Перший вхід виконано через веб-інтерфейс
- [ ] Перший API-ключ додано в дашборді
