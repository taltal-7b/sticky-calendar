# sticky-calendar

付箋型カレンダーWebアプリの学習用プロジェクトです。

現時点では初期環境のみを構築しています。ログイン画面、カレンダー画面、DBスキーマなどのアプリケーション実装はまだ追加していません。

## Stack

- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn/ui
- Supabase Cloud
- Recharts
- dnd-kit
- date-fns
- Docker Compose

## Local Setup

```bash
npm install
Copy-Item .env.example .env.local
npm run dev
```

ブラウザで `http://localhost:3000` を開きます。

## Docker Setup

```bash
Copy-Item .env.example .env.local
docker compose up --build
```

Docker ComposeではNext.js開発サーバーのみを起動します。DBと認証はSupabase Cloudを使う想定です。

## Environment Variables

`.env.local` にSupabase Cloudの値を設定します。

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

`SUPABASE_SERVICE_ROLE_KEY` はサーバー側専用です。ブラウザに公開されるコードでは使わないでください。

## shadcn/ui

コンポーネントを追加する場合は、必要になったタイミングで追加します。

```bash
npx shadcn@latest add button
```

## Security Notes

公開前に以下を整備する想定です。

- Supabase Authによるログイン・ユーザー登録
- Supabase Row Level Securityによるユーザー単位のデータ分離
- ユーザー単位の公開範囲設定
- HTTPS、WAF、DNS管理のためのCloudflare経由公開
- 必要に応じたSupabase Auth MFA
- 機密情報の環境変数管理
- サーバー専用キーのクライアント混入防止
