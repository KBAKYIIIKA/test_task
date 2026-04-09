## Подход

Для каждой пары (top→door2, bottom→door2) вычисляется одна глобальная матрица гомографии по всем обучающим точкам соответствий. Оценка — методом RANSAC.

## Структура
solution/
├── train.ipynb # обучение: вычисляет и сохраняет H_top.npy, H_bottom.npy
├── predict.ipynb # содержит predict(x,y,source) и predict_val()
├── eval.ipynb # валидация: считает MED, сохраняет results.json
├── requirements.txt # зависимости
└── artifacts/ # создаётся при обучении
├── H_top.npy
└── H_bottom.npy

## Воспроизведение

### 1. Установка зависимостей

```bash
pip install -r requirements.txt


### 2. Обучение
Выполните все ячейки train.ipynb.
Он использует ../split.json и папки ../train, ../val.
Результат — папка artifacts/ с матрицами гомографий.


### 3. Оценка на валидационном сплите

Запустите eval.ipynb.
Он выведет MED (Median Euclidean Distance) для top→door2 и bottom→door2, а также сохранит:

results.json – краткий отчёт (MED и количество точек)

val_predictions.json – детальные предсказания для всех точек

Пример вывода:

top→door2: MED = 2.34 px  (точек: 1034)
bottom→door2: MED = 2.18 px  (точек: 970)

### 4. Использование predict

Из predict.ipynb можно:

Предсказать одну точку:

from predict import predict
x_door2, y_door2 = predict(743.96, 524.59, "top")
Оценить MED на валидации:

med = predict_val("top")
print(f"MED = {med:.2f} px")
Получить все предсказания и ошибки:

med, errors, src, dst, pred = predict_val("top", return_all=True)