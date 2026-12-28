# Crosstalk Breaker

1本のマイクの音声から、同時に話している人数（0人、1人、2人以上）を判定し、発話の重なり（クロストーク）を検出して警告するウェブアプリです。
ブラウザの中だけで動作し、音声を端末の外に送信しません。

https://www.unryu.org/crosstalk-breaker/

## 使い方

1. 上の URL を、スマートフォンかパソコンのブラウザで開きます。
2. 「開始」を押し、マイクの使用を許可します。
3. クロストークを検出すると、画面が赤くなります。

「設定」で、警告のしきい値、警告のときの音、警告のときに通知する URL を変更できます。

## 仕組み（ver.2）

- 0.5秒ごとに、直前の5秒の音声を判定します。
- 判定には、pyannote の segmentation-3.0 を ONNX に変換したモデル（model.onnx、約6MB）を使用しています。
- モデルは、onnxruntime-web（WebAssembly）で動作します。

## ライセンス

- このリポジトリのプログラム：MIT License（LICENSE を参照）
- model.onnx：pyannote/segmentation-3.0 を ONNX に変換したもの（https://huggingface.co/onnx-community/pyannote-segmentation-3.0 、MIT License）

## 2019年のバージョン

2019年に公開した最初のバージョン（TensorFlow.js で動作するもの）は、タグ `ver1-2019` で参照できます。
