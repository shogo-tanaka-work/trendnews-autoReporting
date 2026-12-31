# 運用保守担当（operator）の trendnews-autoReporting での差分

ai-business-os の `30_実行部隊/operator_運用保守担当.md` を、tech-radar（この repo）の自宅サーバーでの動きを点検するときに使う差分。共通の意図と基準（1〜3層）は上書きしない。

## 自宅サーバーで動くもの

この repo は自宅サーバーの `~/apps/trendnews-autoReporting` に置いた場所のまま、systemd から動く（`README.md` の「自宅サーバー（Ubuntu）へのデプロイ」）。

| unit | 何をするか | いつ |
|---|---|---|
| `tech-radar-collect@<カテゴリ>.timer` | カテゴリごとに集めて Slack へ通知する | カテゴリごと。正本は `src/config/categories.ts` の `schedule`、drop-in は `npm run gen:systemd` が作る |
| `tech-radar-collect@neta_weekly` | ネタ週報。収集の後に `scripts/commit-archive.sh` が `archive/` を commit して push する | 日曜 09:00 |
| `tech-radar-keywords.timer` | キーワードの推移を通知し、`archive/*-keywords.md` を書く | 日曜 08:50 |
| `tech-radar-connpass.timer` | 金〜日のイベントを通知する | 木曜 20:00 |
| `tech-radar-api.service` | API（Hono）。常駐し、落ちたら5秒後に再起動する | 常時 |

## 見るもの

| 知りたいこと | 見る場所（自宅サーバーの `~/apps/trendnews-autoReporting` で） |
|---|---|
| 次にいつ動くか、前回いつ動いたか | `systemctl list-timers 'tech-radar-*'` |
| 1回の実行の出力 | `journalctl -u tech-radar-collect@<カテゴリ> --since today` |
| 実行ごとの結果と件数、エラー | `sqlite3 data/tech-radar.sqlite 'SELECT job_name, status, new_count, error_message FROM job_runs ORDER BY id DESC LIMIT 10;'` |
| ネタ週報の台帳が push されたか | GitHub の main に `chore: <日付> のネタ週報を記録` のコミットがあるか |

失敗の通知を Slack に送る仕組みは無い。止まっていることには、`job_runs` か `list-timers` で気づく。

## 失敗の読み方

- 1つの情報源の失敗では、unit は失敗にならない。全部の情報源が失敗したときだけ exit 1 になる。情報源ごとの失敗は `job_runs` の `error_message` を見る
- `Type=oneshot` なので再試行は無く、次の timer の起動でやり直す。Slack に送れなかった記事は、次の実行で送り直す（未通知の全件を送るため）
- `203/EXEC`：unit の `ExecStart` の node のパスが実体と合っていない。nvm で node を上げたときに起きる
- `226/NAMESPACE`：`ReadWritePaths` の書き込み先（`archive/` など）が無い。`scripts/deploy-minipc.sh` が作る
- カテゴリを廃止した後に毎回失敗する timer は、`/etc/systemd/system/` に残った古い timer。止め方は `README.md` の「カテゴリを廃止したとき」

## 渡すもの

- 止まっている timer、続けて失敗しているカテゴリ、欠けている日を、unit 名・日付・`job_runs` の該当行とともに書く
- 原因と、人が取る手（node のパスを直して `scripts/deploy-minipc.sh` を流し直す、古い timer を止めるなど）を案として書く。繰り返す詰まりには、ai-business-os の改善ボックスに起票する案を添える

## やらないこと

- `sudo bash scripts/deploy-minipc.sh`、`systemctl enable`・`disable`・`start` を自分で実行する。人が行う
- 秘密値の dotenv ファイルを読む、表示する
- 失敗した収集を、原因を確かめずに繰り返し手で動かす（SerpApi などの呼び出し回数を使う）
