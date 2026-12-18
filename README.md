# NCPR 2025 分岐フロー演習 — PWA版

GitHub Pagesで公開し、スマートフォンのホーム画面に追加できる学習用Webアプリやで。

## GitHub Pagesで公開する手順

1. このZIPを展開する。
2. GitHubで新しいリポジトリを作る（例：`ncpr-branch-practice`）。
3. ZIPそのものではなく、展開した中身をリポジトリの一番上にアップロードする。
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icons/` フォルダ
   - `README.md`
4. リポジトリの **Settings → Pages** を開く。
5. **Build and deployment** の **Deploy from a branch** を選び、Branchを `main`、フォルダを `/(root)` にして **Save**。
6. 公開された `https://<GitHubユーザー名>.github.io/<リポジトリ名>/` を開く。最初にオンラインで一度読み込むと、アプリ本体がオフライン用に保存される。

## ホーム画面への追加

- **Android / Chrome**：公開URLを開き、メニュー ⋮ から「アプリをインストール」または「ホーム画面に追加」。
- **iPhone / Safari**：共有ボタンから「ホーム画面に追加」。

PWAのインストールとオフライン機能にはHTTPSが必要やけど、GitHub Pagesの公開URLはHTTPS対応やで。Google Fontsはオンライン接続時のみ読み込まれ、オフライン時は端末の日本語フォントに切り替わる。

## 更新するとき

GitHub上の `index.html` などを更新する。キャッシュ名を変える必要がある場合は、`sw.js` の `ncpr-branch-practice-v1` を `v2` などに更新してな。再公開後、オンラインで開き直すと新しい版が反映される。

## 大事な注意

これは学習用の演習で、臨床判断・公式講習・施設内手順の代わりにはならへん。実際の対応では最新の公式アルゴリズム、施設プロトコル、チームリーダーの指示を優先してな。公開リポジトリに患者情報や個人情報は載せんといてな。
