- Получаем df_rus.csv на основе hardcoded.po (пока остается версия из df-translate-hook, инструменты для удобной конвертации еще нужно допилить)
- Патчим с помощью [df-translate-hook](https://github.com/dfint/df-translate-hook/releases)
- Добавляем файл interface.txt (нужен для ввода текста с кириллицей)
- Накатываем текста во внешних файлах с помощью [df-translation-client](https://github.com/dfint/df-translation-client) (на первой вкладке скачиваем, на третьей вкладке накатываем).
- Добавляем актуальную версию пакета [changetext](https://github.com/dfint/changetextpy_script/releases)
- Во всех файлах init.txt приводим настройки в к `Print Mode: 2D`, `TrueType: yes`
- Добавляем кириллические графические шрифты для отображения кириллицы в режиме вывода `Print Mode: TWBT`
...