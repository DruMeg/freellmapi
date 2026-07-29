# FreeLLMAPI на Fly.io

Fly.io дає **безкоштовно**:
- 3 віртуальні машини **без сну** (24/7)
- 3 GB постійного сховища Volumes — для SQLite 👈
- 160 GB трафіку/міс
- Безкоштовний SSL (HTTPS)

---

## 1. Встановіть flyctl

```powershell
# PowerShell (адмін):
powershell -Command "iwr https://fly.io/install.ps1 -useb | iex"
```

Перевірте: `flyctl version`

## 2. Згенеруйте ключ шифрування

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**Збережіть цей ключ!**

## 3. Деплой (покроково)

```bash
# Увійдіть (відкриється браузер)
flyctl auth login

# Перейдіть у проєкт
cd C:\projects\freellmapi

# Запустіть launch — створіть додаток на Fly.io
flyctl launch --no-deploy
```

Коли запитає:
- **App Name**: `freellmapi` (або інше унікальне ім'я)
- **Region**: `ams` (Amsterdam — найближче до України)
- **Override config?**: `No` (залиште наш fly.toml)

```bash
# Додайте секретні змінні
flyctl secrets set ENCRYPTION_KEY=ваш_64-символьний_ключ
flyctl secrets set HOST=0.0.0.0

# Створіть постійне сховище (1 GB)
flyctl volumes create freellmapi_data --size 1 --region ams

# Задеплойте! 🚀
flyctl deploy

# Відкрийте додаток
flyctl open
```

## 4. Перший вхід

1. Відкрийте `https://freellmapi.fly.dev` у браузері
2. Створіть перший акаунт
3. Якщо з іншого пристрою — гляньте логи для setup code:
   ```bash
   flyctl logs | grep "Setup code"
   ```

## 5. Корисні команди

| Команда | Опис |
|---------|------|
| `flyctl logs` | Логи в реальному часі |
| `flyctl status` | Статус |
| `flyctl deploy` | Оновити після змін коду |
| `flyctl secrets set KEY=VAL` | Додати змінну |
| `flyctl volumes list` | Список сховищ |
| `flyctl open` | Відкрити в браузері |

## 6. Важливо!

- **Volume створіть ДО першого деплою** — інакше база зникне
- **ENCRYPTION_KEY обов'язковий** — без нього сервер не запуститься
- Якщо зміните ключ після запуску — старі API-ключі стануть недоступні
- Для автоматичного деплою з GitHub — налаштуйте GitHub Actions
