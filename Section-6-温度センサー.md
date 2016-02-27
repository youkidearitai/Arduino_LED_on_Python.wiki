# 室温を測りましょう

温度を測りましょう。[LM61CIZ](http://akizukidenshi.com/catalog/g/gI-02726/)をつかいます。

## 温度センサーのしくみ

簡単にいえば、温度によって抵抗値がかわる抵抗をはさむことで温度を電圧として取り出せるようにしたものなのです。

## 温度センサーとつなげましょう

Arduinoと温度センサーをつなげましょう。つなげてA0からanalogRead(0)すると、なんか値が取り出されたとおもいます。指でセンサーを触れると、だんだんと数値が上がっていくのがわかりますかっ！？

### 温度を測るにはどうしたらよいでしょう

さて、LM61CIZのデータシートを読んでみましょう。10mVで摂氏1度あがります。摂氏0度のとき600mVとのことです。ArdinoのanalogRead(0)は1023で5Vになります。0で0Vです。…さて、温度を測るにはどうしましょうか。

## シリアル通信で温度を確認しましょう

計算式を記述した[lb61ciz.ino](https://github.com/youkidearitai/Arduino_LED_on_Python/blob/master/section6/lm61ciz.ino)をマイコンボードに書き込んでみましょう。Arduinoのシリアルモニタから、きちんと温度がコンソールにでました？それならよかった。

# 温度をデータベースに保存しましょう

温度が測れるだけでも十分素晴らしいと思いますが、データベースに入れてみましょう。

## SQLite3を使います

SQLite3を使います。単一のファイルで複数のテーブルを利用できることから、組み込みアプリケーションとか、Androidのアプリケーションに使われることが多く、重宝されます。

### テーブルを作成する

リレーショナル（関係）データベースにおいておそらく重要な考えはテーブル（表）です。とあるひとつの概念をひとつのデータをテーブルにまとめ、ほかの概念によってまとめられたテーブルとの結合を行うことができます。

難しいですね。ぼくも書いててわからなくなりました。とりあえずクエリを使って作成しましょう。

[SQLファイルはこちら](https://github.com/youkidearitai/Arduino_LED_on_Python/blob/master/section6/create_temperature_table.sql)

    $ sqlite3 temperature_sensor.sqlite
    SQLite version 3.10.2 2016-01-20 15:27:19
    Enter ".help" for usage hints.
    sqlite> CREATE TABLE temperature(id INTEGER PRIMARY KEY, temperature REAL, created DATE);
    sqlite> .tables
    temperature
    sqlite> .schema temperature
    CREATE TABLE temperature(id INTEGER PRIMARY KEY, temperature REAL, created DATE);
    sqlite>

このクエリによって、測った温度を記録できるテーブルtemperatureができました。temperatureという__列__に温度を入れていきます。createdという__列__には入れた時刻をいれます。

## PythonとArduinoをつなぐ

[temperature\_sensor.py](https://github.com/youkidearitai/Arduino_LED_on_Python/blob/master/section6/temperature_sensor.py)にて、PythonとArduinoをシリアル通信でつなぎます。

### temperutureテーブルへの保存

ついでにSQLiteで作ったtemperatureテーブルへ保存するためのプログラムも書いてしまいます。終わったら実行してみましょう。温度が表示されているとおもいます。

    $ python temperature_sensor.py

もう一つシェルを開いてsqlite3コマンドで記録を見てみましょう。データを閲覧するときはSELECT文を使います。（もしかすると書き込みと衝突してErrorが出るかもしれませんが、ここでは気にしない）

    sqlite> SELECT * FROM temperature LIMIT 10;
    1|20.078123|2016-02-10 20:51:51
    2|19.589842|2016-02-10 20:51:51
    3|19.589842|2016-02-10 20:51:51
    4|19.589842|2016-02-10 20:51:51
    5|19.589842|2016-02-10 20:51:51
    6|19.589842|2016-02-10 20:51:51
    7|19.589842|2016-02-10 20:51:51
    8|19.589842|2016-02-10 20:51:51
    9|19.589842|2016-02-10 20:51:52
    10|19.589842|2016-02-10 20:51:52

## ある程度待ちましょう

一日（一晩）待って時間別の平均気温を求めたいとおもいます。それではこれで。