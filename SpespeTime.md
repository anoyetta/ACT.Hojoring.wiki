# **スペスペたいむ**
* スペスペに独自タイムライン機能を搭載しました  
**正式名称「スペスペたいむ」**  
ランダム性が高くなった最近のコンテンツに対応しています。サブルーチン、コールなどの定義を使用してよりスマートにタイムラインを定義できます。ビジュアルはアイコン等を使用してよりグラフィカルなオーバーレイを表示できます。
* 定義ファイルは独自フォーマットです。他のタイムラインとの互換性はありません

**イメージ**  
![overview](https://github.com/anoyetta/ACT.Hojoring/blob/master/images/timeline_overview.gif?raw=true)

**次元の狭間オメガ零式：シグマ編3 のデモ動画 (YouTube)**  
[![DEMO](http://img.youtube.com/vi/9cKPOMP9I1g/0.jpg)](http://www.youtube.com/watch?v=9cKPOMP9I1g)

## 使い方
1. resources\timeline フォルダにタイムラインの定義ファイルを作る  
作り方は下記を参考にしてください。
    * [定義ファイルの書き方](https://github.com/anoyetta/ACT.SpecialSpellTimer/blob/master/ACT.SpecialSpellTimer.Core/resources/timeline/sample/ExampleTimeline1.Reference.xml)
    * [次元の狭間オメガ零式：シグマ編3 のサンプル](https://github.com/anoyetta/ACT.SpecialSpellTimer/blob/master/ACT.SpecialSpellTimer.Core/resources/timeline/sample/Sigmascape_V3.0_Savage.xml)
    * [その他サンプル置き場 (GitHub)](https://github.com/anoyetta/ACT.SpecialSpellTimer/tree/master/ACT.SpecialSpellTimer.Core/resources/timeline/sample)
    * [その他サンプル置き場 (Google Drive)](https://drive.google.com/drive/folders/16dkMWGKpzZ4bFbM-5xA-jCDgDfoVQWn7?usp=sharing)

2. タイムラインマネージャで読み込む  

3. 該当ゾーンにいく  
該当ゾーンにいくと自動的にロードされます。

4. カウントダウン付きで戦闘する  
カウントダウンを検知してタイムラインを自動的に開始します。

## 見た目の編集
* UI からある程度編集できます
* もっと細かく編集したいときは ResourcesDictionary を編集してください  
かなり詳細に変更できますがそれなりのプログラミング知識が必要になります。WPF, XAML 等のキーワードで調べてみてください。

## スペル・テロップとの連携
スペスペたいむは通知の有無に関わらず下記のような形式のログを出力します。

* アクティビティの場合
```
00:0038:[TL] Notice from TL. name={name}, text={text}, notice={notice}, offset={notice-o}
```
例)
```
00:0038:[TL] Notice from TL. name=デスセンテンス, text=デスセンテンス, notice=デスセンテンスまで、あと5秒。, offset=-5.0
```

* トリガの場合
```
00:0038:[TL] Notice from TL. name={name}, text={text}, notice={notice}
```
例)
```
00:0038:[TL] Notice from TL. name=ツイスター, text=ツイスター, notice=ツイスター
```
これらをスペル・テロップのキーワードに指定することでタイムラインの進行に合せてスペル・テロップを表示させることが出来ます。  
  
例) スペルの高度なレイアウトを使用して散開図を表示する  
例) 危険度の高いギミックについてテロップで予告を強調する  

## 配置の注意
resources フォルダを探す優先順位は下記の通りになっています。
1. EntryAssembly の配下の resources フォルダ  
2. ExecutingAssembly の配下の resources フォルダ  
すなわち、ACT本体の配下に resources がある場合はそちらを優先します。スペスペTLの追加によって resources 配下には timeline フォルダと styles フォルダが追加されました。自分の環境に合わせて配置してください。

## timeline フォルダの場所を変えたい
下記を指定すると任意の場所に変更できます。  
```xml
<!-- ACT.SpecialSpellTimer.config の抜粋 -->
<Settings 
  xmlns:xsd="http://www.w3.org/2001/XMLSchema"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <TimelineDirectory></TimelineDirectory>
</Settings>
```
