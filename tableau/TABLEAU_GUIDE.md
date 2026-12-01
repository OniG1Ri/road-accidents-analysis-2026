# Швидка інструкція: збірка дашборда в Tableau Public (5 хвилин)

1. Відкрийте **Tableau Public** (десктоп або веб-версія) → натисніть **Connect to Data → Text File** і завантажте `data/processed/road_accidents_clean.csv`.
2. Додайте другий файл `data/raw/regions_info.csv` і поєднайте його (Relationship) за полем `Region = Region`.
3. Створіть 4 аркуші (Worksheets):
   - **Аркуш 1 (Динаміка):** `Columns` = `MONTH(Date)` (безперервний), `Rows` = `COUNT(Accident_ID)`. Тип: Line.
   - **Аркуш 2 (Регіони):** `Rows` = `Region`, `Columns` = `COUNT(Accident_ID)`. Сортування за спаданням.
   - **Аркуш 3 (Причини):** `Rows` = `Cause`, `Columns` = `COUNT(Accident_ID)`, `Color` = `AVG(Is_Severe_Or_Fatal)`.
   - **Аркуш 4 (Матриця ризиків):** `Rows` = `Road_Type`, `Columns` = `Time_Period`, `Color` = `AVG(Is_Severe_Or_Fatal)`, `Text` = `AVG(Is_Severe_Or_Fatal)` (формат %). Тип: Square (Heatmap).
4. Створіть **Dashboard**, перетягніть усі 4 аркуші, додайте фільтри **Year**, **Region**, **Weather** (Apply to All Using This Data Source) та увімкніть **Use as Filter** на аркушах «Регіони» та «Причини».
5. Натисніть **Publish / Save to Tableau Public**, скопіюйте посилання та вставте його в розділ 4.2 пояснювальної записки.
