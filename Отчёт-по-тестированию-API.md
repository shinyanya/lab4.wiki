# Отчёт по тестированию API (задание 4)

## 🧪 Окружение
- **Mock Server:** Prism 5.0.0 (локальный)
- **URL:** http://localhost:4010
- **Коллекция:** Postman (офлайн-экспорт)

---

## 📋 Тест-кейсы

| № | Эндпоинт | Метод | Тело запроса | Код | Результат | Итог |
|---|----------|-------|--------------|-----|-----------|------|
| 1 | /settings | GET | — | 200 | JSON параметров | ✅ Pass |
| 2 | /settings | PUT | JSON новых параметров | 200 | Обновлённые значения | ✅ Pass |
| 3 | /video/sources | GET | — | 200 | Массив источников | ✅ Pass |

---

## 📸 Скриншоты

### 1. Запуск Prism (терминал)
![Prism Start](prism_start.png)

### 2. Postman Runner (итоги)
![Postman Runner](postman_runner.png)

### 3. Пример запроса/ответа
![Request-Response](request_response.png)

---

## 📦 Файлы
- [LaneDetect.postman_collection.json](LaneDetect.postman_collection.json) — импортируйте в Postman
- [openapi.yaml](../swagger/openapi.yaml) — спецификация API

---
✅ **Все тесты пройдены. Mock Server работает корректно.**