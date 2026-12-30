# GitHub Actions の消費を減らす変更の監査（ADR 0014、main の作業ツリーの未コミットの差分）

- 状態: 草案
- 更新日: 2026-12-30
- 監査者: security-auditor
- 工程: 運用中の変更差分（.github/workflows/ と依存に触れる変更）

## 1. 範囲

ADR 0014 の変更（依存の脆弱性の解消、Dependabot の月 1 回とまとめ、ci.yml のジョブの統合、integration.yml の分離、daily.yml の保険の cron の削除、check_repo_rules.py の検査の拡大）。観点は 3（GitHub リポジトリと Actions）と 6（依存とサプライチェーン）、それと保険の cron の削除が NFR-02 と矛盾しないか。

読んだファイル:

| ファイル | 範囲 |
| --- | --- |
| `git diff`（pnpm-lock.yaml と docs/ を除く） | 全体 |
| `git diff -- docs/requirements docs/operations/runbook.md docs/operations/monitoring.md` | 全体 |
| `git diff --stat` | 全体 |
| .github/workflows/integration.yml | 全体（120 行） |
| .github/workflows/ci.yml | 1〜30 行（残りは diff で読んだ） |
| .github/workflows/daily.yml | 全体（157 行） |
| .github/scripts/check_repo_rules.py | 全体（309 行） |
| .github/dependabot.yml | diff で読んだ（変更のない行の一部は読んでいない） |
| docs/design/adr/0014-actions-usage-reduction.md | 全体 |
| docs/design/06_security.md | §9、§10（144〜168 行） |
| .claude/rules/security.md | 「GitHub Actions」「依存」の節 |

ほかに読み取りのコマンドを使った: `git ls-files`（integration.yml の paths に当たる `.md`）、`git grep`（`.github/scripts/pip-audit.sh` の引数、package.json の packageManager と vite / vitest）、`pnpm audit --audit-level=high`（apps/web、apps/wp-relay）。外部の文書と Web ページは取っていない。GitHub、Dependabot、pip-audit の挙動に関する記述は監査者の知識によるもので、公式文書では確かめていない。`gh api` は今回の依頼の範囲外として使っていない。

## 2. 結論

**main に入れてよい。ただし M-1 は、消費を増やさずに直せるので、同じ変更の中で直すことを勧める。**

- 致命的 0、高 0、中 2、低 4。
- security.md の GitHub Actions の規則からの逸脱はない。最上位の `permissions: contents: read`、`pull_request_target` と `workflow_run` を使っていないこと、Action の SHA 固定と版のコメント、`run:` の中で式を展開しないこと、schedule のジョブの main の条件は、変更後もすべて守られている（§5）。
- integration.yml の `if:` で `github.event.head_commit.message` を使うことに注入の危険はない。式の評価の中で `startsWith` に渡しているだけで、シェルにも `env:` にも渡していないため。
- 検査が流れなくなる経路は 2 つある。ci.yml の依存の監査が、PR のコードを実行したあとの同じジョブで動くこと（M-1）と、integration.yml が main の merge コミットを飛ばすので、PR で integration が通らないまま merge されたときに、結合、E2E、応答ヘッダの検査が一度も流れないこと（M-2）。どちらも、いまの秘密情報や個人情報が露出することを示すものではない。
- 保険の cron の削除で、NFR-02 は「失敗や欠落の日に人が夜のうちに再実行する」ことに頼るようになる。データは翌日の実行の 7 日の取り直し（FR-71）で埋まるので、失われるのは鮮度だけ（L-3。可用性の話で、セキュリティの露出ではない）。

## 3. 指摘（重要度順）

### M-1（中）依存の監査が、PR のコードと依存を実行したあとの同じジョブで動く

- 対象: .github/workflows/ci.yml の `checks` ジョブ。ステップの順は 静的検査 → バッチの依存の install と pytest → `pnpm install` と `pnpm run check`（apps/web、apps/wp-relay） → pip-audit の install と実行 → `pnpm audit` ×2（diff の新しい ci.yml の後半）。
- 問題: 変更前の `deps-audit` と `static` は、プロジェクトのコードも依存も実行しない別のジョブだった。統合後は、依存の監査（S-08）の前に、バッチの wheel の install（wheel の `.pth` は以後の Python の起動のたびに動く）、pytest、Vitest、ESLint、`tsc` が同じランナーで動く。そのどれかで動いたコードは、後続のステップに次の形で影響できる。
  - `$GITHUB_PATH` や `$GITHUB_ENV` に書き込み、後続のステップの `pnpm` や `python` をすり替える。
  - 同じ Python の site-packages に `.pth` を置き、pip-audit の起動に割り込む（pip-audit を「バッチの依存と同じ環境に入れる」ことで、この経路ができた）。
  - 作業ツリーの `.github/scripts/pip-audit.sh` を書き換える。
- 悪用の筋道: Dependabot の PR（cooldown の 7 日を過ぎた版）に悪意ある版の依存が入り、テストの実行で動く。そのコードが後続の `pnpm audit` と pip-audit を「0 件」に見せ、PR が緑になる。PR の作者が自分のブランチの pip-audit.sh を書き換える経路は前からあるので、増えたのは「人が書いていない依存が監査を黙らせる」経路。
- 影響: その PR の監査の結果が信用できなくなる。ただし、公開直後の悪意ある版はそもそも脆弱性のデータベースにまだ載っていないことが多いので、この監査で止められる場面は限られる。週 1 の audit.yml は別のワークフローで、プロジェクトの依存を実行しないので、この経路の影響を受けない。Secrets はこのジョブにないので、秘密が漏れる経路にはならない。多層防御の一枚が欠けた状態。
- 対策: ステップの順を入れ替え、依存の監査をコードの実行より前に置く。分は増えない。
  1. 静的検査（actionlint、gitleaks、check_repo_rules.py）。これは今もコードの実行の前にある。
  2. pip-audit の install と実行。バッチの依存を入れる前の、まだ何も入っていない Python で動かす。
  3. `pnpm audit`（apps/web、apps/wp-relay）。`pnpm audit` はロックファイルを読むだけで、`pnpm install` を要らない。
  4. そのあとに、バッチ、BI、中継の install と検査。
  - 合わせて、ci.yml のコメント「pip-audit はバッチの依存と同じ環境に入れる」を「バッチの依存を入れる前に動かす」に改める。
- 根拠: diff の新しい ci.yml のステップの順。`.github/scripts/pip-audit.sh` 12 行目が `--disable-pip -r apps/batch/requirements.txt` で、監査の対象は入っている環境ではなくファイルである（つまり、順を変えても監査の結果は変わらない）。
- 要件: NFR-45、security.md「依存」（致命的・高を残してデプロイしない）、06 §10（W-9）、07 S-08。

### M-2（中）main の merge コミットで integration.yml を飛ばすので、PR で通らなかった変更は、結合、E2E、応答ヘッダの検査を一度も通らずに main に入りうる

- 対象: .github/workflows/integration.yml 43〜45 行（`!startsWith(github.event.head_commit.message, 'Merge pull request ')`）。ADR 0014 判断 4。
- 問題: CI は main の必須チェックではない（ADR 0010 判断 7）。変更前は、PR で integration が落ちても、取り消されても、まだ動いていなくても、merge のあとに main の push で同じ検査が流れ、main の結果に赤が付いた。変更後は、merge コミットでは integration が動かないので、次の場合に main の状態が一度も検査されない。
  - PR の integration が落ちた、取り消された、まだ終わっていない状態で merge した。
  - fork からの PR で、ワークフローの実行を承認しないまま merge した（06 §9 157 行: fork PR のワークフローは承認制）。
  - PR の integration が通ったあとに main が先に進んだ（この運用では main への直接の push が多い。ADR 0014 判断 4）。PR の `pull_request` の実行が試すのは、その時点の main との merge の結果で、merge したときの main との結果ではない。
  - 件名を「Merge pull request 」で始めた直接の push。書き込み権限を持つ人の誤操作か意図で起きる。外部の攻撃者は main に push できないので、攻撃の経路ではない。
- 影響: integration.yml の中には、E2E のほかに、セキュリティの検査の S-11（応答ヘッダ、`check:headers`）と S-14（ビルド出力、`check:build`）がある。S-14 は Vercel の本番ビルドでも `apps/web/vercel.json` から動く（CLAUDE.md 2026-11-28）ので本番の歯止めは残るが、S-11 と結合 DB の権限のテスト（I-DB）は main では流れない。ヘッダや権限を誤って壊した変更が、気づかれずに本番に出る経路が 1 つ増える。
- 悪用の筋道: 外部の攻撃者がこれを使う筋道はない（main への push と merge は書き込み権限が要る）。誤操作の筋道。
- 対策（どれか 1 つ）:
  1. 運用の規律にする。「PR の integration が成功していない PR は merge しない（paths に当たらず動かなかった PR は除く）」を docs/operations/environments.md §2.2 か deploy.md に書く。分は増えない。
  2. ルールセットで `integration` を必須にする。ただし paths で動かなかった PR では必須のチェックが「待ち」のまま残るので、paths の絞り込みを workflow の中の判定（変更したファイルを見て早く終える）に移す必要があり、そのぶん毎回 1 分ほど増える。ADR 0014 の 44 行に書かれているとおり、ADR 0010 判断 7 の見直しが要る。
  3. 除外の条件を狭める。たとえば、merge コミットの直前の main のコミットが、paths に当たる直接の push を含まないときだけ飛ばす、など。式だけでは書けないので、勧めない。
  - 推奨は 1。ADR 0014 判断 4 にも、この前提（PR で integration が通っていること）を書き足す。
- 根拠: integration.yml 20〜30 行、43〜45 行。06_security.md 157 行（fork PR の承認制）。ADR 0014 29 行、44 行。
- 要件: 07 S-11、S-14、I-DB。ADR 0010 判断 7。

### L-1（低）check_repo_rules.py の「PR で動くワークフロー」の判定が、ブロックの書き方の `  pull_request:` だけを見る

- 対象: .github/scripts/check_repo_rules.py 231 行（`re.search(r"^  pull_request:", code, re.MULTILINE)`）。
- 問題: `on: pull_request`、`on: [push, pull_request]`、`on:` の下の `  pull_request:` 以外の書き方（例: 値のない `  pull_request` を `on:` の配列で書く）では一致せず、Secrets・id-token・Environment の検査が掛からない。`PR_WORKFLOWS` に名前を挙げた ci.yml と integration.yml は名前で拾われるので、いまの 2 本には漏れがない。将来、別の名前で PR のワークフローを足したときの話。
- 対策: `on:` の値と `on:` のブロックの両方から `pull_request` を探す（例: `re.search(r"^on:.*\bpull_request\b", code, re.M)` と、`on:` のブロックの中の `^\s+-?\s*pull_request\b` の行）。`pull_request_review` など `pull_request` で始まる別の起点も同じ扱いにするかは決めておく（`pull_request_target` は 139 行で禁止済み）。
- 根拠: 同ファイル 231〜233 行。同ファイル 3〜4 行（ワークフローの書き方をこの検査が読める形に揃える約束があるので、低とした）。
- 要件: 06 §9（PR の CI は Secrets を参照しない）、07 S-10。

### L-2（低）06_security.md §9 と §10 が変更に追従していない

- 対象: docs/design/06_security.md 150 行、153 行、161 行。作業ツリーの変更の一覧に 06_security.md がない（`git diff --stat`）。
- 問題: 設計の正の文書と、ワークフローの実態が食い違う。
  - 150 行「`heartbeat.yml` と `ci.yml` には Environment を付けない」、153 行「`ci.yml` は Secrets、`id-token`、Environment を参照しない」に integration.yml がない。
  - 153 行「`ci.yml` は加えて `actions/setup-node` と `actions/upload-artifact`」。upload-artifact は integration.yml に移った。
  - 153 行「Dependabot（`github-actions` エコシステム、週 1）」。月 1 回になった。
  - 161 行の Dependabot の対象と CI の監査の記述は、ジョブ名（`deps-audit`）に触れていないので直さなくてよいが、M-1 を直すなら「依存の監査は、コードを実行する前に動かす」を足すとよい。
- 対策: 06 §9 の該当の文を「PR で動くワークフロー（ci.yml、integration.yml）」に改め、Dependabot の頻度と groups を書く。同ファイル 3 行目の docstring の「CI の static ジョブ」も `checks` ジョブに直す（check_repo_rules.py 3 行）。
- 根拠: 06_security.md 144〜168 行、`git diff --stat`、check_repo_rules.py 3 行。

### L-3（低。可用性）保険の cron の削除で、NFR-02 の期限を守れるかが、夜間の人の対応に頼るようになる

- 対象: .github/workflows/daily.yml 11〜13 行。ADR 0014 判断 5、43 行。FR-70、Q-13 の改訂。
- 問題:
  - 定時の実行は実際には 6.5〜10 時間遅れて翌未明（おおむね 0〜3 時台）に動く（Q-13 の 2026-11-29 の改訂）。NFR-02 の期限は基準日の翌々日 7:00 なので、失敗のメールが届いてから期限までは数時間で、多くは夜間になる。ADR 0014 43 行「失敗のメールを見た日のうちに再実行する」では期限に間に合わない日がある。
  - GitHub が定期実行そのものを飛ばした日は、失敗のメールが出ない。気づく手段は BI の「更新が遅れています」（受け身の表示）だけになる。
  - 一時的な失敗（GA4 や Supabase や中継の一時的なエラー）を、1 時間後に自動で取り直す仕組みがなくなった。
- 影響: 鮮度（NFR-02）を外れる日が増えうる。データは次の日の実行が直近 7 日を取り直す（FR-71）ので埋まり、完全性は損なわれない。秘密情報や個人情報には関係しない。依頼者が受け入れた判断（Q-13 の再改訂）なので、指摘は文書の書き方の整合だけにとどめる。
- 対策（任意）:
  1. ADR 0014 43 行と runbook の手順を「期限に間に合わなかった日は、翌日の定時の実行で埋まる（FR-71）。急ぐときだけ手で再実行する」に改め、NFR-02 を外れる日がありうることを明記する。
  2. 一時的な失敗に備えるなら、バッチの中で取得の再試行を足す（成功する日の分は増えない）。ワークフローの再実行を自動にする案（workflow_run など）は、check_repo_rules.py 142 行で禁止しているので採らない。
- 根拠: daily.yml 2〜4 行、11〜13 行、47〜49 行（main の条件は残っている）。diff の 04_functional.md（FR-70、FR-71）と open_questions.md（Q-13）。
- 要件: NFR-02、FR-70、FR-71、Q-12、Q-13。

### L-4（低）Dependabot の `ignore` が security updates にも効くかを確かめていない

- 対象: .github/dependabot.yml の apps/web と apps/wp-relay の `ignore`（`@types/node` の major）。
- 問題: groups が version updates だけに効き、security updates はまとめられずに個別の PR で来る、という ADR 0014 24 行と dependabot.yml の冒頭のコメントの記述は、設定の筋と合っている（`applies-to: security-updates` の groups を置いていない）。一方、`ignore` が security updates にも効くかは、監査者の知識では断定できない。効く場合でも、対象は型定義の `@types/node` の major だけで、実行されるコードではないので、影響はほぼない。
- 対策: 次に Dependabot の設定を触るときに、公式文書で `ignore` と security updates の関係を確かめ、dependabot.yml の冒頭のコメントに確認日と出典を書く（cooldown について 2026-11-07 にしたのと同じ形）。
- 根拠: diff の dependabot.yml。ADR 0014 22〜25 行。

## 4. 依頼者に確認してもらう項目

リポジトリの外の設定で、今回は読んでいないもの。

1. Dependabot security updates（と Dependabot alerts）が有効のままか。月 1 回の version updates にした分、脆弱性の修正はこれと週 1 の audit.yml に頼る（ADR 0014 42 行）。確認: Settings → Code security → Dependabot、または `gh api repos/takatsu-connect/access-analyzer --jq .security_and_analysis`。
2. fork からの PR のワークフローが承認制のままか（06 §9 157 行）。integration.yml が新しく PR で動くワークフローになったため。確認: Settings → Actions → General → 「Approval for running fork pull request workflows」。
3. ルールセットや main の保護に、旧ジョブ名（`batch`、`web`、`wp-relay`、`integration`、`static`、`deps-audit`）を必須のチェックとして登録していないか。登録していると、名前が変わったために PR が待ちのまま止まる。ADR 0010 判断 7 では必須にしていないはずなので、念のための確認。
4. 2027-01 の実行の記録で、integration.yml が merge コミットで飛ばされ、直接の push では動いていることを 1 回ずつ確かめる（ADR 0014 40 行の見込みの確認と同時でよい）。

## 5. 問題なしと確認した項目

- 権限: ci.yml 14〜15 行、integration.yml 33〜34 行、daily.yml 37〜38 行の最上位の `permissions: contents: read`。ci.yml と integration.yml にジョブ単位の権限の追加はない。`id-token: write` は daily.yml の daily と backfill だけ（53〜55 行、91〜93 行）。
- `pull_request_target` と `workflow_run` を使っていない（3 本とも。check_repo_rules.py 139〜143 行が検査）。
- SHA 固定: integration.yml の checkout、setup-python、setup-node、upload-artifact は、変更前の ci.yml と同じ 40 桁の SHA と版のコメント（49、52、59、108 行）。新しい Action は増えていない。
- 式の展開: ci.yml と integration.yml の `run:` に `${{ }}` はない。`if: ${{ !cancelled() }}` は `if:` の中で、`run:` ではない。concurrency の式は `github.ref` と `github.event_name` だけ。
- `head_commit.message` の注入: integration.yml 43〜45 行。式の評価で `startsWith` に渡すだけで、`run:` にも `env:` にも渡していない。件名をどう書いても、起きるのは「動く / 動かない」の切り替えだけ。`head_commit` がない push（main では起きにくい）では `startsWith` が偽になり、動く側に倒れる。
- fork の PR: ci.yml と integration.yml は Secrets、`id-token`、Environment を参照しない（check_repo_rules.py 229〜233 行が両方を名前で検査する）。`pull_request` の GITHUB_TOKEN は読み取りだけ。checkout は `persist-credentials: false`（ci.yml と integration.yml 49〜51 行）。fork が PR の中で paths や if を書き換えても、Secrets のないワークフローの中のことで、増える経路はない。
- paths の `!**/*.md`: 当たる `.md` は apps/web/AGENTS.md、apps/web/README.md、apps/web/e2e/README.md の 3 つで、ビルドとテストの入力ではない（`git ls-files`）。
- paths の範囲: integration.yml が読むもの（apps/batch、apps/web、supabase、tools/supabase-cli、contracts、supabase-local-env.sh、自分自身）はすべて paths にある（integration.yml 68〜119 行と 11〜30 行の突き合わせ）。
- ci.yml の `if: ${{ !cancelled() }}`: どれかのステップが失敗すれば、後続が動いてもジョブは失敗で終わる。失敗を緑に見せる効果はない。
- pip-audit の結果: `.github/scripts/pip-audit.sh` 12 行目が `--require-hashes --disable-pip -r apps/batch/requirements.txt` で、入っている環境ではなくファイルを監査する。同じ環境に入れても、監査の対象は変わらない（ただし M-1）。pip-audit の install は pytest の後なので、単体テストの結果にも影響しない。
- pip の cache: setup-python の cache の鍵に audit.txt が加わり、鍵が変わるだけ。PR の cache は PR の ref に閉じ、main の cache を書き換えられない（GitHub の cache の範囲の仕様。監査者の知識）。install は `--require-hashes` なので、cache から来た wheel もハッシュで確かめられる。
- daily.yml: 残った cron は 1 本で、3 つのジョブすべてに `github.ref == 'refs/heads/main'` の条件がある（47〜49、85〜87、132〜134 行）。Secrets の渡し方は変わっていない。
- check_repo_rules.py の変更は検査を広げるだけで、既存の検査を緩めていない（diff）。
- 依存の脆弱性: `pnpm audit --audit-level=high` が apps/web と apps/wp-relay のどちらも「No known vulnerabilities found」（2026-12-30 実行）。Vite 8.3.8 と vitest 5.1.2 は両方の package.json に完全一致の版で書かれている。ロックファイルは両方とも差分にある（`git diff --stat`）。pnpm の版は packageManager で 10.6.5 に固定されている。
- Dependabot: 6 つの対象すべてに cooldown が残っている（check_repo_rules.py 249〜250 行が検査）。自動 merge の設定はない。

## 6. 未確認

- 依存の更新の中身（pnpm-lock.yaml の差分の各パッケージの出どころ）は `--stat` だけで、読んでいない。確認方法: `git diff -- apps/web/pnpm-lock.yaml` で、追加された `resolution` の `integrity` と、新しく入ったパッケージ名を見る。
- pip-audit の実行（`apps/batch/requirements.txt` はこの変更で変わっていない）。確認方法: ローカルで `bash .github/scripts/pip-audit.sh`。
- check_repo_rules.py と actionlint を、変更後のワークフローに対して流した結果。確認方法: `python3 .github/scripts/check_repo_rules.py` と actionlint をローカルで実行するか、PR の ci の結果を見る。
- Dependabot の `ignore` と security updates の関係（L-4）、groups が security updates に効かないこと（公式文書での確認）。
- 監査者は dependabot.yml の変更のない行（CI の道具と Supabase CLI の対象の `schedule`）を読んでいない。月 1 回かどうかは diff の文脈からは分からない。確認方法: `.github/dependabot.yml` の該当の対象の `interval`。
