# デプロイ手順（初回の本番化と通常の更新）

- 状態: 草案
- 更新日: 2026-12-30

## 0. この文書の使い方

- 初回の本番化（§1）は、手順 1 から順に 1 つずつ実行する。各手順に「確かめ方」と「戻し方」を書いた。確かめ方が通らなければ次へ進まない。
- **本番を変える手順には「依頼者の確認が要る」と書いた。** エージェントはこれらを実行しない。依頼者が実行するか、依頼者が内容を確かめて指示したときだけ行う。
- 値（パスワード、接続文字列、Hook の URL、プロパティ ID、PROJECT-REF、pooler の host）は、この文書、Issue、コミットメッセージ、チャット、ログに書かない（NFR-44）。コマンドの例の `<...>` はその場で置き換え、置き換えた後のコマンドを保存しない。
- 前提: `.github/` のワークフローが main に push されていること（親が監査の後に push する）。push した時点では `DAILY_ENABLED` がないので、`daily.yml` は動かない。`ci.yml`、`audit.yml`、`heartbeat.yml` は Secrets を使わないので、この時点から動いてよい。
- 設定値の一覧は environments.md。

| 手順 | 内容 | 本番を変えるか | 所要の目安 |
| --- | --- | --- | --- |
| 1 | WIF を作り、リポジトリの Secrets 3 つを登録する | 変える（GCP、GitHub） | 20 分 |
| 2 | `wif-check` を流す | 変えない（GA4 を 1 回読む） | 5 分 |
| 3 | 本番の Supabase にマイグレーションを適用する | 変える（Supabase） | 20 分 |
| 4 | `batch_writer` のパスワードを設定する | 変える（Supabase） | 10 分 |
| 5 | GitHub の Environment `production` と `SUPABASE_BATCH_DB_URL` | 変える（GitHub） | 10 分 |
| 6 | Vercel のプロジェクトと環境変数 | 変える（Vercel） | 20 分 |
| 7 | Deploy Hook と Standard Protection | 変える（Vercel、GitHub） | 10 分 |
| 8 | `DAILY_ENABLED` と `publish_only` の試し | 変える（GitHub） | 10 分 |
| 8.5 | WordPress 取得の中継のデプロイ（`apps/wp-relay`。CLI で main から。ADR 0011） | 変える（Vercel、GitHub） | 30 分 |
| 9 | 初回の backfill（手順 8.5 が前提。直前に `DAILY_ENABLED` を `true` にする） | 変える（Supabase のデータ、Vercel のデプロイ） | 20 分 |
| 10 | A-11 の実機確認 | 一部変える（確認用の一時ブランチ） | 30 分 |
| 11 | JSON 鍵と一時的なロールを消す | 変える（GCP、ローカル） | 10 分 |

## 1. 初回の本番化

### 手順 1: WIF を作り、Secrets を登録する（依頼者の確認が要る）

1. docs/operations/initial_setup.md §2「GCP 側の手順」の 2〜6 を実行する（1 の API の有効化は 2026-11-03 に実行済み）。手順 4 の `--attribute-condition` は repository、repository_id（1443616803）、ref（refs/heads/main）の 3 つを含むことを目で確かめる。
2. GitHub の Settings → Secrets and variables → Actions → Repository secrets に、`GCP_WORKLOAD_IDENTITY_PROVIDER`（手順 6 の出力）、`GCP_SERVICE_ACCOUNT`、`GA4_PROPERTY_ID` を登録する。ブラウザの画面から入力する（シェルの履歴に残さない）。

確かめ方:

```
gcloud iam workload-identity-pools providers describe access-analyzer --project=affable-enigma-513514-q8 --location=global --workload-identity-pool=github --format="value(attributeCondition)"
```

```
gh secret list --repo takatsu-connect/access-analyzer
```

1 つ目が 3 つの条件を含み、2 つ目に 3 つの名前が出る（値は出ない）。

戻し方: `gcloud iam workload-identity-pools providers delete access-analyzer ...`（同じ `--project`、`--location`、`--workload-identity-pool`）と、手順 5 の `add-iam-policy-binding` を `remove-iam-policy-binding` に替えて実行する。Secrets は `gh secret delete <名前> --repo takatsu-connect/access-analyzer`。

### 手順 2: wif-check を流す（GA4 を 1 回読むだけ。本番は変えない）

1. GitHub の Actions → `wif-check` → Run workflow。ブランチは main を選ぶ。

```
gh workflow run wif-check.yml --repo takatsu-connect/access-analyzer --ref main
```

確かめ方: ジョブのログの最後の行が `status=200 rows=1`（行数は 1 以上）。応答の本文とトークンはログに出ない。

- `status=403`: SA に GA4 プロパティの閲覧者が付いていないか、Data API が無効。
- 認証のステップで失敗: 属性条件（main 以外から実行していないか）、`roles/iam.workloadIdentityUser` の付与、Secrets の名前を見る。
- `status=000`: 接続の失敗。再実行する。

戻し方: 不要（何も書き込まない）。

### 手順 3: 本番の Supabase にマイグレーションを適用する（依頼者の確認が要る）

事前に ADR 0009 の確認項目 2（SSL の強制を有効にする）と確認項目 3（SQL エディタの履歴、AI 機能の扱い）を Supabase のダッシュボードで確かめる。結果は値を含めずに Issue か ADR に残す。

Supabase CLI は、版と依存の依存を `tools/supabase-cli` の `package.json` と `pnpm-lock.yaml` で固定したものを使う（監査 2026-11-07 の M-2、2026-11-09 の M-3）。`npx supabase@<版>` はロックなしで取り込むので使わない。最初に 1 回、リポジトリ直下で入れる。

```
pnpm -C tools/supabase-cli install --frozen-lockfile
```

以下のコマンドはリポジトリ直下で実行する。`--workdir ../..` は `tools/supabase-cli` から見たリポジトリ直下（`supabase/` のある場所）を指す。pnpm を corepack 経由で使っている環境では、`-C` を付けた呼び方が「pnpm の版が違う」で止まる（corepack は実行した場所の `package.json` で版を選ぶ）。そのときは `tools/supabase-cli` に移動して、`-C tools/supabase-cli` を外した形で実行する。

1. 本番プロジェクトにつなぐ。`<PROJECT-REF>` はダッシュボードの URL にある英数字。

```
pnpm -C tools/supabase-cli exec supabase --workdir ../.. link --project-ref <PROJECT-REF>
```

2. 適用する前に、適用されるマイグレーションの一覧を見る。

```
pnpm -C tools/supabase-cli exec supabase --workdir ../.. migration list --remote
```

- `migration list`、`db push`、`db query` は、`--remote` を付けないとローカルの Supabase に向く（CLI 3.0.0 と 3.1.0 で確認。出力の先頭の `Target:` で向き先が分かる）。本番に向けるときは必ず `--remote` を付ける。
- 適用の前に `db push --remote --dry-run` で、適用されるマイグレーションを確かめてもよい。

3. 適用する。`postgres` のパスワードを求められたら、パスワード管理ツールから貼り付ける。

```
pnpm -C tools/supabase-cli exec supabase --workdir ../.. db push --remote
```

- Claude Code などのエージェントから実行すると、CLI は確認を求めずに止まる（`HostedMutationConsentRequiredError`。何も変わらない）。依頼者の了解を得てから `--yes` を付けて実行し直す。
- `supabase login` は対話できる端末でしか動かない（Claude Code の `!` からは `LoginMissingTokenError` で止まる）。別の PowerShell で `tools/supabase-cli` に移動して `pnpm exec supabase login` を実行する。ログインの情報はその PC の中で共有される。

- **`--include-seed` を付けない。** `supabase/config.toml` の seed は E2E 用の架空のデータ（`supabase/seed/test/`）で、本番に入れてはいけない。
- ダッシュボードの SQL エディタでスキーマを手で変えない（.claude/rules/security.md「Supabase」）。

確かめ方:

1. 上の `migration list --remote` で、すべてのマイグレーションが Local と Remote の両方に並ぶ。
2. `supabase/checks/anon_privileges.sql` と `supabase/checks/batch_writer_privileges.sql` を本番で実行し、どちらも 0 行（I-DB-01、I-DB-18 (10) を本番で確かめる。A-11）。2026-11-24 から、この 2 つは実行する役割に左右されない（`information_schema` を読まない）ので、Supabase CLI の読み取り専用の問い合わせで流せる。SQL エディタに貼って実行してもよい（保存済みのスニペットにしない）。CLI が 403 を返すときは、対象のプロジェクトの見えるアカウントで `login` し直す。

```
pnpm -C tools/supabase-cli exec supabase --workdir ../.. db query --remote --read-only -f supabase/checks/anon_privileges.sql
pnpm -C tools/supabase-cli exec supabase --workdir ../.. db query --remote --read-only -f supabase/checks/batch_writer_privileges.sql
```
3. `select rolcanlogin from pg_roles where rolname = 'batch_writer';` が `false`（パスワードの設定前は login できない。I-DB-18 (3)）。

戻し方: スキーマを戻すときは、戻すためのマイグレーションを書いて PR で入れる（手で戻さない）。適用の途中で失敗した場合は、`migration list` でどこまで入ったかを確かめ、原因を直したマイグレーションで続きを入れる。初回でデータがまだないなら、Supabase のプロジェクトを作り直す方法もある（そのときは URL と anon キーが変わる）。各マイグレーションが 1 トランザクションで適用されるかは確かめていない（§4）。

### 手順 4: batch_writer のパスワードを設定する（依頼者の確認が要る）

スクリプトを使うのが簡単である。`python ops/set_batch_writer_password.py` は、パスワードを作り、SCRAM-SHA-256 の検証子にして本番に設定し、手順 5 の Secret `SUPABASE_BATCH_DB_URL` まで登録する（平文は画面にも SQL にも出ない）。前提は、手順 3 の `install` と `link` が済んでいて、Supabase CLI が対象のプロジェクトの見えるアカウントでログインしていること、`gh` がこのリポジトリに書き込めること、手順 5 の Environment `production` があること。`login` は対話できる端末で実行する（Claude Code の `!` では動かない）。

スクリプトを使わないときは、次の手作業で行う。

1. 自分の PC で、英数字 40 文字のランダムな値を作る（ADR 0009: URL エンコードの要らない英数字、32 文字以上）。

```
python -c "import secrets, string; print(''.join(secrets.choice(string.ascii_letters + string.digits) for _ in range(40)))"
```

2. Supabase の SQL エディタで次を実行する（新しいタブで。保存済みのスニペットにしない。実行後にタブを閉じ、確認項目 3 の結果に従って履歴を消す）。

```sql
alter role batch_writer login password '<作った値>';
```

3. ダッシュボードの Connect → Session pooler の接続文字列を見て、host とポート（5432）を控える。接続文字列は次の形だけにする。クエリ文字列（`?sslmode=` など）を付けない。付けるとバッチが起動時に `validation` で止まる（ADR 0009「TLS」）。

```
postgresql://batch_writer.<PROJECT-REF>:<作った値>@<POOLER-HOST>:5432/postgres
```

この文字列は手順 5 で Environment の Secret に貼り、PC には残さない。

確かめ方: `select rolcanlogin, rolconnlimit from pg_roles where rolname = 'batch_writer';` が `true`、`2`。接続できるかは手順 9 の backfill で分かる。

戻し方: `alter role batch_writer nologin;`（パスワードは残るが login できない）。

### 手順 5: GitHub の Environment と Secret（依頼者の確認が要る）

1. Settings → Environments → New environment。名前は `production`。
2. Deployment branches and tags を「Selected branches and tags」にし、`main` だけを足す。Required reviewers は付けない（付けると schedule の実行が承認待ちで止まる）。
3. Environment secrets に `SUPABASE_BATCH_DB_URL`（手順 4 の文字列）を足す。
4. リポジトリの Secrets に同じ名前がないことを確かめる（W-3）。

確かめ方:

```
gh api repos/takatsu-connect/access-analyzer/environments/production --jq ".deployment_branch_policy"
```

```
gh api repos/takatsu-connect/access-analyzer/environments/production/deployment-branch-policies --jq ".branch_policies[].name"
```

```
gh secret list --repo takatsu-connect/access-analyzer --env production
```

1 つ目が `custom_branch_policies: true`、2 つ目が `main` だけ、3 つ目に `SUPABASE_BATCH_DB_URL` が出る。`gh secret list --repo takatsu-connect/access-analyzer`（リポジトリの Secrets）にこの名前が出ない。

戻し方: Environment の Secret を消す（`gh secret delete SUPABASE_BATCH_DB_URL --repo takatsu-connect/access-analyzer --env production`）か、Environment ごと消す。

Environment のブランチ制限が organization のプランで使えないと分かったら、ここで止めて ADR 0009 の代替（GCP Secret Manager）を親に相談する。

### 手順 6: Vercel のプロジェクトと環境変数（依頼者の確認が要る）

1. Vercel（Small Piece チーム、Pro）で Add New → Project → GitHub の `takatsu-connect/access-analyzer` を選ぶ。Vercel の GitHub App のインストールでは「Only select repositories」にしてこのリポジトリだけを許可する。
2. 設定:
   - Root Directory: `apps/web`
   - Framework Preset: Next.js
   - Build Command: `pnpm run build && pnpm run check:build`。2026-11-24 から `apps/web/vercel.json` の `buildCommand` に書いてあり、画面の設定より優先される（監査 2026-11-09-pre-launch の M-2。画面の設定が変わっても検査が外れない）。変えるときは `vercel.json` を変える。
     - `pnpm run build` は最初に `.next/cache/fetch-cache` を消す。Vercel は Build Cache を引き継ぐので（Vercel Docs「Deploy Hooks」の Build Cache、2026-11-07 確認）、古いデータのページが混ざるのをこれで防ぐ。
     - `check:build` が失敗すると Build Command が 0 以外で終わり、デプロイは失敗して前のデプロイが残る（ADR 0010 の 7）。
   - Install Command、Output Directory: 既定のまま。
3. Environment Variables に `SUPABASE_URL` と `SUPABASE_ANON_KEY`（Supabase の Project Settings → API）を Production に入れる。名前に `NEXT_PUBLIC_` を付けない。プレビューは作らないので Preview には要らない（2026-12-30 より前に入れた値が残っていても害はない）。
4. Web Analytics、Speed Insights、Toolbar を有効にしない（2026-11-07 の決定）。Settings の該当の項目が無効であることを確かめる。
5. Settings → Build and Deployment → Ignored Build Step の Behavior を「Only build production」にして保存する（2026-12-30、依頼者の決定。06 §2.4）。main 以外のブランチ（作業ブランチ、Dependabot、beads の同期が作る `__dolt_remote_info__`）と fork からの PR のプレビューをビルドしない。main への push と Deploy Hook は production なのでビルドされる。
6. Deploy する。この時点では本番の Supabase にデータがないので、ビルドかその後の検査が失敗しうる。失敗しても、手順 9 の backfill の後の Deploy Hook で作り直されるので進めてよい。

確かめ方: Deployments に main のビルドが出る。ビルドログに `SUPABASE_URL` の値や anon キーが出ていない（件数だけ）。

戻し方: Settings → Advanced → Delete Project。

### 手順 7: Deploy Hook と Standard Protection（依頼者の確認が要る）

1. Vercel の Settings → Git → Deploy Hooks で、名前 `daily-batch`、ブランチ `main` の Hook を作る。表示された URL をコピーする。
2. GitHub の Environment `production` の Secrets に `VERCEL_DEPLOY_HOOK_URL` として貼る。他の場所（リポジトリの Secrets、PC のメモ）に置かない。
3. Vercel の Settings → Deployment Protection で、Vercel Authentication を有効にし、範囲を Standard Protection にする。Standard Protection は本番ドメイン以外のすべてのデプロイを保護する（Vercel Docs「Deployment Protection」、2026-11-07 確認。Hobby でも使える）。
4. Settings → Domains に、本番ドメインとして `<プロジェクト名>.vercel.app` があることを確かめる。

確かめ方:

- `gh secret list --repo takatsu-connect/access-analyzer --env production` に `VERCEL_DEPLOY_HOOK_URL` が出る。
- ログインしていないブラウザ（プライベートウィンドウ）で `https://<プロジェクト名>.vercel.app/` が開き、デプロイごとの URL（Deployments の各行の URL）はログインを求められる。

戻し方: Hook を消す（Settings → Git → Deploy Hooks）。Deployment Protection を元の設定に戻す。

### 手順 8: DAILY_ENABLED と publish_only の試し（依頼者の確認が要る）

> **順序の注記**: `publish_only` は WordPress を読まないので、この手順は中継なしで通る。一方、手順 9 の backfill と schedule の `daily` は、手順 8.5 で中継を入れるまで wp_fetch で失敗する（国外制限。ADR 0011）。この手順の試しが終わったら `DAILY_ENABLED` を `false` に戻し、手順 8.5 に進む。`true` のままだと、JST 17:00 と 18:00 の `daily` が失敗してメールが届く。

1. Settings → Secrets and variables → Actions → Variables → New repository variable。名前 `DAILY_ENABLED`、値 `true`。

```
gh variable set DAILY_ENABLED --body true --repo takatsu-connect/access-analyzer
```

2. Deploy Hook だけを試す。

```
gh workflow run daily.yml --repo takatsu-connect/access-analyzer --ref main -f mode=publish_only
```

確かめ方: `publish_only` のジョブが成功し、`daily` と `backfill` は skipped。Vercel の Deployments に Deploy Hook から始まったビルドが出る。

- この時点から、毎日 JST 17:00 と 18:00 に `daily` が動く。手順 9 を同じ日の 17:00 より前に終えるか、終えるまで次の戻し方で止めておく。

戻し方: `gh variable set DAILY_ENABLED --body false --repo takatsu-connect/access-analyzer`（または変数を消す）。以後の schedule はジョブが skipped になり、失敗のメールも出ない。

### 手順 8.5: WordPress 取得の中継のデプロイ（依頼者の確認が要る）

対象サイトは国外からの API アクセスを禁止しているので、Actions のバッチは WordPress を日本の IP の中継（Vercel の関数、hnd1）経由で読む（ADR 0011）。この手順が終わるまで、手順 9 の backfill は wp_fetch で失敗する。

#### 前提

- 中継は Vercel プロジェクト `takatsu-connect-wp-relay`（Small Piece チーム、Pro）。BI とは別のプロジェクトで、環境変数を共有しない。Supabase の接続情報と GA4 の認証を持たせない。
- **Git 連携を付けない。** プレビューも作らない。fork や未 merge のブランチのコードが Vercel の上で動く経路をなくすため（ADR 0011 §1）。Actions からもデプロイしない。
- コマンドはリポジトリの最上位を起点に、Git Bash で実行する（`<` のリダイレクトを使うため）。
- `apps/wp-relay` の中に秘密のファイル（`.env` など）を置かない。`vercel deploy` が `.gitignore` 済みのファイルをアップロードするかは未確認（実装監査の未確認の項目）。

実行の前に、次を依頼者が Vercel の画面で確かめる。

1. Settings → Git で、Git の接続がない。あれば外す（現状の有無は未確認）。
2. Settings → Deployment Protection で、Vercel Authentication が有効で、範囲が Standard Protection である（プレビューの URL を閉じる次の層。production ドメインは保護されないので、認証は中継のトークンで行う）。
3. 同じ画面の Protection Bypass for Automation に秘密が残っていない。残っていれば無効化する（試験のときに作ったものを残さない）。
4. Deployments に試験のときのデプロイが残っていれば削除する。削除の画面操作は未確認（§4）。

#### トークンを作って Vercel に登録する

トークンは 64 文字の英数字をランダムに作り、画面に出さない。一時ファイルは `credentials/`（.gitignore 済み）にだけ置く。

1. トークンを作る（出力なし）。

```
python -c "import secrets,string,pathlib; a=string.ascii_letters+string.digits; pathlib.Path('credentials/wp_relay_token.txt').write_bytes(''.join(secrets.choice(a) for _ in range(64)).encode())"
```

2. 長さを確かめる。`64` と出る（値は出ない）。

```
wc -c credentials/wp_relay_token.txt
```

3. クリップボードに入れる（画面に出さない）。

```
clip.exe < credentials/wp_relay_token.txt
```

4. Vercel の `takatsu-connect-wp-relay` の Settings → Environment Variables で、名前 `WP_RELAY_TOKEN`、環境は **Production だけ**、種類は **Sensitive** にして貼り付ける。Preview と Development には入れない。Sensitive で登録できるかは未確認で、できなければここで止めて親に相談する。
5. 登録の後、クリップボードを別の文字列で上書きする。ファイルはこの手順の Secret の登録まで残す。

#### main のチェックアウトからデプロイする

1. main に切り替えて最新にする。

```
git switch main
```

```
git pull --ff-only origin main
```

2. 未コミットの変更がないことを確かめる。何か出たら進まない。

```
git status --short
```

3. デプロイするコミットを確かめる。次の 2 つが同じ値であること。

```
git rev-parse HEAD
```

```
git rev-parse origin/main
```

4. そのコミットの CI が成功していることを確かめる（main には必須チェックがないので、失敗したコミットも main に入りうる。実装監査 L-2）。`<SHA>` は上の値。`wp-relay` の行が `success` であること。行がない、実行中、失敗のときは進まない。

```
gh api "repos/takatsu-connect/access-analyzer/commits/<SHA>/check-runs?per_page=100" --jq ".check_runs[] | [.name, .conclusion] | @tsv"
```

5. `apps/wp-relay` に秘密のファイルがないことを一覧で確かめる。

```
ls -A apps/wp-relay
```

6. `apps/wp-relay` に移り、Small Piece チームの `takatsu-connect-wp-relay` にリンクする。別のプロジェクトを選ばない。新しいプロジェクトを作らない。`vercel link` の挙動と Vercel CLI の版の指定は未確認なので、実行前に `vercel link --help` と `vercel deploy --help` で確かめる。

```
cd apps/wp-relay
```

```
vercel link
```

7. リポジトリに入らないことを確かめる。`.vercel` と表示されること。何も表示されなければ進まない。

```
git check-ignore .vercel
```

- `vercel link` は、`.vercel` のほかに `apps/wp-relay/.env.local`（プロジェクトの環境変数を書き出したもの）と `apps/wp-relay/.gitignore` を作ることがある（2026-11-09 に確認）。どちらもリポジトリに入れない。`git status --short` で確かめ、出ていれば消してから次に進む。`.env.local` にはトークンが入りうるので、中身を表示しない。

8. Settings → Git で、リンクの結果 Git の接続が付いていないことをもう一度確かめる。
9. production へデプロイする。**`--prod` なしの `vercel` や `vercel deploy` は使わない**（プレビューができる）。

```
vercel deploy --prod
```

環境変数は、登録の後のデプロイに入る。トークンを登録する前にデプロイした場合は、もう一度この手順でデプロイする。

#### GitHub の Environment に Secret を登録する

リポジトリの最上位に戻り、Environment `production` にだけ登録する。リポジトリの Secrets に置かない。

1. `WP_RELAY_URL` を登録する。プロンプトに production ドメインのオリジンを入れる（`https://<production ドメイン>`。末尾の `/` とパスを付けない。バッチの起動時の検証で拒否される）。デプロイごとの URL を入れない。

```
gh secret set WP_RELAY_URL --repo takatsu-connect/access-analyzer --env production
```

2. `WP_RELAY_TOKEN` を登録する。

```
gh secret set WP_RELAY_TOKEN --repo takatsu-connect/access-analyzer --env production < credentials/wp_relay_token.txt
```

3. 一時ファイルを消す。

```
rm credentials/wp_relay_token.txt
```

4. 片方だけの登録はバッチの起動時の検証で失敗するので、次の確かめ方で 2 つそろっていることを見る。

#### 確かめ方

中継の動作の確認で WordPress に問い合わせない（ADR 0011 §7）。下の 401 の確認はトークンの検査で止まり、WordPress には届かない。

| 項目 | 確かめ方 | 期待 |
| --- | --- | --- |
| 関数が 1 つ | そのデプロイの画面の Functions / Output | `api/relay` だけ。`package.json` や `tests/` が配信の対象になっていないことも見る（配信の有無は未確認の事項） |
| プレビューがない | Deployments の一覧 | production のデプロイだけ |
| トークンなしで 401 | `curl -s -o /dev/null -w "%{http_code}\n" https://<production ドメイン>/api/relay` を 1 回 | `401` |
| トークンが読めている | 上の 1 回に対応する Vercel のログの `outcome` | `unauthorized`。`misconfigured` なら環境変数が効いていない（どちらも応答は 401 で、応答からは区別できない） |
| リージョンが hnd1 | そのデプロイの関数の詳細、またはログのリージョンの表示（画面の項目名は未確認） | `hnd1` |
| Bypass の秘密がない | Settings → Deployment Protection | Protection Bypass for Automation が無効 |
| Secret の置き場 | `gh secret list --repo takatsu-connect/access-analyzer --env production` | `WP_RELAY_URL` と `WP_RELAY_TOKEN` が出る |
| リポジトリの Secrets にない | `gh secret list --repo takatsu-connect/access-analyzer` | 上の 2 つの名前が出ない |

中継を通した実際の取得は、手順 9 の backfill で確かめる。あわせて手順 10 で `per_page=100` の応答の大きさ（ADR 0011 §4）を 1 回確かめる。確かめ方は未確認で、値を記録する手段がログの範囲にあるかを含めて手順 10 の前に決める。

#### 戻し方

- 中継への呼び出しをやめる: Environment の 2 つの Secret を消す。

```
gh secret delete WP_RELAY_URL --repo takatsu-connect/access-analyzer --env production
```

```
gh secret delete WP_RELAY_TOKEN --repo takatsu-connect/access-analyzer --env production
```

バッチは直接接続に戻り、国外制限でこの手順の前と同じ wp_fetch の失敗になる。失敗のメールを止めるときは `DAILY_ENABLED` を `false` にする。

- 中継そのものを止める: runbook.md §14.1。GitHub の Secret を消すだけでは、第三者が持つトークンは無効にならない。
- コードを戻す: **過去のデプロイへのロールバック（Instant Rollback / Promote）をしない。** 過去のデプロイが旧トークンを受け付ける状態に戻りうるため。main で `git revert` し、この手順でそのコミットを新しくデプロイする。

### 手順 9: 初回の backfill（依頼者の確認が要る）

- **前提: 手順 8.5 が終わっていること。** 中継がないと wp_fetch で失敗する。
- JST 15:30 より後に始める（前日の GA4 のデータがそろってから。03 §2）。JST 17:00 の schedule と重なっても `concurrency` で順番待ちになり、backfill の後の daily は同じ基準日の成功を見て何もせずに終わる。
- **`DAILY_ENABLED` を backfill の直前に `true` にする。** 2026-11-09 時点の値は `false`（依頼者の情報）で、ワークフローのジョブの `if` がこの変数を条件にしているため、`false` のままではジョブが動かない。`true` にした時点から schedule の `daily` も動く。

```
gh variable set DAILY_ENABLED --body true --repo takatsu-connect/access-analyzer
```

backfill を実行する。

```
gh workflow run daily.yml --repo takatsu-connect/access-analyzer --ref main -f mode=backfill
```

`from` と `to` は空のまま（`from` は `BACKFILL_START` = 2025-10-08、`to` は前日。03 §10）。

確かめ方:

1. `backfill` のジョブが成功する（見込み 6〜8 分、上限 60 分）。ログに件数、GA4 のトークンの消費と残量、所要時間が出る。行データ、URL、接続文字列が出ていないことを目で確かめる。
2. Supabase の SQL エディタで `select status, failed_step, error_kind, counts from internal.batch_run order by started_at desc limit 1;` が `success`。`counts.ga4_tokens` を 03 §11 の見込み（約 5,200）と比べ、3 倍を超えたら D-01 を開き直す。
3. Vercel に Deploy Hook のビルドが出て成功し、BI の画面の「◯月◯日までのデータ」が前日になる。

失敗したとき: runbook.md §2 の表で `failed_step` と `error_kind` から対処を選ぶ。backfill は冪等なので、原因を直してそのまま再実行してよい。

戻し方: データは backfill の再実行で作り直す。取り込みを止めるときは手順 8 の戻し方。

### 手順 10: A-11 の実機確認（依頼者の確認が要る）

07 A-11 と ADR 0009 の「テスト」の項目を確かめ、結果（値を含めない）を Issue に残す。

| 項目 | 確かめ方 |
| --- | --- |
| pooler に接続でき、TLS が第 1 の基準（verify-full + 固定 CA）で通る | 手順 9 の backfill が成功した（バッチはローカル以外では verify-full でしか接続しない） |
| IPv4 のランナーから届く | 同上（GitHub のホスト型ランナー） |
| `require_auth=scram-sha-256` と `connection limit 2` が pooler 経由で問題ない | 同上 |
| Environment を付けたジョブで WIF が通る（ADR 0009 V-2） | 同上の `GCP に WIF で認証する` のステップが成功 |
| 権限の検査が本番で 0 行 | 手順 3 の確かめ方 2 |
| main 以外のブランチから接続文字列を取れない（W-3） | 下の手順。2026-11-29 に確認済み（ジョブはステップに進む前に「Branch "a11-env-check" is not allowed to deploy to production due to environment protection rules.」で失敗） |

main 以外のブランチからの確認:

1. 一時ブランチ `a11-env-check` を作り、`.github/workflows/a11-env-check.yml` を置いて push する。中身は、起点が `push`（`branches: [a11-env-check]`）だけ、`permissions: contents: read`、`environment: production` のジョブ 1 つで、ステップは `env: { X: ${{ secrets.SUPABASE_BATCH_DB_URL }} }` と `run: test -n "$X"` だけ（値を出力しない）。起点を `workflow_dispatch` にしない。既定のブランチにないワークフローは手動で起動できないことがあり、Environment の制限とは別の理由で失敗して、確認にならない（監査 2026-11-07 の L-3）。
2. push で実行が始まる。`gh run list --repo takatsu-connect/access-analyzer --branch a11-env-check` で実行を見つける。
3. ジョブが始まる前に、ブランチが Environment の保護の規則で許可されていない旨で失敗することを確かめる。ステップまで進んで成功したら、ブランチ制限が効いていない。すぐに `SUPABASE_BATCH_DB_URL` を runbook.md §9 の順で無効化し、手順 5 をやり直す。
4. ブランチを消す（`git push origin --delete a11-env-check`）。このブランチでは ci.yml の static ジョブが S-10 の違反で失敗するが、一時的なので構わない。

あわせて、06_acceptance.md の目視と照合（07 §8）を本番の画面で行う。本番の BI と対象サイトに、スキャンや負荷試験をしない（NFR-72）。応答ヘッダの確認はブラウザの開発者ツールで見る。

### 手順 11: JSON 鍵と一時的なロールを消す（依頼者の確認が要る）

1. initial_setup.md §2 の手順 7 で、SA の `USER_MANAGED` の鍵を消し、ローカルの `credentials/` の JSON を消す。
2. GCP プロジェクトの所有者アカウントに付けた、SA の「サービス アカウント トークン作成者」を、ローカルで GA4 を確かめる予定がなければ外す（initial_setup.md §2 の前提）。

確かめ方: `gcloud iam service-accounts keys list --iam-account=sa-takatsu-connect-ga4@affable-enigma-513514-q8.iam.gserviceaccount.com --managed-by=user` が空。

戻し方: なし（鍵は作り直さない。WIF だけを使う）。

## 2. 通常の更新

| 変えるもの | やり方 | 本番に出るまで |
| --- | --- | --- |
| BI（`apps/web`） | PR を作り、`ci.yml` と `integration.yml` が通ってから main に merge する | merge の push で Vercel が main をビルドする。データは前回のまま |
| バッチ（`apps/batch`） | 同上 | 次の schedule（JST 17:00）から新しいコードで動く。すぐ確かめるなら `mode=daily` を手動で実行（同じ基準日の成功があれば何もしない） |
| 画面の文言、設定値（`ui-text.ts`、`config.ts`） | 同上 | BI は push でビルドされる。バッチの設定値は次の実行から |
| マイグレーション（`supabase/migrations`） | PR で入れ、CI の I-DB を通し、merge の後に手順 3 の `db push` を依頼者が実行する（依頼者の確認が要る） | `db push` の後の次のバッチから |
| 中継（`apps/wp-relay`） | PR で入れ、`ci.yml` の `checks` ジョブが通ってから main に merge する。公開の入口と認証に触れる変更は security-auditor の監査を受ける。その後、手順 8.5 の「main のチェックアウトからデプロイする」を依頼者が実行する（依頼者の確認が要る） | CLI でデプロイした時点。merge だけでは出ない。バッチの `_fields` やパラメータを変えるときは中継も同時に直す（合わないと 400 で失敗） |
| 依存（Dependabot の PR） | runbook.md §12 | merge の後 |
| ワークフロー（`.github/workflows/`） | PR で入れ、security-auditor の監査を受けてから merge する（CLAUDE.md） | merge の後 |

- main への直接の push も許可されている（initial_setup.md §1）。そのとき CI は push の後に動き、Vercel のビルドと同時に進むので、CI が落ちたコードも BI に出る。BI とバッチの変更は PR にすることを勧める。
- PR の `integration.yml` が動いたのに成功していない（落ちた、取り消した、終わっていない）PR は merge しない。main への push のうち PR の merge コミットでは `integration.yml` が動かないので、PR で通っていないと結合と E2E が一度も流れないまま main に入る（ADR 0014 判断 4、監査 2026-12-30 M-2）。
- 致命的・高の脆弱性が `ci.yml` の依存の監査（`checks` ジョブの pip-audit と pnpm audit）に出ている間は merge しない（06 §10）。

## 3. ロールバック

| 何が壊れたか | 戻し方 |
| --- | --- |
| BI の表示（デプロイ） | Vercel の Deployments で、前の正常な本番デプロイを選び、本番に戻す（Instant Rollback / Promote。Hobby で使える範囲は未確認。§4）。その後、原因のコミットを `git revert` して push する（`push --force` はルールセットで禁止） |
| BI のビルドの失敗 | 何もしなくても前のデプロイが残る。直した後に `publish_only` で作り直す（runbook.md §3） |
| バッチのコード | `git revert` して push する。次の実行から戻る。急ぐなら `DAILY_ENABLED=false` で止めてから戻す |
| 中継のコード | 過去のデプロイへ戻さない（旧トークンが有効に戻りうる）。`git revert` して push し、手順 8.5 で新しくデプロイする |
| データ（誤った集計が書かれた） | コードを直してから `backfill`（全期間を取り直す。runbook.md §4） |
| マイグレーション | 戻すためのマイグレーションを PR で入れ、`db push`（手で戻さない） |
| 秘密が漏れた | runbook.md §9 |

## 4. 確認が要ること

1. Supabase CLI 3.0.0 が npm にあり、公開から 2 週間たっているか。`supabase db push` の各マイグレーションのトランザクションの扱い。
2. Environment のブランチ制限が organization のプランで使えるか（ADR 0009 確認項目 4）。手順 5 で分かる。
3. ~~Vercel の Git の設定で、fork の PR のプレビューを止める項目の名前と既定値~~ → 2026-12-30 に Ignored Build Step の「Only build production」でプレビューそのものを止めた（手順 6 の 5）。アプリのディレクトリがないブランチ（`__dolt_remote_info__`）でも「Canceled by Ignored Build Step」になり、失敗の通知が来ないことを同日に確かめた。
4. Vercel の Hobby で、前の本番デプロイへ戻す操作（Instant Rollback）がどこまで使えるか。旧デプロイの削除の手順（06 §2.4）を runbook.md §9 に書いたが、画面の操作は未確認。
5. データが空の本番の Supabase で BI のビルドと `check:build` が通るか（手順 6 の 6）。通らない場合でも手順 9 で解消する見込み。
6. Vercel のビルドが `packageManager: pnpm@10.6.5` を使うか（corepack の要否）。
7. 中継（手順 8.5）について未確認のこと: `vercel link` と `vercel deploy --prod` の挙動と CLI の版、`vercel deploy` がアップロードするファイル（`.gitignore` 済みのものを含むか。含むなら `.vercelignore` を足す）、`package.json` や `tests/` の配信の有無、`WP_RELAY_TOKEN` を Sensitive で登録できるか、過去のデプロイの削除の画面操作、関数のリージョンの表示の場所、Vercel の基盤のログの項目と保持期間、hnd1 の出口 IP が日本であり続けるか、Firewall のレート制限と費用の上限や通知、Pro の追加費用の有無。
8. main に必須のステータスチェックを設けるか（実装監査 L-2。依頼者が決める。設けるまでは手順 8.5 の CI の確認が歯止めになる）。
