# SikiArc Releases

Android 向け掲示板ブラウザ **SikiArc** のプレビュー版 APK を配布するリポジトリです。
APK は [Releases](https://github.com/romtenma/SikiArc-releases/releases) に置いています。
このリポジトリにソースコードはありません。

## プレビュー版について

- 開発中のビルドです。予告なく仕様が変わったり、不具合が含まれていたりすることがあります。
- クラウド同期（Google Drive）は無効になっています。
- 対応 OS: Android 8.0（API 26）以上

## Obtainium でインストールする

[Obtainium](https://github.com/ImranR98/Obtainium) を使うと、新しいリリースの検出と更新ができます。

### リンクから追加する

Obtainium を入れた端末で次のリンクを開くと、SikiArc が追加されます。

[Obtainium に SikiArc を追加](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22net.sikiapp.arc%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fromtenma%2FSikiArc-releases%22%2C%22author%22%3A%22romtenma%22%2C%22name%22%3A%22SikiArc%22%7D)

### 手動で追加する

1. Obtainium の「アプリを追加」を開きます。
2. ソース URL に次の URL を入力します。

   ```
   https://github.com/romtenma/SikiArc-releases
   ```

3. そのまま「追加」を押します。追加の設定は不要です。

## 手動でインストールする

[最新のリリース](https://github.com/romtenma/SikiArc-releases/releases/latest) から `SikiArc-<バージョン>-preview.apk` をダウンロードしてインストールしてください。
初回は、ブラウザやファイルアプリに「不明なアプリのインストール」を許可する必要があります。

## リリースの形式

| 項目 | 内容 |
|---|---|
| タグ | `v<バージョン>`（例: `v0.1.32`）。アプリの versionName と同じです |
| アセット | `SikiArc-<バージョン>-preview.apk`（1 リリースにつき 1 ファイル） |
| パッケージ名 | `net.sikiapp.arc` |

署名鍵はリリース間で同じです。上書きインストールで更新でき、設定やログはそのまま残ります。

署名証明書の SHA-256 フィンガープリント:

```
b1:6c:67:97:09:96:d0:3b:b9:27:b9:f0:40:e2:54:35:d9:df:2b:78:08:42:7d:83:6b:fb:c1:08:4f:cb:57:d3
```
