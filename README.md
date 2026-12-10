# Tic-Tac-Toe（三目並べ）

React + Vite で作った三目並べゲームです。

## 実行方法

Node.js 20.19 以上（または 22.12 以上）が必要です。

```bash
npm install
npm run dev
```

ブラウザで http://localhost:5173 を開きます。

## 機能

- X と O が交互にプレイ
- 勝者の判定
- 引き分けの判定
- ゲーム終了後のクリック防止
- New Game ボタンでリセット

## ファイル構成

| ファイル | 内容 |
| --- | --- |
| `src/TicTacToe.jsx` | ゲームのロジックと画面 |
| `src/TicTacToe.css` | ゲームのスタイル |
| `src/App.jsx` / `src/App.css` | 全体のレイアウト |
