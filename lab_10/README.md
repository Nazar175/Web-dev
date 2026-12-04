# Акустична варта — серверна частина (Node.js + Express)

Простий навчальний REST API для сенсорів шуму. Дані поки зберігаються в масиві `src/data/sensors.js`, без бази даних.

## Структура

```text
acoustic-watch-server/
├── src/
│   ├── data/
│   │   └── sensors.js
│   └── server.js
├── .gitignore
├── package.json
└── package-lock.json
```

## 1. Встановлення

Відкрийте термінал у папці `acoustic-watch-server` і виконайте:

```bash
npm install
```

## 2. Локальний запуск

Для розробки:

```bash
npm run dev
```

Або звичайний запуск:

```bash
npm start
```

У терміналі має з'явитися повідомлення `Server is running on port 3000`.

## 3. Перевірка маршрутів

Відкрийте адреси у браузері:

- `http://localhost:3000/` — перевірка роботи сервера;
- `http://localhost:3000/api/sensors` — список усіх сенсорів;
- `http://localhost:3000/api/sensors/1` — сенсор з ID 1;
- `http://localhost:3000/api/sensors/999` — помилка 404, сенсор не знайдений.

Щоб зупинити сервер у терміналі, натисніть `Ctrl + C`.

## 4. Додавання в наявний GitHub-репозиторій

Скопіюйте папку `acoustic-watch-server` в корінь вашого попереднього репозиторію `web-programming`. Не створюйте новий репозиторій, якщо попередній ще доступний.

У корені репозиторію виконайте:

```bash
git add .
git commit -m "Add Node.js Express server"
git push
```

Переконайтеся, що папка сервера містить `package.json`, `src/` і `.gitignore`. Не завантажуйте `node_modules`.

## 5. Розгортання на Render

1. Увійдіть на https://render.com і відкрийте Dashboard.
2. Натисніть **New → Web Service**.
3. Підключіть існуючий GitHub-репозиторій `web-programming`.
4. Якщо сервер лежить у підпапці, вкажіть **Root Directory**: `acoustic-watch-server`.
5. Runtime / Language: **Node**.
6. Build Command: `npm install`.
7. Start Command: `npm start`.
8. Compute Plan: **Free** (якщо доступний у вашому акаунті).
9. Натисніть **Create Web Service** та дочекайтеся успішного Deploy.

Render сам передає змінну `PORT`. У коді вже використано `process.env.PORT || 3000`.

## 6. Перевірка після розгортання

Підставте власний домен Render замість `YOUR-SERVICE`:

- `https://YOUR-SERVICE.onrender.com/`
- `https://YOUR-SERVICE.onrender.com/api/sensors`
- `https://YOUR-SERVICE.onrender.com/api/sensors/1`
- `https://YOUR-SERVICE.onrender.com/api/sensors/999`

Безкоштовний сервіс Render може засинати після періоду без запитів. Перший запит після простою може завантажуватися довше.

## Реалізовано

- Node.js-проєкт з `package.json`;
- Express-сервер;
- масив із п'яти тестових сенсорів;
- `GET /`, `GET /api/sensors`, `GET /api/sensors/:id`;
- використання `req.params.id`;
- відповіді JSON і HTTP 404 для невідомого ID;
- порт із `process.env.PORT`;
- npm-команди `start` та `dev`;
- `.gitignore` для `node_modules` та `.env`.
