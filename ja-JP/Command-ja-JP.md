# コマンドリファレンス

※先頭に設定したプレフィクスを付けて解釈してください。
デフォルト設定では`.`です。

## 基本

### ping

Bot の基本情報を表示します。

### help

この Wiki へのリンクを表示します。

### dump

現在の設定を表示します。

### join

読み上げを開始します。

### leave

読み上げを終了します。

## 設定

### config

各種設定を変更します。  
サブコマンドをスペースの後に記述し、その後に設定値を記述してください。  
例: `config prefix !` (プレフィクスを`!`に設定する)

#### サブコマンド一覧

- prefix (プレフィクスを変更します。)
  - `config prefix !`
- lang (言語を設定します。)
  - `config lang japanese`
- maxchar (最大文字数を設定します。)
  - `config maxchar 100`
- voice (読み上げ音声を設定します。)
  - `config voice ソース 音声種`のように設定します。利用可能なソースは管理者にお問い合わせください。
  - Bot に実装されているソースは`gtts`, `watson`, `gcp`, `azure`, `voicetext` です。(2021/11/06 現在)
  - 音声種については後述。
- readbots (Bot の送信したメッセージを読み上げるかどうか設定します。)
  - `config readbots true`
- readname (名前をメッセージの前に読み上げるかどうか設定します。)
  - `config readname true`
- policy (ポリシー機能のデフォルト操作を指定します。)
  - 設定値は`allow`, `deny`です。
  - `config policy allow`

### 使用できる音声種(箇条書きは例です)
#### ソース: watson
https://cloud.ibm.com/docs/text-to-speech?topic=text-to-speech-voices#languageVoices
- `config voice watson ja-JP_EmiV3Voice`

#### ソース: gtts
- `config voice gtts ja`

#### ソース: gcp
https://cloud.google.com/text-to-speech/docs/voices?hl=ja
- `config voice gcp ja-JP-Wavenet-A`
- `config voice gcp ja-JP-Wavenet-B`

#### ソース: azure
https://docs.microsoft.com/ja-jp/azure/cognitive-services/speech-service/language-support#neural-voices
- `config voice azure ja-JP-NanamiNeural`
- `config voice azure ja-JP-KeitaNeural`

#### ソース: voicetext
https://cloud.voicetext.jp/webapi/docs/api
- `config voice voicetext show`
- `config voice voicetext haruka`

#### ソース: voicevox
https://voicevox.hiroshiba.jp/  
他の音声種に比べて低速です。  
長い文ほど生成に時間がかかります。  
- `config voice voicevox 四国めたんノーマル`
- `config voice voicevox ずんだもんあまあま`

#### ソース: coeiroink
https://coeiroink.com/
ソースのホストが導入している音声種が使用できます。
詳しくはホストにお問い合わせください。
- `config voice coeiroink つくよみちゃんれいせい`
- `config voice coeiroink 松嘩りすくアナウンス`

#### ソース: aquestalk-proxy
音声種の名前はソースの実装によって異なります。
詳しくはホストにお問い合わせください。
- `config voice aquestalk-proxy f1`
- `config voice aquestalk-proxy m2`

### user

ユーザー設定を変更します。  
ここで行った設定はギルドの全体設定より優先されます。

- voice (ユーザー別音声を設定します。)
  - 使い方は`config voice`と同様です。
- name (読み上げ時のユーザー名を設定します。)
  - 引数に読み上げてほしい名前を指定します。
  - 設定していないユーザーの場合はDiscordの表示名を読み上げます。
- delete (ユーザー別設定を取り消します。)
  - 引数はありません。`user delete`と実行してください。

### replace

読み上げ文章の置換設定を設定します。  
この機能を利用すると、ギルド絵文字などの本来読み上げられないものを読み上げたり間違った読み上げ方を修正することができます。  
**文章に出てきたものを全て置換するため、短い文字列や一般的な語句を置換すると予期せぬ結果を生むことがあります。注意して使用してください。**  
詳細な設定を好む方は正規表現がお使いになれます。

- set (置換を設定します。)
  - `set 草 くさ`
- del (置換を消去します。)
  - `del 草`
- list (現在の置換設定を番号と共に整列して表示します。)
  - 引数はありません。
- delnum (list の番号を使って置換を消去します。)
  - `delnum 0`

### policy

読み上げる人/読み上げない人を個別に設定できます。  
引数として指定するユーザーをメンションしてください。  
`config policy`で`allow`した場合、ポリシーにあるユーザーは読み上げられません。
`config policy`で`deny`した場合、ポリシーにあるユーザーのみが読み上げられます。

- add (ポリシーにユーザーを追加します。)
  - `add @Kotone-DiVE`
- del (ポリシーからユーザーを消去します。)
  - `del @Kotone-DiVE`
- list (ポリシー一覧を表示します。)
  - 引数はありません。

## デバッグ機能/その他

### ping

Botの生死確認等に用います。  
基本情報を表示します。

### debug

replaceのルールがどのように動作しているのか確認することができます。  
管理者による設定ファイルで強制的に置換されている項目(URL、不明な絵文字など)も表示します。  
負荷がかかるので、読み上げがうまく動作しない場合や管理者から情報を求められた場合など、必要な場合以外は使用しないでください。
