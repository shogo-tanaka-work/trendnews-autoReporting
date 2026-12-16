# 情報収集担当（researcher）の trendnews-autoReporting での差分

ai-business-os の `30_実行部隊/researcher_情報収集担当.md` を、tech-radar（この repo）で使うときの差分。共通の意図と基準（1〜3層）は上書きしない。

## この repo が集めるもの

RSS・GitHub Releases・YouTube Data API・Connpass API の一次情報と、はてブ・Hacker News・Qiita・Zenn・GitHub 急上昇・Google Trends のトレンドを集める。AI・クラウドの公式アップデートは shogo-works の日次 AI ニュース運用が担うので、ここでは扱わない（`src/config/categories.ts` の冒頭）。

## 情報源の設定

- `src/config/categories.ts`：カテゴリと情報源、収集の時刻、Slack の通知先、1回の件数。情報源を足すときは `sources` だけを触る
- `src/config/pillars.ts`：発信の4本柱。発信に繋がるかの一次スクリーニングに使う（タイトルと短い説明だけで判定する）
- `src/config/scoring.ts`：LLM に送る前のルールベースの配点と閾値。技術的な重さを測る
- `src/config/keywords.ts`：追いかけるキーワード
- 時刻を変えたら `npm run gen:systemd` で systemd の drop-in を作り直す

## 出力先

- SQLite（`DATABASE_PATH`。既定は `data/tech-radar.sqlite`）に蓄積する。API（`/articles` など）から参照できる
- 新着は Slack に Block Kit で通知する
- 通知した分は昇格台帳 `archive/YYYY/MM/YYYY-MM-DD.md` に残す。人がチェックを付けたものを `picks/` へ移し、発信運用から参照する

## 渡し先

- `picks/` に移した記事が、文章作成担当（marketing-ops の下書きバッチ）の素材になる
- 台帳から `picks/` へ移すのは人。この担当は候補と理由を出すまでにする
