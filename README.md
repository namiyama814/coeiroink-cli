# COEIROINK CLI for macOS

COEIROINK v2 で日本語の文章や台本を WAV に変換し、モーラごとの音高や語尾を調整できます。

## セットアップ

Python 3 と `/Applications/COEIROINKv2.app` を用意し、アプリで話者を設定してください。Python の追加パッケージは不要です。CLI は `127.0.0.1:50032` に接続し、応答がなければアプリの起動を試みます。

```sh
git clone https://github.com/namiyama814/coeiroink-cli.git
cd coeiroink-cli
export PATH="$PWD:$PATH"
coeiroink --list
coeiroink "こんにちは。" --pre 0 --post 0.2 --speed 1.1 -o hello.wav --play
```

この PATH 設定は現在のシェルで有効です。台本は `coeiroink < script.txt -o narration.wav` で読み込めます。

## イントネーション編集

`coeiroink --help` で全設定を確認できます。以下の例は新しいファイル名で実行してください。既存ファイルは上書きしません。

## 拍とアクセント句

```sh
coeiroink "今日はいい天気ですね。" --show-moras
coeiroink "今日はいい天気ですね。" --breaks 3,5,8 --show-moras --save-pitch voice.json
```

番号は1から始まり、句読点を数えません。「きょ」は1拍です。後者は「きょおわ / いい / てんき / ですね」に区切ります。--breaks は任意の区切りをすべて指定し直します。none で結合できます。休止は残ります。アクセントの高低指定は元の推定を引き継ぎます。--show-moras に -o を付けると音声も出力します。

## 音高を半音単位で変更

```sh
coeiroink --load-pitch voice.json --mora 1:-2 --emphasize 天気:3 --ending 4 --ending-ms 200 -o up.wav
coeiroink --load-pitch voice.json --ending -4 -o down.wav
```

--mora と --emphasize は繰り返し指定できます。両方を重ねると半音数が加算されます。単語は単独での読みを照合し、既定で2半音上げます。同音語や文脈で読みが変わる語は --show-moras で位置を確認し、--mora 6-8:+3 のように指定してください。無声音には音高がありません。--ending は最後の有声フレームまで徐々に変化させます。

## ピッチ曲線を直接編集

voice.json の末尾の f0 配列だけを編集し、別名で保存します。先頭がトリム後の0ミリ秒で、1要素が1ミリ秒、数値はHzです。無声部分の0と配列の長さは維持してください。例えば次の例では700〜849ミリ秒の有声部分を330 Hzにします。

```sh
python3 - <<'PY'
import json
from pathlib import Path
d = json.loads(Path("voice.json").read_text())
for i in range(700, min(850, len(d["f0"]))):
    if d["f0"][i]:
        d["f0"][i] = 330
with open("manual.json", "x") as out:
    json.dump(d, out, ensure_ascii=False, indent=2)
PY
coeiroink --load-pitch manual.json -o manual.wav
```

JSONには元音声と読みも含まれます。保存されるのは全体の音高・抑揚・音量・無音追加などの後処理前の曲線です。後処理オプションは再出力時にも指定してください。話者、速度、区切りを変えるときは本文から作り直してください。ピッチ編集の既定方式は world です。
