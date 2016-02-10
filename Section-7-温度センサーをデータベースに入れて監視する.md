+ SQLiteで保存したデータを平均化して取得する
    + GROUP BY strftime("%H")
    + <https://www.sqlite.org/lang_datefunc.html>
+ 保存したデータをd3.jsを使ってビジュアル化する

テーブルを作る

    CREATE TABLE temperature(id INTEGER PRIMARY KEY, temperature REAL, created DATE);

分ごとの平均気温を求める

    SELECT strftime("%H:%M", created) as min, AVG(temperature) as avg FROM temperature GROUP BY min;
    20:51|19.6010668505747
    20:52|19.5898420000001