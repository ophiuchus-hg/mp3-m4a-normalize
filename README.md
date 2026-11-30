# MP3 / M4A → M4A変換＋ノーマライズ Webアプリ

スマホ（縦画面・タッチ操作）向け。音声は外部サーバーへ送信せず、ブラウザ内（ffmpeg.wasm シングルスレッド版）だけで処理します。
GitHub Pages の静的ホスティングだけで公開・動作します。COOP（Cross-Origin-Opener-Policy）/ COEP（Cross-Origin-Embedder-Policy）ヘッダや SharedArrayBuffer は不要です。

生成モデル：Gemini 4 Hydrogen（コード生成）、検証は Muse 側で実施（JS（JavaScript）構文チェック済み）。

## ファイル構成

- `index.html` … アプリ本体（これ1ファイルだけを公開すれば動きます）
- `README.md` … この説明

## 使い方

1. 公開したページをスマホで開く
2. 「ファイルを選ぶ」から MP3 / M4A を複数選択
3. ノーマライズ ON / OFF、プリセット（標準 I=-16 / 大きめ I=-14 / 小さめ I=-19）、出力ビットレート（128k / 192k / 256k）を選ぶ
4. 「変換を開始」を押す。初回だけ変換エンジン（約30MB）を CDN（Content Delivery Network）から読み込みます
5. 完了したファイルごとに「ダウンロード」を押す
   - 出力名：元ファイルと同名で、拡張子だけ `.m4a` に変わります。変換が終わったファイルから一覧の先頭へ移動するので、最後に変換したものが一番上に来ます
   - M4A のファイルも同じ手順でノーマライズだけ適用できます

注意：iPhone Safari では長尺・大容量ファイルでメモリ不足になる場合があります。その時は短いファイルから試してください。

## GitHub リポジトリへの配置と GitHub Pages 有効化

### A. スマホ／PC のブラウザだけでやる方法（最短）

1. GitHub で新規リポジトリを作成（例：`mp3-m4a-normalize`、Public）
2. リポジトリ画面で「uploading an existing file」→ `index.html` をアップロードしてコミット
   - `index.html` はリポジトリ直下に置いてください
3. リポジトリの Settings → Pages を開く
4. 「Build and deployment」の Source を「Deploy from a branch」にし、Branch は `main` / `(root)` を選んで Save
5. 数分待つと `https://＜ユーザー名＞.github.io/mp3-m4a-normalize/` で公開されます。Pages 画面に表示される URL（Uniform Resource Locator）を開いて動作確認してください

### B. git コマンドでやる方法（PC）

```bash
git init mp3-m4a-normalize
cd mp3-m4a-normalize
# index.html をこのフォルダ直下に置く
git add index.html
git commit -m "MP3/M4A to M4A converter with loudnorm"
git branch -M main
git remote add origin https://github.com/＜ユーザー名＞/mp3-m4a-normalize.git
git push -u origin main
```

その後は A の 3〜5 と同じ（Settings → Pages で main / root を選択）。

## スマホのホーム画面に追加

- iPhone（Safari）：公開 URL を開く → 共有ボタン → 「ホーム画面に追加」→ 追加
- Android（Chrome）：公開 URL を開く → 右上メニュー → 「ホーム画面に追加」または「アプリをインストール」→ 追加

ホーム画面のアイコンから開くと全画面に近い表示で使えます。

## 仕組みとプライバシー

- 変換エンジン：ffmpeg.wasm 0.12 系（シングルスレッド core）。`@ffmpeg/ffmpeg@0.12.10` と `@ffmpeg/core@0.12.6` を jsDelivr CDN から読み込みます。0.11系 core は SharedArrayBuffer を要求したため、0.12系のシングルスレッド core に変更済み（2026-11-30）。読み込みは importmap で dist/esm を直接参照する方式（+esm バンドル経由だと worker の相対解決が壊れて読み込みが止まるため）
- ノーマライズ：ffmpeg の `loudnorm` フィルタ（1パス）で `I / TP / LRA` を適用
- 音声ファイル自体は端末のブラウザ内メモリだけで処理し、どこにも送信しません。送信されるのは初回のエンジン取得（CDN への通常のファイル取得）だけです
- 変換は端末性能に依存します。長いファイルほど時間がかかります
