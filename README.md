# 配布ソース生成

GitHubのReleaseからSideStore／LiveContainer／AltStore互換のapps.json（配布ソース）を生成します。

## Web版（GitHub Pages）

https://gata272.github.io/Temporary5/

単一の `index.html` で動きます。外部CDN・外部フォント・外部画像は使っていません。
入力や読み込んだファイルはブラウザ内でのみ処理され、サーバーへ送信されません
（外部APIを使う機能がある場合は、画面内にその旨を明記しています）。

## 使い方

画面の案内に沿って、GitHubユーザー名とリポジトリ一覧を入れると `apps.json` を生成します。
生成したファイルをGitHub Pages等に置き、そのURLをSideStore／LiveContainerのソースとして追加してください。

## データ

記録や設定は端末内（ブラウザのlocalStorage／アプリ内保存）のみです。
大事な記録は各アプリの書き出し機能でJSON等に保存してください。

## 兄弟アプリ

- [IPA／ZIP出荷前検査](https://github.com/gata272/Temporary)
- [長文マイニング](https://github.com/gata272/Temporary2)
- [聴取考古学](https://github.com/gata272/Temporary3)
- [ガチャ履歴メモ](https://github.com/gata272/Temporary4)
- [全曲制覇率](https://github.com/gata272/Temporary6)
