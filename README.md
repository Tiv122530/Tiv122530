# 葵

[Tiv122530](https://github.com/Tiv122530)。VALORANT の戦績トラッカー [ValorantTracker / Valhub](https://valoranttracker.com) や、ゲームアカウント販売ショップ [NekoShop](https://nekoshop2.com) など、Web・API・iOS アプリを自分で作って運用しています。最近は **Rust** と **セキュリティリサーチ** に力を入れています。

## いま取り組んでいること

- **Rust** — パフォーマンスが重要な部分を Rust に移しています。ゲートウェイはすでに Rust で動いています。
- **セキュリティリサーチ** — ボット対策・CAPTCHA・ブラウザ環境の検知まわりを中心に調べています。
- **hCaptcha の内部動作** — チャレンジの流れや HSW の挙動を、デバッグしながら追っています。

## セキュリティリサーチ

主にクライアント側のボット対策と CAPTCHA の仕組みを研究しています。

- **hCaptcha / HSW** — hCaptcha が配信する proof・フィンガープリント用のワーカー（難読化された JS と WASM）の構造解析
- **WASM の解析** — HSW に含まれる WASM モジュールのデコンパイル・関数単位での読み解き
- **チャレンジフローの追跡** — ウィジェットの読み込みからトークン発行までの通信、リクエスト／レスポンスのペイロードの観察
- **ブラウザのフィンガープリント・環境シグナル** — どの環境情報が集められ、どう評価されるかの調査
- **hCaptcha のデバッグ** — チャレンジが失敗するケースの切り分け、DevTools と自作ツールでの再現・調査
- **解析ツールの自作** — 上記の調査を効率化するためのツールを Rust / JavaScript で作成

## 仕事

- [CaptchaSonic](https://captchasonic.com/en) — 仕事として関わっています
- [Trackman](https://www.trackman.com/ja) — 仕事として関わっています

## プロジェクト

- [valoranttracker.com](https://valoranttracker.com) — VALORANT の戦績トラッカー（Web）と iOS アプリ Valhub
- [ValorantHub-API](https://github.com/Tiv122530/ValorantHub-API) — valoranthub 公開 API の TypeScript SDK。Riot アカウントの連携、ランクと試合の検索、リーダーボード、連携アカウントのショップと所持品、ヒートマップなどの試合解析。
- [VALORANT-Smurf-Detection-AI](https://github.com/Tiv122530/VALORANT-Smurf-Detection-AI) — 戦績からスマーフアカウントを判定する Python の検出器。
- [NekoShop](https://nekoshop2.com) — ゲームアカウント販売ショップ。Discord ボット、決済、管理画面まで自前で運用。

## インフラ

- Proxmox 上のセルフホスト環境でサービスを運用
- 配信・DNS・Workers・ボット対策に Cloudflare を利用

## 技術スタック

- **言語**: Rust, TypeScript, JavaScript, Python, Swift
- **セキュリティ / 解析**: Chrome DevTools, WASM 解析ツール, プロキシ・ネットワーク解析, Cloudflare Turnstile
- **バックエンド / インフラ**: Cloudflare Workers, Node.js, SQLite / PostgreSQL, Proxmox, Docker
- **アプリ**: iOS (Swift)

## そのほか

- [fit24](https://github.com/Tiv122530/fit24) — FiT24 の会員 QR を取得する非公式 TypeScript クライアント。
- [timetree](https://github.com/Tiv122530/timetree) — TimeTree を操作する非公式 Python クライアント。

muzui122530@gmail.com
