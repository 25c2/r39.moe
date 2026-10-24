# r39.moe
[![技術者倫理 遵守済み](https://img.shields.io/badge/%E6%8A%80%E8%A1%93%E8%80%85%E5%80%AB%E7%90%86-%E9%81%B5%E5%AE%88%E6%B8%88%E3%81%BF-0a0a0a?style=for-the-badge&labelColor=ffffff)](https://技術者倫理.com)

ワイのホームページ
うおｗ

## 開発

Node 24以上を使用。インストール時の自動スクリプトは無効にしているため、Nuxtの準備を明示的に実行する（WindowsのPowerShellでは `npm.cmd`）。

```sh
npm ci
npm run postinstall
npm run dev
```

静的サイトの生成は `npm run generate`。

依存の更新方針と残っている警告は [2026-10-24の確認記録](docs/dependency-update-2026-10-24.md) を参照。
