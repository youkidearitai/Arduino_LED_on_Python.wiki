# ブレッドボードを動かしてみましょう

台と平行にブレッドボードをおさえながら動かしてみましょう。そうすると緑とオレンジのグラフが波を打つとおもいます。これはx軸とy軸との波です。波打ってますか！？波。ウェーブに乗りましょう。世の中のウェーブに乗るのも大切ですね。

## なぜこんな形の波を打つのでしょうか

そういえば、加速度ってなんで逆の方向に波を打つのでしょうか。ぼくは素朴に「動かしたあと加速度があがってそのままさがる」と思っていました。しかし、実際には「動かしたあと加速度があがってさがったらマイナスの加速度が発生した」でした。

これはいったいどういうことなのでしょう。

そこで出てくるのが「負の加速度」です。車でもなんでもブレーキをかけると速度が減ります。「減速」ともいいますが、言い方を変えると「マイナスの加速」ともいえます。つまりそういうことです。

マイナスの加速によって減速し、最終的に速度がゼロになるというわけですね。

### プログラムで検知してみよう

加速度から方向を検知してみましょう。そうすることでどの方向へ行くかわかるかもしれません。簡単にアルゴリズムを考えてみました。一番大きい加速度と一番小さい加速度をとって、大きくなった加速度と小さくなった加速度の出た順から方向を求めてみました。「x move」「y move」と出るはずです。

__たまに間違えます。__そんな程度のアルゴリズムです。

[graph_socket.html](https://github.com/youkidearitai/Arduino_LED_on_Python/blob/version4/graph_socket.html)を修正します。

    // 加速度からどの方向で動いているのか求める関数
    function direction(key) {
        var point = points[key].slice(-20);
        var max = 400, min = 260;
        var max_key = 0, min_key = 0;
        for (var i = 0; i < point.length; i++) {
            if (point[i] > max) {
                max_key = i;
                max = point[i];
            }
            if (point[i] < min) {
                min_key = i;
                min = point[i];
            }
        }
        // しきい値よりも小さいブレだったらfalseを返却する
        if (min >= 260 && max <= 400) {
            return false;
        }
        // maxとminのキーを比較して、大きい方がプラス、小さいほうがマイナスとする
        return max_key - min_key;
    }

socket.onmessageのメソッドを変更します。

    socket.onmessage = function(e) {
        var values = JSON.parse(e.data);
        update(values[1], 'x');
        update(values[2], 'y');
        update(values[3], 'z');
        stage.selectAll(".fourtext").remove();
        textUpdate(values[1], 30, 30);
        textUpdate(values[2], 30, 50);
        textUpdate(values[3], 30, 70);
        var x_move = direction('x');
        if (x_move !== false) {
            textUpdate(x_move > 0 ? "x move: +" : "x move: -", 400, 30);
        } else {
            textUpdate("no x move", 400, 30);
        }
        var y_move = direction('y');
        if (y_move !== false) {
            textUpdate(y_move > 0 ? "y move: +" : "y move: -", 400, 50);
        } else {
            textUpdate("no y move", 400, 50);
        }
    };

## 分度器作ってみるか

さて、加速度センサーは重力からの加速を受けているためZ軸には常に1gの加速がかかっています。これを応用するとなんか分度器が作れそうです。

### 三角関数

ここで出てくるのが三角関数です。sin、cos、tanの三角関数です。が、今回使うのはアークタンジェントです。atanです。三角関数というのは、とりあえずベクトルでもなんでも直角三角形が引ければとある点からとある点までの距離が測れたり、さらなる応用を加えれば機械学習であれば「これを買ったのならばこっちもおすすめです」といったシステムを構築できたりするため、結構重要なのです。

というわけで、アークタンジェントを使った分度器です。

[graph_socket.html](https://github.com/youkidearitai/Arduino_LED_on_Python/blob/version5/graph_socket.html)にコードを追加します。

    // 角度を求める関数
    function degress(x, z) {
        // x軸とy軸に対してなにも加速させてない時のデフォルト値
        var xy_base = 1.65 / (5 / 1024);
        // z軸に対してなにも加速させてない時のデフォルト値
        var z_base = 2.31 / (5 / 1024);
        // アークタンジェントを求める
        var radian = Math.atan2(x - xy_base, z - z_base);
        // ラジアンから角度へ変更し、値を0から360になるように調整
        return radian * (180 / Math.PI) + 180;
    }

socket.onmessageメソッドに以下を追加します。

        textUpdate(degress(values[1], values[3]), 200, 30);
        textUpdate(degress(values[2], values[3]), 200, 50);

ちなみに、三角関数で使うのは角度ではなくラジアンです。ラジアンとは角度と同じく角の大きさを測る単位です。コンピューターではラジアンが使われます。その理由は、角度よりもラジアンのほうが例えば45度斜めの線を引きたい時のx座標とy座標を求めるのが楽なためです。ラジアンなら掛け算すればいいだけですし。

### この分度器の弱点

この分度器の弱点は、重力への加速を利用して角度を求めようとしています。ということは、別の加速が発生すると簡単にズレます。ここは流石にぼくじゃムリだ＞＜；ロボット工学といった知識がないとむずいです。

## さらなる発展・ベクトルを使う

加速度からベクトルを取って、ベクトルの減算をつかうなりすればロボット制御やゲームプログラミングにつかえますし、是非ベクトルを勉強してもらいたいですね。

### まとめ

何はともあれ、今回ではプログラミングや工学的な知識に物理と数学がいかに大切かわかってもらえたら嬉しいデス（ぼくの数弱っぷりと学のなさが露呈したともいえますね；；）。