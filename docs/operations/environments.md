# 環境と設定値の一覧

- 状態: 草案
- 更新日: 2026-12-30

この BI が動く環境と、各環境に置く設定値（Secrets、Variables、Environment、Vercel の環境変数）の一覧。値はこの文書に書かない（.claude/rules/security.md「秘密情報」、06 §3）。設定の手順は deploy.md、日々の運用は runbook.md、監視は monitoring.md。

2026-12-30: BI の Vercel のプレビューをやめ、production だけをビルドする形にした（依頼者の決定。06 §2.4、deploy.md 手順 6 の 5）。

2026-12-30: Actions の消費を減らすため、§2.2 の CI を `ci.yml`（軽い検査を 1 ジョブに）と `integration.yml`（変更したパスで動く）に分け、`daily.yml` の保険の実行をやめた（ADR 0014）。

2026-11-28: WP REST API の中継（`apps/wp-relay`。ADR 0011、レビュー中。2026-11-09 から本番で動いている）を §1〜§4、§7、§8 に足した。Vercel の「Hobby」の記述を、BI と中継が Pro のチームにある実態に合わせた。

## 1. 環境の一覧

| 環境 | 何が動くか | データの接続先 | URL | 本番の秘密 |
| --- | --- | --- | --- | --- |
| ローカル | 開発者の PC。`apps/batch` の pytest、`apps/web` の dev / build / E2E、`apps/wp-relay` の型検査と Vitest | Supabase ローカル（Docker、`pnpm -C tools/supabase-cli exec supabase --workdir ../.. start`。api 54421、db 54422） | `http://localhost:3000`（dev）、3100（E2E）、3101（check:headers） | 置かない（ローカルの `.env`、`apps/web/.env.local` はローカルの値だけ） |
| CI | GitHub Actions の `ci.yml` と `integration.yml`（PR と main への push。integration.yml は変更したパスで動く） | ジョブの中で起動する Supabase ローカル。GA4 と WP は偽物（07 §5） | ― | 渡さない（Secrets と Environment を参照しない） |
| 本番 | 日次バッチ（Actions の `daily.yml`）→ Supabase（本番プロジェクト）→ Vercel（BI）。バッチの WP の取得は Vercel の中継（`apps/wp-relay`、hnd1）を経由する | 本番の Supabase、GA4 Data API、takatsu-connect.com の WP REST API（中継経由） | BI は Vercel の既定のドメイン `<プロジェクト名>.vercel.app`（2026-11-07 の依頼者の決定。公開中の URL は README.md の「サービス情報」）。中継の URL はこの文書に書かない（Environment の Secret `WP_RELAY_URL`） | §3〜§5 |

- 中継に検証用の環境はない。Vercel のプレビューを作らず、production のデプロイだけを置く（ADR 0011 §1）。ローカルと CI では中継の関数をテストで直接呼び、WP は偽物にする（07）。
- 検証用の環境（ステージングの Supabase、Vercel のプレビュー）は作らない。BI のプロジェクトは Ignored Build Step を「Only build production」にして、main 以外のブランチをビルドしない（2026-12-30）。理由: 無料枠の Supabase プロジェクトを増やすと管理の手間と一時停止の対象が増える。画面の確認は CI 内の E2E とローカルで足りており、プレビューは使っていなかった（07 §2）。

## 2. 構成

### 2.1 本番の流れ

```
GitHub Actions（daily.yml、main、Environment production）
  ├─ WIF（OIDC → GCP STS → SA の短命トークン） → GA4 Data API
  ├─ 中継（Vercel の関数 apps/wp-relay、hnd1。GET /api/relay、Bearer トークン、許可リスト）
  │    └─ WP REST API（https://takatsu-connect.com/wp-json/wp/v2/、差分取得。日本の IP から）
  ├─ psycopg（batch_writer、shared pooler の session mode、verify-full + 固定 CA） → Supabase の internal.*
  └─ Deploy Hook（POST） → Vercel が main をビルド → ビルド時に anon キーで pub_* を読み、全ページを静的生成
```

- 対象サイトのホスティング（XServer）が国外からの API アクセスを禁止しているので、Actions から WP を直接読まない（ADR 0011）。国外制限は緩めない。
- Vercel のプロジェクトは BI と中継の 2 つで、環境変数を共有しない（§4）。

### 2.2 ワークフローの一覧

| ファイル | 起点 | ジョブ | 役割 | 権限 | Secrets |
| --- | --- | --- | --- | --- | --- |
| `.github/workflows/ci.yml` | `pull_request`、main への `push` | `checks` | 次の検査を 1 つのジョブで順に流す（1 つが落ちても残りは続ける）。静的検査: actionlint、gitleaks（全履歴、`--redact`）、`check_repo_rules.py`（S-10、S-15、S-01）。バッチ: ruff check、ruff format --check、mypy、pytest（単体。U）。BI: `pnpm run check`（ESLint、Prettier、tsc、Vitest、S-01 の名前、禁止語）。中継: `apps/wp-relay` の型検査と Vitest。依存の監査: pip-audit（S-08）、`pnpm audit --audit-level=high`（`apps/web` と `apps/wp-relay`） | `contents: read` | なし |
| `.github/workflows/integration.yml` | `pull_request` と main への `push` のうち、`apps/batch`、`apps/web`、`supabase`、`tools/supabase-cli`、`contracts`、このワークフロー、`supabase-local-env.sh` を変えたもの（`.md` を除く）。`workflow_dispatch` | `integration` | Supabase ローカルを起動 → pytest（I-DB、I-B）→ E2E のフィクスチャ → `pnpm run build` → `check:build`（S-14）→ `check:headers`（S-11）→ `e2e`（Chromium）。main への push のうち PR の merge コミットでは動かさない（PR で通っているため。ADR 0014） | 同上 | なし |
| `.github/workflows/daily.yml` | `schedule`（UTC 08:00。保険の 09:00 は 2026-12-30 にやめた。ADR 0014）、`workflow_dispatch` | `daily` / `backfill` / `publish_only` | 日次バッチ、バックフィル、Deploy Hook だけ（03 §2） | 最上位 `contents: read`。`daily` と `backfill` だけ `id-token: write` | Environment `production` とリポジトリの Secrets（§3） |
| `.github/workflows/wif-check.yml` | `workflow_dispatch` だけ | `wif-check` | WIF で認証して GA4 Data API を 1 回呼ぶ（状態コードと行数だけを出す） | `id-token: write`（このジョブ） | リポジトリの Secrets 3 つ |
| `.github/workflows/audit.yml` | `schedule`（毎週月曜 UTC 00:00）、`workflow_dispatch` | `pip-audit`、`pnpm-audit` | 依存の週 1 の監査（W-9） | `contents: read` | なし |
| `.github/workflows/heartbeat.yml` | `schedule`（毎週月曜 UTC 03:00）、`workflow_dispatch` | `heartbeat` | main の最新コミットが 45 日以上前なら `ops/heartbeat.txt` をコミット（03 §12） | `contents: write`（これだけ） | なし |

- すべてのジョブに `if: github.ref == 'refs/heads/main'` を付けている（ci.yml と integration.yml を除く）。`daily.yml` はさらに、リポジトリの Variable `DAILY_ENABLED` が `true` のときだけ動く。本番の設定が終わるまで、schedule が毎日失敗のメールを出さないようにするため。
- 中継をデプロイするワークフローはない。中継は main のチェックアウトから CLI でデプロイする（deploy.md 手順 8.5。Vercel のデプロイ用の秘密を GitHub に増やさないため。ADR 0011 §1）。
- `uses:` はすべて commit SHA で固定し、行末に版を書いた（版と SHA は親が 2026-11-07 に `gh api` で確認した事実票による）。
- actionlint v1.7.12 と gitleaks v8.30.1 はバイナリを取り、SHA-256 を確かめて動かす（`.github/scripts/install-tools.sh`。チェックサムは 2026-11-07 に `gh api repos/<owner>/<repo>/releases/tags/<tag>` の `assets[].digest` で確認）。gitleaks-action は使わない。
- pip-audit は `.github/requirements/audit.txt`（ハッシュ固定、2026-10-24 より前に公開された版だけで生成）から入れる。`apps/batch` の依存とは別のロック。

### 2.3 検査のファイル

| ファイル | 内容 |
| --- | --- |
| `.github/scripts/check_repo_rules.py` | 07 S-10 のワークフローの規律、S-15 の `.env.example` の形と名前の一覧、S-01 の名前（文書と検査の道具を除く）。`WP_RELAY_URL` と `WP_RELAY_TOKEN` を `daily` と `backfill` のジョブだけが参照することも検査する。標準ライブラリだけ。ローカルでも `python .github/scripts/check_repo_rules.py` で動く |
| `.github/scripts/install-tools.sh` | actionlint と gitleaks を固定の版とチェックサムで入れる |
| `.github/scripts/pip-audit.sh` | pip-audit。例外の ID は理由つきでこのファイルに書く |
| `.github/scripts/supabase-local-env.sh` | CI の Supabase ローカルの接続情報を `GITHUB_ENV` に書く。`batch_writer` のパスワードはジョブの中で生成する使い捨ての値 |
| `.gitleaks.toml` | gitleaks の既定のルール + S-09 のパターン（JWT、`sb_secret_`、パスワードつきの Postgres の URL、pooler の URL、Deploy Hook の URL、SA の JSON 鍵） |
| `.github/dependabot.yml` | github-actions、pip（`/apps/batch`、`/.github/requirements`）、npm（`/apps/web`、`/apps/wp-relay`）。すべて `cooldown` つき。自動 merge はしない |

## 3. GitHub の Secrets、Variables、Environment

| 名前 | 種類 | 置き場所 | 使うジョブ | 設定する人 | 手順 |
| --- | --- | --- | --- | --- | --- |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | Secret | リポジトリ（Settings → Secrets and variables → Actions） | `daily`、`backfill`、`wif-check` | 依頼者 | deploy.md 手順 1 |
| `GCP_SERVICE_ACCOUNT` | Secret | リポジトリ | 同上 | 依頼者 | 手順 1 |
| `GA4_PROPERTY_ID` | Secret | リポジトリ | 同上 | 依頼者 | 手順 1 |
| `SUPABASE_BATCH_DB_URL` | Secret | Environment `production` だけ。リポジトリの Secret に同名を置かない（W-3） | `daily`、`backfill` の実行のステップだけ | 依頼者 | 手順 5 |
| `VERCEL_DEPLOY_HOOK_URL` | Secret | Environment `production` だけ | `daily`、`backfill`、`publish_only` の実行のステップだけ | 依頼者 | 手順 7 |
| `WP_RELAY_URL` | Secret | Environment `production` だけ。公開の YAML に URL を書かない | `daily`、`backfill` の実行のステップだけ（`publish_only` には渡さない） | 依頼者 | 手順 8.5 |
| `WP_RELAY_TOKEN` | Secret | Environment `production` だけ。同じ値を Vercel の中継のプロジェクトにも置く（§4） | 同上 | 依頼者 | 手順 8.5。ローテーションは runbook.md §8.6 |
| `production` | Environment | リポジトリ（Settings → Environments）。Deployment branches を main だけに限る | `daily.yml` の 3 ジョブだけ | 依頼者 | 手順 5 |
| `DAILY_ENABLED` | Variable | リポジトリ（Settings → Secrets and variables → Actions → Variables）。値は `true` のときだけ有効 | `daily.yml` の実行の条件 | 依頼者 | 手順 8 |

- 2026-11-07 に `gh api repos/takatsu-connect/access-analyzer/environments` で、Environment がまだ 1 つもないことを確かめた（その後、deploy.md 手順 5 で `production` を作成済み）。
- `WP_RELAY_URL` と `WP_RELAY_TOKEN` は、両方あるか両方ないかだけをバッチが受ける。片方だけなら起動時の検証で失敗する（03 §16）。
- `GITHUB_RUN_ID` は Actions が自動で設定し、バッチが `batch_run` に記録する（数字だけを受ける。`env.py`）。設定は不要。
- 失敗通知のための Secret は置かない（GitHub の失敗メール。Q-12）。

## 4. Vercel の環境変数と設定

Vercel のプロジェクトは 2 つ。BI（`apps/web`）と中継（`apps/wp-relay`。ADR 0011 のプロジェクト名は `takatsu-connect-wp-relay`）。どちらも Small Piece のチーム（Pro）にある。要件 Q-06 の回答は Hobby の想定だったが、依頼者の判断で Pro のチームに置いた（非商用）。2 つのプロジェクトは環境変数を共有しない。

### 4.1 BI のプロジェクト

| 名前 / 項目 | 値の置き場所 | 対象 | 設定する人 |
| --- | --- | --- | --- |
| `SUPABASE_URL` | Vercel の Environment Variables（`NEXT_PUBLIC_` を付けない） | Production だけ（プレビューは作らない。06 §2.4） | 依頼者 |
| `SUPABASE_ANON_KEY` | 同上 | 同上 | 依頼者 |
| Root Directory | `apps/web` | プロジェクト | 依頼者 |
| Build Command | `apps/web/vercel.json` の `buildCommand`（画面の設定より優先される）。値は `pnpm run build && pnpm run check:build`（ADR 0010 の 7。`check:build` が失敗したらビルドが失敗し、前のデプロイが残る） | プロジェクト | リポジトリで管理する |
| Deploy Hook | Settings → Git → Deploy Hooks。ブランチ main。URL は GitHub の Environment の Secret にだけ置く | プロジェクト | 依頼者 |
| Deployment Protection | Standard Protection（本番ドメイン以外のデプロイの URL を閉じる） | プロジェクト | 依頼者 |
| Web Analytics、Speed Insights、Toolbar | 使わない（2026-11-07 の依頼者の決定。06 §6 の CSP とも合う） | プロジェクト | 依頼者 |

- BI 自身の閲覧の計測に使う `BI_GA4_MEASUREMENT_ID`（ADR 0013、FR-77）は、BI のプロジェクトの Production にだけ置く。値は測定 ID で秘密ではない。空なら計測も CSP の追加もしない。
- Vercel のアカウント所有者（NFR-60）: 未記入。依頼者が §7 に書く。

### 4.2 中継のプロジェクト

| 名前 / 項目 | 値の置き場所 | 対象 | 設定する人 |
| --- | --- | --- | --- |
| `WP_RELAY_TOKEN` | Vercel の Environment Variables（Sensitive）。GitHub の Environment `production` の Secret と同じ値。64 文字以上 | Production だけ（Preview と Development に置かない） | 依頼者 |
| リージョン、上限時間 | `apps/wp-relay/vercel.json`（regions `["hnd1"]`、`maxDuration` 25） | プロジェクト | リポジトリで管理する |
| Git 連携 | 付けない。main のチェックアウトから CLI で production だけをデプロイする（deploy.md 手順 8.5）。プレビューを作らない | プロジェクト | 依頼者 |
| Deployment Protection | Standard Protection を有効にする（ADR 0011 §3。認証の手段にはしない。認証は関数の中のトークンの検査） | プロジェクト | 依頼者 |
| Supabase、GA4、Deploy Hook の値 | 置かない | ― | ― |

- トークンが未設定または空なら、中継はすべての要求を 401 で拒否する（fail closed）。止め方は runbook.md §14.1。
- 未確認: Vercel Firewall のレート制限を `/api/relay` に掛けられるか、費用の上限と通知を設定できるか、中継で Pro の追加費用が発生するか、基盤のログの項目と保持期間、環境変数を変えたときの過去のデプロイの値（このため、トークンを変えたら過去のデプロイを削除する。runbook.md §8.6）、hnd1 の出口 IP が日本であり続けるか（ADR 0011「未確認の事項」）。

## 5. Supabase

| 項目 | 内容 | 置き場所 | 設定する人 |
| --- | --- | --- | --- |
| 本番プロジェクト | 作成済み（2026-11-04）。マイグレーションは 0001〜0008 を適用済み（2026-11-28 に `migration list` で確認。0009 は未適用） | Supabase | 依頼者 |
| `postgres` のパスワード | マイグレーションの適用（`supabase db push`）のときに入力する。保存先はパスワード管理ツール（依頼者の管理）とし、リポジトリ、Actions、Vercel に置かない（06 §3） | 依頼者のパスワード管理ツール | 依頼者 |
| `batch_writer` のパスワード | 英数字 32 文字以上のランダム値（ADR 0009）。SQL エディタで設定し、接続文字列にして Environment の Secret にだけ置く | Environment `production` | 依頼者 |
| CA | `apps/batch/certs/supabase-root-2021.crt`（Supabase Root 2021 CA。SHA-256 指紋 `80:70:25:AD:50:D4:ED:21:9D:2C:9C:7D:29:9C:00:4F:82:4E:B0:0C:F7:F6:5A:FE:F6:07:D0:7B:72:E6:CA:FA`、有効期限 2031-04-26。pooler のサーバー証明書の有効期限は 2030-03-11。ADR 0009） | リポジトリ（秘密ではない） | ― |
| service role キー | 使わない。どこにも置かない | ― | ― |

## 6. GCP

| 項目 | 値 |
| --- | --- |
| プロジェクト | `affable-enigma-513514-q8`（番号 359672952827） |
| SA | `sa-takatsu-connect-ga4@affable-enigma-513514-q8.iam.gserviceaccount.com`（GA4 プロパティの閲覧者。GCP のロールは持たない） |
| WIF のプール / プロバイダ | `github` / `access-analyzer`（作成済み。2026-11-08 に deploy.md 手順 1・2 を完了し、`wif-check` が 200）。属性条件は repository、repository_id（1443616803）、ref = refs/heads/main |
| JSON 鍵 | 動作確認後に削除する（deploy.md 手順 11） |

## 7. 権限を持つ人

| 対象 | 権限 | 人 | 備考 |
| --- | --- | --- | --- |
| GitHub organization `takatsu-connect` | Owner | 依頼者（メンバー 2 アカウント） | 2FA 必須を有効化済み（initial_setup.md §1） |
| GCP プロジェクト | 所有者 | 依頼者 | SA の「サービス アカウント トークン作成者」をローカル確認用に付与済み。WIF 移行後に不要なら外す（deploy.md 手順 11） |
| Supabase の organization / プロジェクト | 未記入 | 依頼者が記入 | 多要素認証の状態を記入する（ADR 0009 確認項目 4） |
| Vercel のチーム（Small Piece、Pro。BI と中継の 2 プロジェクト） | 所有者 | 未記入（NFR-60） | 依頼者が記入。チームのメンバーと権限、2 要素認証の状態は未確認（ADR 0011「未確認の事項」） |
| GA4 プロパティ | 管理者 | 未記入 | SA は閲覧者 |

## 8. 確認が要ること

1. Vercel のプロジェクト名（= `<プロジェクト名>.vercel.app` の URL）。
2. Supabase CLI の版。CI とローカルは `tools/supabase-cli` の `package.json`（`supabase` 3.0.0）と `pnpm-lock.yaml` で、依存の依存まで固定した（2026-11-24。それまでは `npx supabase@3.0.0`）。2026-11-29 に Dependabot の PR #19 で 3.1.0 に上げた（公開は 2026-11-09 で 2 週間たっている。CI の結合テストは合格）。以下は 3.0.0 のときの記録。3.0.0 が npm にあること、後処理のスクリプトを持たないこと、OS ごとの実行ファイルが `optionalDependencies` で入ることは 2026-11-24 に `pnpm view` で確かめた。3.0.0 はローカルの `supabase/.temp/cli-latest` に残っていた値で、npm に同じ版があるか、公開日（2 週間たっているか）、`start -x` の除外名と `status -o env` の出力の名前（`ANON_KEY` か `SUPA_ANON_KEY` か、anon キーが JWT か新しい publishable キーか）は確かめていない。context7（supabase/cli、2026-11-07）では、`-x` の不正な名前は警告だけで続行し、名前は版によって `storage-api` / `storage`、`edge-runtime` / `edgeRuntime` などと違う。
3. pnpm は Node に付いている corepack で入れる（`corepack enable`。版は apps/web/package.json の `packageManager`）。`pnpm/action-setup` はリポジトリの Action の許可リスト（GitHub 製、Marketplace の認証済み、`google-github-actions/*`）にないので使わない（2026-11-07、最初の CI で判明）。
4. Vercel のビルドが `packageManager: pnpm@10.6.5` を使うか（corepack の扱い）。Node は `engines.node: 24.x` を読む見込み。
5. ~~Vercel の Git の設定で、fork からの PR のプレビューをビルドしない設定の名前と既定値~~ → 2026-12-30 に Ignored Build Step の「Only build production」でプレビューそのものを止めた（deploy.md 手順 6 の 5）。
6. Standard Protection で `<プロジェクト名>.vercel.app` が「本番ドメイン」として公開のまま残ること（Vercel Docs「Deployment Protection」、2026-11-07 確認: Standard Protection は本番ドメイン以外をすべて保護し、本番の生成 URL も制限される）。
7. 中継について未確認のこと（§4.2 の末尾）。Firewall のレート制限、費用の上限と通知、基盤のログの項目と保持期間、環境変数の変更と過去のデプロイの関係、hnd1 の出口 IP。
