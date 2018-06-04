# DISCORD 連携機能の使い方
DISCORD 連携機能を使用するとサウンドを DISCORD のメンバに聞かせたり、スペスペのアラートを DISCORD のテキストチャットとして通知することができます。  

#### しかし・・・
サウンドの通知はAPIによる通知よりも仮想サウンドミキサなどを使用してデバイスドライバレベルで DISCORD 等の音声チャットに通知するほうが安定的です。レイド等でのタフな環境での使用の際にはサウンドは仮想サウンドミキサ、テキストはAPI連携といった形で使い分けることをオススメします。

## DISCORD BOT の設定
DISCORD への通知は BOT を通じて行います。下記の手順で DISCORD の BOT を作成、登録します。

1. Permission Helper ウィンドウを開く
![step1](./images/discord1.png)

2. My Apps をクリックする
![step2](./images/discord2.png)

3. New App をクリックして新しい DISCORD App を作る
![step3](./images/discord3.png)

4. BOT の名前を登録する
![step4](./images/discord4.png)
ここで設定した名前が BOT の DISCORD 上で表示される名前になります。わかりやすい名前をつけましょう。

5. BOT User を作る
![step5](./images/discord5.png)

6. 作った App に与えられた Client ID を控える
![step6](./images/discord6.png)

7. 作った App の Token を控える
![step7](./images/discord7.png)

8. BOT を チャットサーバに招待する
![step8](./images/discord8.png)
先程控えた Client ID を Permission Helper ウィンドウに貼り付けて [GRANT PERMISSION] をクリックする

![step8a](./images/discord8a.png)
ブラウザが開くので BOT をサーバに追加する

9. Token を設定してサーバに接続する
![step9](./images/discord9.png)
先程控えた Token を TTSYukkuri に設定して Connect をクリックする。  
成功すると下記のようなログと出力されサーバに接続します。  

* Text Channel  
スペスペ等からテキストでの通知を送信する先のテキストチャンネルを選択します。[Ping!] ボタンでテキスト通知をテストできます。

* Voice Channel  
サウンド通知を送信する先のボイスチャンネルを選択します。選択したら Join をクリックして BOT をボイスチャンネルに参加させます。  
[Auto Join] にチェックを入れると次回以降、起動時に自動的にボイスチャンネルに参加します。

## TTSYukkuri 本体の設定
![Yukkuri](./images/discord10.png)
再生デバイスとして [Use Discord] を選択します。[Use Discord] を再生デバイスとして選択されている場合、TTSYukkuri で再生されるサウンドが DISCORD のボイスチャンネルに送信されます。  

## スペスペの設定
![SST](./images/discord11.png)
前述の TTSYukkuri の設定だけですべてのサウンド通知は DISCORD に送信されるようになります。サウンドだけではなくテキストでも通知を送りたいときに ON にします。

* Notify to Discord  
ログにマッチしたときに DISCORD にテキスト通知を送ります。  
スペル名 リキャスト時間  
の形式で通知されます。

* Also completion  
完了時にも DISCORD にテキスト通知を送るか否か。  
スペル名 [Ready|Over]  
の形式で通知されます。


