# 🪙 Chore Coin - やることコイン

> やることコインアプリ

子どもが実施したやることをポイント制で管理し、貯まったポイントでご褒美と交換できるモバイルアプリケーション。

## 📱 プロジェクト概要

- **フロントエンド**：Expo + React Native + TypeScript
- **バックエンド**：Hono + Cloudflare Workers
- **データベース**：Cloudflare D1
- **認証**：Google OAuth 2.0

## 🏗️ プロジェクト構造

```text
chorecoin/
├── backend/          # Honoバックエンド (Cloudflare Workers)
│   ├── src/
│   │   ├── routes/   # APIルート
│   │   ├── middleware/   # 認証ミドルウェア
│   │   ├── db/       # データベース関連
│   │   └── index.ts  # エントリーポイント
│   ├── migrations/   # D1マイグレーション
│   ├── package.json
│   ├── wrangler.toml
│   └── README.md
│
└── frontend/         # Expo React Nativeアプリ
    ├── app/          # Expo Router画面
    │   ├── (tabs)/   # タブナビゲーション
    │   ├── _layout.tsx
    │   └── index.tsx # ログイン画面
    ├── components/   # 再利用可能なコンポーネント
    ├── contexts/     # Reactコンテキスト
    ├── services/     # APIサービス
    ├── types/        # TypeScript型定義
    ├── package.json
    ├── app.json
    └── tsconfig.json
```

## 🚀 セットアップ

### 前提条件

- Node.js 22以上
- npmまたはyarn
- Cloudflareアカウント
- Google Cloud Platformアカウント（OAuth設定用）

### 1. バックエンドのセットアップ

```bash
cd backend
npm install

# Cloudflare D1データベースの作成
npm run db:create

# wrangler.tomlのdatabase_idを更新

# データベースマイグレーション
npm run db:migrate

# ローカル開発サーバーの起動
npm run dev
```

詳細は [backend/README.md](backend/README.md) を参照してください。

### 2. Webフロントエンドのセットアップ

```bash
cd web
npm install

# .env.localを作成
cp .env.example .env.local
# VITE_API_URL と VITE_GOOGLE_CLIENT_ID を設定

# 開発サーバーの起動
npm run dev
```

### 3. モバイルアプリのセットアップ（今後実装予定）

```bash
cd frontend
npm install

# app.jsonのextra.googleClientIdを更新

# 開発サーバーの起動
npm start
```

### 3. Google OAuth設定

1. [Google Cloud Console](https://console.cloud.google.com/)でプロジェクトを作成
2. OAuth 2.0クライアントIDを作成（iOS/Android用）
3. クライアントIDを取得
4. バックエンドの`wrangler.toml`とフロントエンドの`app.json`に設定

## 🎯 主な機能

### ユーザー向け機能

- ✅ Googleアカウントでログイン
- 🏠 ホーム画面：やることリストとポイント表示
- ✨ お手伝い完了でポイント獲得
- 🎁 ご褒美画面：ポイントで交換
- 📅 履歴画面：獲得・使用履歴をカレンダー表示

### 管理者（親）向け機能

- ➕ やることの登録・編集・削除
- 🎯 ご褒美の登録・編集・削除
- 🔄 毎日繰り返すお手伝いの設定
- 📊 子どもの進捗確認

## 📖 APIエンドポイント

### 認証

- `POST /api/auth/google` - Google認証

### お手伝い

- `GET /api/chores` - 一覧取得
- `POST /api/chores` - 登録
- `PUT /api/chores/:id` - 編集
- `DELETE /api/chores/:id` - 削除
- `POST /api/chores/:id/complete` - 完了

### ご褒美

- `GET /api/rewards` - 一覧取得
- `POST /api/rewards` - 登録
- `PUT /api/rewards/:id` - 編集
- `DELETE /api/rewards/:id` - 削除
- `POST /api/rewards/:id/claim` - 交換

### 履歴

- `GET /api/history` - 履歴取得
- `GET /api/history/points` - 現在のポイント取得

### ユーザー

- `GET /api/users/me` - ユーザー情報取得
- `PATCH /api/users/me` - ユーザータイプ更新

## 🧪 開発

### バックエンド開発（Hono CLI使用）

```bash
cd backend

# 健全性チェック
npm run request:health

# 統合テストの実行
npm run test:integration

# すべてのテストの実行
npm test -- --run

# 型チェック
npm run type-check
```

詳細は [backend/AGENTS.md](backend/AGENTS.md) を参照してください。

### バックエンドのデプロイ

```bash
cd backend
npm run type-check
npm test -- --run
npm run test:integration
npm run deploy
```

### Webフロントエンドのビルド

```bash
cd web
npm run build
npm run preview
```

### モバイルアプリのビルド（EAS Build）

```bash
cd frontend
npx eas build --platform ios
npx eas build --platform android
```

## 🚀 Hono CLI について

本プロジェクトは**Hono CLI**を導入しており、以下の機能を提供しています：

- **`hono request`** - サーバー起動なしでAPIをテスト
- **統合テスト** - すべてのエンドポイントをカバー
- **CI/CDパイプライン** - GitHub Actions自動テスト
- **AI開発対応** - Claude等のAIエージェント対応

詳細は [HONO_CLI_IMPLEMENTATION.md](HONO_CLI_IMPLEMENTATION.md) を参照してください。

## 🔒 セキュリティ

- Google IDトークンの署名検証
- JWT認証
- CORS設定
- プリペアドステートメント（SQLインジェクション対策）

## 📚 ドキュメント

- [HONO_CLI_IMPLEMENTATION.md](HONO_CLI_IMPLEMENTATION.md) - Hono CLI統合ガイド
- [backend/AGENTS.md](backend/AGENTS.md) - AI開発者向けワークフロー
- [backend/README.md](backend/README.md) - バックエンド詳細
- [web/README.md](web/README.md) - Webフロントエンド詳細

## 📄 ライセンス

MIT

## 👥 開発者

Chore Coin開発チーム
