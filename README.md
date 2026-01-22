# React チートページ（学習用静的サイト）

このフォルダは、CDN読み込みで動く最小のReactサンプル集です。各ページに説明とライブデモを備え、相互リンクで移動できます。

## ページ一覧

### 基本・概要
- [index.html](index.html): 主要なReactパターン（useState/useEffect/Contextなど）
- [structure.html](structure.html): プロジェクト構造・設計の指針
- [navigation.html](navigation.html): 画面遷移の方法（マルチページ/React Router）
- [run.html](run.html): 実行方法（ローカル/クラウド）

### 詳細トピック
- [tsx.html](tsx.html): TSX記法とTypeScriptの基礎
- [typescript.html](typescript.html): TypeScriptの型定義（interface/type/ジェネリクス等）
- [data-fetching.html](data-fetching.html): データ取得（fetch/axios/カスタムフック）
- [firebase.html](firebase.html): Firebase Authentication（登録/ログイン/OAuth）
- [bootstrap.html](bootstrap.html): React-Bootstrap（Button/Modal/Form等）

## 使い方（ローカル）
- Windowsなら PowerShell で以下を実行:
```powershell
Invoke-Item .\index.html
# または
Start-Process (Join-Path $PWD 'index.html')
```
- 開発サーバーで配信したい場合:
```powershell
python -m http.server 8000
# ブラウザで http://localhost:8000/index.html を開く
```

## 公開（クラウド）
- GitHub Pages: リポジトリを作成 → Settings → Pages から公開
- Netlify/Vercel: ダッシュボードでリポジトリを選択してデプロイ

## 注意
- 本ページは学習用にCDN読み込み・ブラウザ内Babelを使用しています。実務ではVite等での構築・型導入を推奨します。
