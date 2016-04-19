# 平均を求めましょう

SQLというデータベース言語の得意とするところとして、統一された集合を処理することにあります。平均を求めるとなったらかなり得意です。なのでやってしまいましょう。

    sqlite> SELECT strftime("%H:%M", created) as min, AVG(temperature) as avg FROM temperature GROUP BY min;
    20:51|19.6010668505747
    20:52|19.5898420000001

これは一体どういうことでしょうか…前回でのSELECT文では、約一秒ごとにデータが保存されていっていましたから、そのまま出てきました。しかし、今回は「一分ごとに平均温度が出る」ようになりました。

## GROUP BY と AVG関数

GROUP BY minによって、同じものはmin一行にまとめられます。そして、AVG(temperature)によって、まとめた行の平均が出てきます。集計関数には他にも以下の様なものがあります。もっとあります。

+ COUNT
+ SUM
+ MIN
+ MAX

# ビジュアライゼーションしましょうか

データを出力するようにしますか。またHTTPサーバーを作りましょう。今回はリアルタイムである必要性はないと思ったので、そのまま作ってしまいます。必要なら作ってください。

+ [サーバーのプログラム](https://raw.githubusercontent.com/youkidearitai/Arduino_LED_on_Python/master/section7/temperature_server.py)
+ [テンプレート](https://raw.githubusercontent.com/youkidearitai/Arduino_LED_on_Python/master/section7/temperature_template.html)


## HTTPサーバー

一旦トップページを表示させたら、d3.jsで今日の平均気温を投げてjsonで返してグラフを表示させます。こうしたAPIを設計するのは結構骨が折れますね。どういうデータをどのように提供するのかを計画建てることが必要になるとおもいます。

## グラフ

今回は1440回ループさせてますが、これは1分ごとにデータがあるかないかを検索してます。あった場合にはそれを表示して、なかったら25.0をグラフに書き込みます。ホントは色分けできたほうがいいのでしょうけどね。



