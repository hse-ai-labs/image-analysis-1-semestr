# Анализ изображений

Курс по анализу изображений (1 семестр).

## Экзамен

- **Вопросы для студентов:** [`exam/EXAM_QUESTIONS.md`](./exam/EXAM_QUESTIONS.md)
- **Таблица сдачи ДЗ и оценки за экзамен:** [Google Sheets](https://docs.google.com/spreadsheets/d/1nLl5uvxkUq_I5LH_Bc0tSUCZw-6BqqzmKtHUfLGLG84/edit?usp=sharing)

## План лекций

Курс состоит из 13 лекций, разбитых на четыре блока. Слайды появляются в папках `1/`, `2/`, … по мере занятий.

**Блок I. Изображение как сигнал**

| № | Лекция | Слайды |
|---|---|---|
| 1 | Изображение как сигнал и как данные | [L01.pdf](./1/L01.pdf) |
| 2 | Точечные и гистограммные преобразования, цвет | [L02.pdf](./2/L02.pdf) |
| 3 | Свёртка и фильтрация | [L03.pdf](./3/L03.pdf) |
| 4 | Частотная область и многомасштабный анализ | [L04.pdf](./4/L04.pdf) |

**Блок II. Структура изображения**

| № | Лекция | Слайды |
|---|---|---|
| 5 | Градиенты, границы и преобразование Хафа | [L05.pdf](./5/L05.pdf) |
| 6 | Особые точки и локальные дескрипторы | [L06.pdf](./6/L06.pdf) |
| 7 | Геометрия: преобразования, гомография, RANSAC | [L07.pdf](./7/L07.pdf) |
| 8 | Сегментация изображений | [L08.pdf](./8/L08.pdf) |
| 9 | Математическая морфология и анализ формы | [L09.pdf](./9/L09.pdf) |

**Блок III. Признаки и распознавание**

| № | Лекция | Слайды |
|---|---|---|
| 10 | Текстура, глобальные дескрипторы, PCA | [L10.pdf](./10/L10.pdf) |
| 11 | Классическое распознавание и детекция | [L11.pdf](./11/L11.pdf) |

**Блок IV. Обратные задачи и мост к глубокому обучению**

| № | Лекция | Слайды |
|---|---|---|
| 12 | Восстановление как обратная задача | — |
| 13 | От ручных признаков к обучаемым: итоги и мост | — |

## Материалы

### [1. Изображение как сигнал и как данные](./1/)

- **Лекция:** [`L01.pdf`](./1/L01.pdf)
- **Ноутбук семинара:** [`1_seminar_images_arrays.ipynb`](./1/1_seminar_images_arrays.ipynb)
- **Видео лекции:** [Google Drive](https://drive.google.com/file/d/1Im1982rpPLU3s-_yiSKj4Evxg1eNCQqP/view?usp=sharing) (лекции 1–2)

### [2. Точечные и гистограммные преобразования, цвет](./2/)

- **Лекция:** [`L02.pdf`](./2/L02.pdf)
- **Ноутбук семинара:** [`2_seminar_point_hist_color_student.ipynb`](./2/2_seminar_point_hist_color_student.ipynb)
- **Видео лекции:** [Google Drive](https://drive.google.com/file/d/1Im1982rpPLU3s-_yiSKj4Evxg1eNCQqP/view?usp=sharing) (лекции 1–2)
- **Видео семинара:** [Google Drive](https://drive.google.com/file/d/1Qzjf75Q5r8yVLQyzh35k2ri7MlLs6fg8/view?usp=sharing)

### [3. Свёртка и фильтрация](./3/)

- **Лекция:** [`L03.pdf`](./3/L03.pdf)
- **Ноутбук семинара:** [`3_seminar_research.ipynb`](./3/3_seminar_research.ipynb)
- **Видео лекции:** [Google Drive](https://drive.google.com/file/d/1IDORRAhaiXQs47Lmzb6KV9wlXx6Sa4qg/view?usp=sharing)
- **Видео семинара:** [Google Drive](https://drive.google.com/file/d/1QTe19Ltg5KMjIYSHuNT95saOf6F1g5Qc/view?usp=sharing)

### [4. Частотная область и многомасштабный анализ](./4/)

- **Лекция:** [`L04.pdf`](./4/L04.pdf)
- **Ноутбук семинара:** [`04_frequency_multiscale.ipynb`](./4/04_frequency_multiscale.ipynb)

### [5. Градиенты, границы и преобразование Хафа](./5/)

- **Лекция:** [`L05.pdf`](./5/L05.pdf)
- **Повторение (перед лекцией 6):** [`L05_recap.pdf`](./5/L05_recap.pdf)
- **Ноутбук семинара:** [`5_seminar_gradients_edges_hough_student.ipynb`](./5/5_seminar_gradients_edges_hough_student.ipynb)
- **Видео семинара:** [Google Drive](https://drive.google.com/file/d/1SEmX_RXb5ak2HQsFrGyXTzaB2kiVdtaI/view?usp=sharing)

### [6. Особые точки и локальные дескрипторы](./6/)

- **Лекция:** [`L06.pdf`](./6/L06.pdf)
- **Ноутбук практики:** [`L06_features.ipynb`](./6/L06_features.ipynb)
- **Продолжение (лекция 7):** [`7_seminar_geometry_homography_ransac_student.ipynb`](./7/7_seminar_geometry_homography_ransac_student.ipynb)

### [7. Геометрия: преобразования, гомография, RANSAC](./7/)

- **Лекция:** [`L07.pdf`](./7/L07.pdf)
- **Ноутбук семинара:** [`7_seminar_geometry_homography_ransac_student.ipynb`](./7/7_seminar_geometry_homography_ransac_student.ipynb)
- **Задача по желанию:** [`task_seminar_07.zip`](./7/task_seminar_07.zip)

### [8. Сегментация изображений](./8/)

- **Лекция:** [`L08.pdf`](./8/L08.pdf)
- **Ноутбук семинара:** [`8_seminar_segmentation_student.ipynb`](./8/8_seminar_segmentation_student.ipynb)
- **Видео семинара:** [Google Drive](https://drive.google.com/file/d/1uzpxdqHDggL7O90CLVXqMGRepB1QszXr/view?usp=sharing)

### [9. Математическая морфология и анализ формы](./9/)

- **Лекция:** [`L09.pdf`](./9/L09.pdf)

### [10. Текстура, глобальные дескрипторы, PCA](./10/)

- **Лекция:** [`L10.pdf`](./10/L10.pdf)
- **Ноутбук практики:** [`09_texture_descriptors_pca.ipynb`](./10/09_texture_descriptors_pca.ipynb)

### [11. Классическое распознавание и детекция](./11/)

- **Лекция:** [`L11.pdf`](./11/L11.pdf)
- **Ноутбук семинара:** [`11_seminar_recognition_detection.ipynb`](./11/11_seminar_recognition_detection.ipynb)
- **Видео лекции:** [Google Drive](https://drive.google.com/file/d/11JMIOvuajvldurtTfWay_zzIDsAggD_I/view?usp=sharing)
- **Видео семинара:** [Google Drive](https://drive.google.com/file/d/1eSIB0ddtj3Fzn09AA5JyjU8BhuQx-4S5/view?usp=sharing)

## Домашние задания

Всего **3** домашки. Срок сдачи — **до 20 декабря**, формат — Jupyter Notebook (`.ipynb`). Материалы в папке [`hw/`](./hw/).

### [ДЗ 1. Подготовка исторической рукописи к чтению](./hw/1/)

Исследование методов обработки изображений для улучшения читаемости исторического документа: контраст, шум, размытие.

### [ДЗ 2. Сегментация строк исторической рукописи](./hw/2/)

Исследование методов анализа изображений для выделения текстовых строк в исторических документах.

### [ДЗ 3. Поиск рукописной цифры в строке](./hw/3/)

Поиск всех вхождений одной цифры в строке и проверка, как на детектор влияет контраст чернил.

---

*Материалы курса будут появляться в папках `1/`, `2/`, … и `hw/` по мере занятий.*
