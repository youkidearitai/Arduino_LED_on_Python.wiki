# モジュールを動的に切り替えよう

前回でLEDの動作をPythonで制御できるようになったとは言ったものの、モジュールを変えるたびにプログラムを止めてコメントアウトしてコメントを外して…とか繰り返すのめんどいと思いませんか？

    #p = printer.Printer()
    p = on_off.OnOff()
    #p = random_write.RandomWrite()
    #p = hundred_push.HundredPush()

Arduino側で機能を切り替える用にボタンをもう一つ作って、この悩みを解消してみましょう。

## 回路図

![](https://raw.githubusercontent.com/youkidearitai/Arduino_LED_on_Python/master/images/Arduino-part-2-bread-board.png)

ただ単純に、タクトスイッチを一つ増やしただけです。

## プログラムの変更

機能を切り替えるために、PythonとArduinoのプログラムを両方書き換えます。まずはArduino側から。

### Arduino button\_read.ino

先頭の\#defineに一行追加します。タクトスイッチの入力用に。

    #define CHANGEMODE 10

setup関数も追加します。タクトスイッチの入力に10番ピンを使います。

    pinMode(CHANGEMODE, INPUT);

そうすると、以下のようになります。

    #define IN 3
    #define LED 9
    #define CHANGEMODE 10

    void setup() {
      // put your setup code here, to run once:
      pinMode(IN, INPUT);
      pinMode(CHANGEMODE, INPUT);
      pinMode(LED, OUTPUT);
      Serial.begin(9600);
    }

loop関数にもコードを加えます。機能を切り替えるタクトスイッチの入力を受け付けます。

    int changeStat = digitalRead(CHANGEMODE);
    static int old_changeStat = LOW;

ボタンが押されたら、「change」という文字列を出力させて、Python側へ伝えます。

    if (changeStat == HIGH && old_changeStat == LOW) {
        Serial.println("change");
    }
    old_changeStat = changeStat;

### Python reporter.py

まず、以下の行を配列（Pythonではリスト）に書き換えちゃいます。

    #p = printer.Printer()
    p = on_off.OnOff()
    #p = random_write.RandomWrite()
    #p = hundred_push.HundredPush()

これを、リストに。

    modes = [
        on_off.OnOff(),
        random_write.RandomWrite(),
        hundred_push.HundredPush(),
        printer.Printer()
    ]
    mode = 0
    p = modes[mode]

「change」という入力を受け付けたら、変数pを次の機能へ切り替えます。リストの最後でボタンを押したら、一番最初の機能にもどります。

        if line == "in\r\n":
            # このブロックと呼ばれる部分は変更しない
        elif line == "change\r\n":
            # モードチェンジするボタンを押した！
            mode = (mode + 1) % len(modes)
            p = modes[mode]
            print("モードをチェンジ!: {0}".format(p.mode()))
 
各機能を司るclassに対して、modeというメソッドを追加します。例としてon\_off.pyを見てみましょう。

    def mode(self):
        return "ON/OFFモード"

こんな感じで、切り替えたら「モードをチェンジ!: ON/OFFモード」と表示されるようになります。hundred\_push.pyなら

    def mode(self):
        return "100回のうち1回"

となりますし、random\_write.pyなら、

    def mode(self):
        return "ランダム"

ですかね。returnでは文字列を返しますが、文字列はわかりやすいものであれば自由です。printer.pyも同じようにやってみましょう。

# できましたか！？

できたら、ArduinoとPCをUSBでつなぎ、Pythonのプログラムを実行してみましょう。

    $ python reporter.py

以下のように、いつもどおりにタクトスイッチを押すとLEDがチカチカ光るけど、機能変更のタクトスイッチを押したら機能が変わりましたかね？

    $ python reporter.py
    ON/OFFモード
    Lチカ!!: on
    Lチカ!!: off
    Lチカ!!: on
    Lチカ!!: off
    Lチカ!!: on
    Lチカ!!: off
    Lチカ!!: on
    Lチカ!!: off
    モードをチェンジ!: ランダム
    Lチカ!!: 1
    Lチカ!!: 2
    Lチカ!!: 3
    Lチカ!!: 4
    Lチカ!!: 5
    Lチカ!!: 6
    Lチカ!!: 7
    Lチカ!!: 8
    Lチカ!!: 9
    Lチカ!!: 10
    Lチカ!!: 11
    Lチカ!!: 12
    Lチカ!!: 13
    Lチカ!!: 14
    Lチカ!!: 15
    Lチカ!!: 16
    Lチカ!!: 17
    Lチカ!!: 18
    Lチカ!!: 19
    Lチカ!!: 20
    モードをチェンジ!: 100回のうち1回
    0
    1
    2
    3
    4
    5
    6
    7
    8
    Lチカ!!: in
    モードをチェンジ!: 入力された内容を出力
    Lチカ!!: in
    Lチカ!!: in
    Lチカ!!: in
    Lチカ!!: in
    Lチカ!!: in

こうすることで、機能がプログラムを実行中に切り替えることができました。実は、ここまでこれた皆さんはなんとすごいことしてます！

## オブジェクト指向

クラスを定義して、そのクラスたちに共通してmodeというメソッドで機能の説明を行い、pushというメソッドで具体的な処理（LEDをつけるか消すか）をArduinoに対して命令しました。

すなわち、「クラス」によって「カプセル化」を行い、「振る舞い」をクラスによって切り替えたといえます。これを「オブジェクト指向」といいます。

「カプセル化」とは具体的な部分を隠すことをいい、「振る舞いを切り替える」ことを「多態性（ポリモーフィズム）」といいます。「カプセル化」と「多態性」は、オブジェクト指向に必要な考え方のひとつなのです。

さらなる機能の追加・変更があったとしても、カプセル化を済ませているのならば、多態性によってある程度の変更に耐えることができます。これに更にボタンを押したらツイートさせるなんてこともできるわけですね。

「ある程度」といったのにも理由があります。オブジェクト指向プログラミングは綿密な計画のもとに組まなければならないからです。たとえば、これでいえば、LEDの光の強さを調整したいという要望に応えることができません。今回はこの部分は切り捨てました。複雑になっちゃってわかりづらくなると思ったためです。

そこら辺はうまく塩梅を調節できるようになって下さい。それではまたばいなり〜

