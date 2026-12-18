# Данные для практики «От свёрток к ЭКГ»

В файле **cnn_ecg_data.npz** лежат учебные изображения и короткие фрагменты открытых записей ЭКГ. Файл загружается из Python через NumPy с параметром `allow_pickle=False`.

- Фотография чашки Rachel Michetti и фотография Chelsea Stefan van der Walt. Обе фотографии распространяются на условиях CC0 и входят в набор примеров [scikit-image](https://scikit-image.org/docs/stable/api/skimage.data.html). Карты границ кошки вычислены из фотографии Chelsea.
- George Moody и Roger Mark. Фрагменты первого канала MLII и метки сокращений из записей 119 и 208. [MIT-BIH Arrhythmia Database v1.0.0](https://doi.org/10.13026/C2F305).
- George Moody и Roger Mark. Фрагменты электродной помехи из записи em и фрагмент зашумлённой ЭКГ из записи 119e06. [MIT-BIH Noise Stress Test Database v1.0.0](https://doi.org/10.13026/C2HS3T).

Обе базы PhysioNet распространяются по [Open Data Commons Attribution License v1.0](https://opendatacommons.org/licenses/by/1-0/).
