<!-- リンクの定義 -->
[ブログ]: https://www.anoyetta.com
[Hojoring]: https://github.com/anoyetta/ACT.Hojoring
[Discord]: https://discord.gg/n6Mut3F
[OverlayPlugin]: https://github.com/ngld/OverlayPlugin
[Kagerou]: https://github.com/hibiyasleep/kagerou
[Ikegami]: https://github.com/hibiyasleep/ikegami
[Kagami]: https://github.com/anoyetta-academy/kagami
<!-- 本編 -->
# ***Hojoring FAQ***

## ～ 始めに ～
補助輪(Hojoring)に関するFAQです。  
こちらに解決手段がないか確認して、無ければ各種問い合わせ手段を用いて連絡して下さい。

## ～ もくじ ～

* Hojoring について
  - [セットアップ手順はありますか](#セットアップ手順はありますか)
  - [Final Fantasy XIV に対する Hojoring の対応範囲は](#Final-Fantasy-XIV-に対する-Hojoring-の対応範囲は)
  - [Hojoringの設定ファイルはどこにありますか](#Hojoringの設定ファイルはどこにありますか)
  - [Hojoringの設定ファイルを一括でバックアップする機能はありますか](#Hojoringの設定ファイルを一括でバックアップする機能はありますか)

* 関連プラグインについて
  - [ravahn/FFXIV_ACT_Plugin](#ravahnFFXIV_ACT_Plugin)
  - [ngld/OverlayPlugin](#ngldOverlayPlugin)

* 動作不良が確認されているプラグイン 
  - [RainbowMage/OverlayPlugin](#RainbowMageOverlayPlugin) 
  - [Elysia-ff/FFXIV_RotationHelper](#Elysia-ffFFXIV_RotationHelper) 

* トラブルシューティング
  - [FFXIVのアップデートが入ってACTやHojoringが動作しなくなった](#FFXIVのアップデートが入ってACTやHojoringが動作しなくなった)
  - [ACT本体のDPS等が計測できない](#ACT本体のDPS等が計測できない)
  - [OverlayのDPS等が計測できない](#OverlayのDPS等が計測できない)
  - [Overlayが表示されない](#Overlayが表示されない)
  - [OBSでOverlayを映せない](#OBSでOverlayを映せない)
  - [アップデータに赤い文字が表示される](#アップデータに赤い文字が表示される)
  - [Hojoring以外のdllファイルが消えた](#Hojoring以外のdllファイルが消えた)
  - [正規表現とはなに](#正規表現とはなに)
  - [プレースホルダが表示されない](#プレースホルダが表示されない)
  - [1Aを用いたテロップなどでPC名にIDが追加されて通知される](#1Aを用いたテロップなどでPC名にIDが追加されて通知される)
  - [各種Hojoring関連のオーバーレイが画面に表示されない](#各種Hojoring関連のオーバーレイが画面に表示されない)
  - [Hojoringを導入したら一部ACTのUIが大きく表示され描画が崩れる](#Hojoringを導入したら一部ACTのUIが大きく表示され描画が崩れる)
  - [ACTがメモリを占有してしまう](#ACTがメモリを占有してしまう)
  - [HojoringタブのHelpタブを見るとエラーが大量に出力されている](#HojoringタブのHelpタブを見るとエラーが大量に出力されている)
  - [Plugin init errorが表示される](#Plugin-init-errorが表示される)
    - [System.IO.FileNotFoundException](#SystemIOFileNotFoundException)
    - [System.Windows.Markup.XamlParseException](#SystemWindowsMarkupXamlParseException)
    - [System.InvalidOperationException](#SystemInvalidOperationException)
    - [Newtonsoft.Json.JsonSerializationException](#NewtonsoftJsonJsonSerializationException)
  - [Fatal Error - Unhandled Exceptionが表示される](#Fatal-Error---Unhandled-Exceptionが表示される)
    - [System.IO.FileLoadException - Timeline file Load error](#SystemIOFileLoadException---Timeline-file-Load-error)

* お問い合わせ先につて
  - [お問い合わせ先はこちら](#お問い合わせ先はこちら)

## ～ Hojoring について ～

### ◆セットアップ手順はありますか？
* **Hojoringの[Wiki](./Home)に案内があります。**  
  anoyetta推奨環境の構築手順は、anoyettaの[ブログ]に掲載しています。

### ◆Final Fantasy XIV に対する Hojoring の対応範囲は？
* **リージョン：日本/北米/欧州**  
  anoyettaが管理する[Hojoring]を利用する事ができます。

* **リージョン：中国/韓国**  
  anoyettaは中国・韓国リージョンに接続できず十分なデバッグを試行できないため、サポート対象外となっております。  
  中国・韓国リージョンに対応したHojoringがあれば、そちらを使ってください。

### ◆Hojoringの設定ファイルはどこにありますか？
* **基本設定**  
  `%appdata%\anoyetta\ACT`  
  例）`C:\Users\anoyetta\AppData\Roaming\anoyetta`

* **モブリストやTTSDictionary、PCOrder**  
  `Hojoring\resources`  
  例） `D:\app\ACTv3\Plugin\Hojoring\resources`

* **Timeline関係**  
  `Hojoring\resources\timeline`  
  例） `D:\app\ACTv3\Plugin\Hojoring\resources\timeline`

* **番外編：ACTの設定ファイル**  
  `%appdata%\Advanced Combat Tracker`  
  例）`C:\Users\anoyetta\AppData\Roaming\Advanced Combat Tracker`

### ◆Hojoringの設定ファイルを一括でバックアップする機能はありますか？
* **プラグインの中に組み込まれています。**  
  HojoringタブのHelpタブにある[サポート情報を取得する]から取得してください。  
  ※モブリストやTTSDictionary、PCOrderは含まれないので注意して下さい。  
  　ただし、ACTの設定ファイルは一緒に取得できます。

  ![Advanced_Combat_Tracker_support_info.png](./images/Advanced_Combat_Tracker_support_info.png)

## ～ 関連プラグインについて ～

### ◆ravahn/FFXIV_ACT_Plugin
* **FFXIVでACTを使う為に必要なメインプラグイン**  
  開発者はravahnさん。  
  非常にコンスタンスにアップデートをしてくれています。  
  FFXIVとACTを連携するために必要で、各種プラグインはこのプラグインなくして動作しないと言っても過言でありません。  
  Hojoringも例に漏れず、このプラグインが動かないと基本的に正しく動作しません。

  詳しくは、FFXIV_ACT_PluginのFAQまたは、Discordにて直接問い合わせて下さい。
  - [GitHub](https://github.com/ravahn/FFXIV_ACT_Plugin)
  - [FFXIV_ACT_Plugin の FAQ](https://gist.github.com/ngld/e2217563bbbe1750c0917217f136687d)
  - [Discord](https://discord.gg/ahFKcmx)

### ◆ngld/OverlayPlugin
* **オーバーレイを表示する為のサブプラグイン**  
  大本の開発者はRainbowMageさん。  
  現在の最新版はngldさん。  
  Overlayを表示するために必要なプラグインの一つ。  
  主にDPS値を計るために使われる事が多い。

* **代表的なアドオン**  
  - [Kagerou]  
    開発者はHibiyasleepさん。  
    DPS計測結果表示をします。

  - [Ikegami]  
    開発者はHibiyasleepさん。  
    横方向にメンバーを並べる方式でDPS計測結果表示します。

  - [Kagami]  
    発案者はramさんで開発者はanoyetta。  
    スキル回しを見やすく表示します。

## ～ 動作不良が確認されているプラグイン ～

### ◆RainbowMage/OverlayPlugin
  2015年12月08日に開発が終了したプラグイン。  
  FFXIVに関するプラグイン全般に影響を及ぼす事が確認されています。  
  動作保証出来ない為、ngld版のOverlayPluginに切り替えて下さい。

　OverlayPluginは開発体制の変更がありました 現在はこちらが使用されています [OverlayPlugin/OverlayPlugin](https://github.com/OverlayPlugin/OverlayPlugin)

### ◆Elysia-ff/FFXIV_RotationHelper
  2019年11月09日に開発が終了したプラグイン。  
  Hojoringに関するプラグイン全般に影響を及ぼす事が確認されました。(2020年10月30日)  
  動作保証出来ない為、当該プラグインの利用を停止して下さい。  
  ※当該プラグイン利用停止後、ACT再起動が必要です。  

　開発が再開されていました このバージョン以降であればHojoringに干渉しません [v3.2.0.0](https://github.com/Elysia-ff/FFXIV_RotationHelper/releases/tag/v3.2.0.0)

## ～ トラブルシューティング ～

### ◆FFXIVのアップデートが入ってACTやHojoringが動作しなくなった
* **FFXIV_ACT_Pluginが対応されれば、Hojoringは基本的にそのまま使えます。**  
  ravahnの対応を現地時間(アメリカ合衆国)を考慮して待って下さい。  
  (インパクトにもよりますが、数日程度かかる場合があります。)

### ◆ACT本体のDPS等が計測できない
* **基本的にセットアップミスが疑わしいです。**  
  [セットアップ手順はありますか？](#セットアップ手順はありますか？)を参照して下さい。

  それでも解決しない場合は、anoyettaの[Discord]で問い合わせるか  
  [FFXIV_ACT_Plugin](FFXIV_ACT_Plugin)を参照して、ravahnさんに直接問い合わせて下さい。

### ◆OverlayのDPS等が計測できない
* **基本的にセットアップミスが疑わしいです。**  
  [OverlayPlugin]のGitHubを参照して下さい。

  それでも解決しない場合は、anoyettaの[Discord]の[#help-other](https://discordapp.com/channels/347997949109731328/647743075929817088)で問い合わせるか  
  ngldさんまたは、アドオン作成者に直接問い合わせて下さい。

### ◆Overlayが表示されない
* **Pluginは有効になっていますか？**  
  ACT本体の`Plugins`タブで有効にしたいPluginのEnabledにチェックが入っているか確認してください。

* **Final Fantasy XIVをフルスクリーンで表示しているのが原因です。**  
  仮想フルスクリーンまたは、Windowモードを使ってください。

### ◆OBSでOverlayを映せない
* **キャプチャ対象をDisplayにしてください。**  
  HojoringやOverlayPluginはDirectXに埋め込まない形式で作られています。  
  そのため、ゲームキャプチャでは取得できません。

### ◆アップデータに赤い文字が表示される
* **必要なファイルが欠けている可能性があります。**  
  手動でアップデートしましょう。  
  手動アップデート手順はHojoringの[Wiki](./Home)のインストール手順を参考に最新リリースで丸ごと上書きすればOKです。  
  ※手動でアップデートをする際は、必ずACTを終了させた上で行って下さい。

* **Advanced Combat Tracker のプロセスが残っていた可能性があります。**  
  念のため手動でアップデートしましょう。  
  手動アップデート手順はHojoringの[Wiki](./Home)のインストール手順を参考に最新リリースで丸ごと上書きすればOKです。  
  ※手動でアップデートをする際は、必ずACTを終了させた上で行って下さい。

### ◆Hojoring以外のdllファイルが消えた
* **アップデータの仕様です。**  
  Hojoringのアップデータは同一ディレクトリ配下の全dllを削除してからアップデートする仕様です。  
  Hojoringは専用ディレクトリで管理し、Hojoring以外のdllはディレクトリを分けて配置して下さい。  
  anoyetta推奨環境の構築手順は、anoyettaの[ブログ]に掲載しています。

### ◆正規表現とはなに
* **文字列の集合を一つの文字列で表現する方法の一つです。** ～ Wikipediaより引用 ～  
  HojoringのWikiに正規表現について簡単な説明を[SpecialSpellTimer](./SpecialSpellTimer)に掲載しています。  
  Hojoringでのみ有効なプレースホルダについても同様に掲載しています。

  なお、Sheevaさんが正規表現について[ブログ](https://blog.sheeva.me)に掲載しており  
  実際に過去問い合わせがあった問題に関する解決策の実例も交えた興味深い[記事](https://blog.sheeva.me/entry/hojoring-regexp)となっております。  
  興味がある方は是非一読してみて下さい。  
  ※本人より掲載許可を頂いております。

### ◆プレースホルダが表示されない
* **FFXIVのクライアントをDirectX11で起動して下さい。**  
  ランチャー起動＞CONFIG＞DirectX11モード＞ON  
  - old launcher  
    <img widht="500" alt="Config" src="./images/FFXIVlauncher_Config.png">
  - new launcher  
    <img widht="500" alt="Config" src="./images/FFXIVlauncher_Config_New.png">

### ◆1Aを用いたテロップなどでPC名にIDが追加されて通知される
* **以下例を参考に修正して下さい。**  
  　修正前：`1A:(?<victim>.+?) gains effect ～`  
  　修正後：`1A:<id8>:(?<victim>.+?) gains effect ～`

### ◆各種Hojoring関連のオーバーレイが画面に表示されない
* **オーバーレイの表示が有効になっているか、正しい座標が設定されているか確認して下さい。**  
  座標が不明な場合`x:100,y:100`に設定し、モニタの左上辺りを探して下さい。

### ◆Hojoringを導入したら一部ACTのUIが大きく表示され描画が崩れる
* **4K等の高解像度ディスプレイ環境下で、高DPIを有効にしている場合に起こります。**  
  以下手順で回避してください。
    1. ACTを終了
    2. `Advanced Combat Tracker.exe`のプロパティを開く
    3. `互換性`→`高DPI設定の変更`→`高DPIスケール設定の上書き`→`高いDPIスケールの動作を上書きします。`をチェック
    4. `拡大縮小の実行元：`を`アプリケーション`に指定し、OKを2回クリック
    5. ACTを起動
    6. `Option`→`Color and Font Settings`→`Main User Interface`→`Change Font`をクリック
    7. お好きなフォント(初期値でも良い)とフォントサイズに調整し、OKをクリック  

  ※下図は、上記iiiとivの説明である。  
  ![HighDPI_Setting.png](./images/HighDPI_Setting.png)

### ◆ACTがメモリを占有してしまう
* **HojoringフォルダにあるBinフォルダおよび\*.dllを全て削除して最新版で上書きをして下さい。**  
  手動アップデート手順はHojoringの[Wiki](./Home)のインストール手順を参考に最新リリースで丸ごと上書きすればOKです。  
  ※手動でアップデートをする際は、必ずACTを終了させた上で行って下さい。

### ◆HojoringタブのHelpタブを見るとエラーが大量に出力されている
* **HojoringフォルダにあるBinフォルダおよび\*.dllを全て削除して最新版で上書きをして下さい。**  
  手動アップデート手順はHojoringの[Wiki](./Home)のインストール手順を参考に最新リリースで丸ごと上書きすればOKです。  
  ※手動でアップデートをする際は、必ずACTを終了させた上で行って下さい。

### ◆Plugin init errorが表示される

* #### **System.IO.FileNotFoundException**  

  いずれかの対応を取って下さい。  
  * 古いOverlayPlugin.dllを使っている場合、最新の[OverlayPlugin]を使って下さい。  
    ※Hibiyasleep版にngld版を上書きすると別の問題が発生するので、必ずHibiyasleep版は削除または待避して下さい。  
  * HojoringフォルダにあるBinフォルダおよび\*.dllを全て削除して最新版で上書きをして下さい。  
    手動アップデート手順はHojoringの[Wiki](./Home)のインストール手順を参考に最新リリースで丸ごと上書きすればOKです。  
    ※手動でアップデートをする際は、必ずACTを終了させた上で行って下さい。

* #### **System.Windows.Markup.XamlParseException**  

  `FFXIV_ACT_Plugin.dll`のロード順を一番最初に指定して下さい。  
  必要な情報を読み取れていません。

* #### **System.InvalidOperationException**  

  `(XML ドキュメント（0,0）でエラーが発生しました)`  
  前回ACT終了処理が正しく終了できず、一部の設定ファイルが破損した可能性があります。  
  [設定ファイル(リンク)](https://github.com/anoyetta/ACT.Hojoring/wiki/FAQ-jp#Hojoring%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AF%E3%81%A9%E3%81%93%E3%81%AB%E3%81%82%E3%82%8A%E3%81%BE%E3%81%99%E3%81%8B)(\*.xml、\*.config、\*.cshtml)をテキストエディタで開き、1行目を確認してください。  
  ```xml
  <?xml version="1.0" encoding="utf-8"?>
  ```
  上記文言で始まっていない場合、ファイルが破損しているためバックアップがあればそちらから復元してみてください。  
  バックアップがなければ、該当ファイルを削除して再度設定をしてください。  

  尚、一部ファイルはHojoringが自動でバックアップを取得しているため、そちらから復元できるかもしれません。  
  自動バックアップ先：`%appdata%\anoyetta\ACT\backup`

  ![Plugin_init_error_System_InvalidOperationException.png](./images/Plugin_init_error_System_InvalidOperationException.png)

* #### **Newtonsoft.Json.JsonSerializationException**  

  古いOverlayPlugin.dllを使っている場合、最新の[OverlayPlugin]を使って下さい。  
  ※Hibiyasleep版にngld版を上書きすると別の問題が発生するので、必ずHibiyasleep版は削除または待避して下さい。  
  
### ◆Fatal Error - Unhandled Exceptionが表示される

* #### **System.IO.FileLoadException - Timeline file Load error**  

  この例外の次の行に記載されているxmlファイル(configファイル含む)の記述が正しくありません。  
  正しく修正するか、削除してからACTを起動して下さい。  

## ～ お問い合わせ先 ～

### ◆お問い合わせ先はこちら
* **問い合わせの際には、サポート情報ファイルを添えて下さい。**  
  ※サポート情報ファイルの取得方法は[README](https://github.com/anoyetta/ACT.Hojoring/blob/master/README.md)を参照して下さい。  

  - [推奨]GitHub(issue)：[New issue](https://github.com/anoyetta/ACT.Hojoring/issues/new)から報告して下さい。  
    ※[issue](https://github.com/anoyetta/ACT.Hojoring/issues)に既存の課題や現在の状況を確認できるため、なるべく重複は避けて下さい。

  - [推奨]Discord：[Hojoring Forum](https://discord.gg/n6Mut3F)に参加して[#help](https://discordapp.com/channels/347997949109731328/419239235095363584)に報告して下さい。  
    AnoyettaやMentor他、有識者が解決に向けて助言します。  
    Discordで報告する際は[#rule](https://discordapp.com/channels/347997949109731328/461044388601266177/461333907866910720)または[#rule-en](https://discordapp.com/channels/347997949109731328/497675389456482304/497675545413287936)を参考にしていただけると助かります。

  - mail：[anoyetta(at)gmail.com](mailto://anoyetta@gmail.com)

  - twitter：[@anoyetta](https://twitter.com/anoyetta)
