# Инструкция по развертыванию на Vercel

## Быстрый старт

### Вариант 1: Через Vercel CLI (рекомендуется)

1. **Установите Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **Войдите в аккаунт Vercel:**
   ```bash
   vercel login
   ```

3. **Разверните проект:**
   ```bash
   cd Ai_consult
   vercel
   ```
   
   При первом развертывании Vercel задаст несколько вопросов:
   - Set up and deploy? **Yes**
   - Which scope? Выберите ваш аккаунт
   - Link to existing project? **No** (для первого раза)
   - Project name? **ai-consult** (или любое другое)
   - Directory? **./** (текущая директория)
   - Override settings? **No**

4. **Для продакшн развертывания:**
   ```bash
   vercel --prod
   ```

### Вариант 2: Через GitHub

1. **Создайте репозиторий на GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/ai-consult.git
   git push -u origin main
   ```

2. **Разверните на Vercel:**
   - Перейдите на [vercel.com](https://vercel.com)
   - Нажмите "Add New Project"
   - Импортируйте ваш GitHub репозиторий
   - Vercel автоматически определит настройки
   - Нажмите "Deploy"

## Структура для Vercel

Проект настроен следующим образом:

- **`api/index.js`** - Serverless функция Express для обработки всех запросов
- **`vercel.json`** - Конфигурация маршрутов и сборки
- **`public/`** - Статические файлы (HTML, CSS, JS)

## Переменные окружения

Если нужны переменные окружения:

1. В Vercel Dashboard: Settings → Environment Variables
2. Или через CLI:
   ```bash
   vercel env add VARIABLE_NAME
   ```

## Проверка локально

Для проверки работы перед развертыванием:

```bash
npm install
npm run dev
```

Сайт будет доступен на http://localhost:3000

## Обновление после изменений

После внесения изменений:

```bash
git add .
git commit -m "Update"
git push
```

Vercel автоматически пересоберет и развернет проект.

Или через CLI:
```bash
vercel --prod
```

## Проблемы и решения

### Ошибка: "Cannot find module"
Убедитесь, что все зависимости указаны в `package.json` и выполните:
```bash
npm install
```

### Статические файлы не загружаются
Проверьте, что файлы находятся в папке `public/` и пути в HTML правильные (начинаются с `/`).

### SPA routing не работает
Убедитесь, что в `api/index.js` есть обработчик для всех маршрутов:
```javascript
app.get('*', (_req, res) => {
  res.sendFile(path.join(publicDir, 'index.html'));
});
```

