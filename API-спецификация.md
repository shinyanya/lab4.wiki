# API спецификация проекта «Распознавание полос движения»

## 📋 Эндпоинты (кратко)
| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/video/sources` | Получить список видеоисточников |
| POST | `/video/upload` | Загрузить видеофайл |
| GET | `/video/{id}/detect` | Получить результаты распознавания |
| GET | `/settings` | Получить настройки алгоритма |
| PUT | `/settings` | Обновить настройки |
| GET | `/logs` | Получить логи распознавания |
| GET | `/logs/{id}` | Получить детали лога |

## 🔧 Параметры настройки (Settings)
- `canny_threshold1` (integer) — нижний порог Canny
- `canny_threshold2` (integer) — верхний порог Canny
- `hough_threshold` (integer) — порог преобразования Хафа
- `hough_min_line_length` (integer) — минимальная длина линии
- `hough_max_line_gap` (integer) — максимальный разрыв между линиями
- `roi_points` (array) — координаты области интереса (JSON)
