# トナー消費量・ランニングコスト計算

iPhone / Android / PCのブラウザで動く静的Webアプリです。Xcodeは不要です。
GitHub Pagesへ置くだけで利用できます。

## 初期設定
- 黒 K: 2.1円
- シアン C: 1.0円
- マゼンタ M: 1.0円
- イエロー Y: 1.0円
- 基準印字率: 5%

計算式:
各色コスト = 各色単価 × (画像から推定した各色印字率 ÷ 基準印字率)

## GitHub Pagesで公開
1. GitHubで新しいRepositoryを作成
2. このZIPを解凍し、`index.html`、`manifest.webmanifest`、`sw.js`、`icon-192.png`、`icon-512.png`をRepository直下へアップロード
3. GitHubの `Settings` → `Pages`
4. `Build and deployment` のSourceを `Deploy from a branch`
5. Branchを `main`、Folderを `/(root)` にしてSave
6. 数分後に表示されるGitHub Pages URLをiPhoneのSafariで開く
7. Safariの共有ボタン → `ホーム画面に追加`

## 注意
このアプリは写真の画素からCMYK使用率を推定する概算ツールです。
実機のトナー消費量は、機種固有の色変換・濃度補正・画質設定・用紙・画像処理などで変わります。
