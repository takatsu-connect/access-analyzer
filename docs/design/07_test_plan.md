# 07 テスト計画

- 状態: 確定（2026-11-04。依頼者の確認済み。実装時の確認項目は ADR 0009 にある）
- 更新日: 2026-12-30
- 関係: docs/requirements/06_acceptance.md（受入基準）、01_tech_stack.md §7・§8、02_data_model.md、03_data_pipeline.md、04_api.md、05_screens.md、06_security.md、ADR 0003、ADR 0004、ADR 0006、ADR 0008、ADR 0009、ADR 0011
- 読者: qa-engineer（テストの実装と受入の実施）、backend-engineer / frontend-engineer（単体テストの実装）、devops-engineer（CI の検査）
- 変更履歴:
  - 2026-11-03: 設計レビュー（audits/2026-11-03-design-review.md）の H-1・M-1〜M-8・L-1〜L-10 と Q-36 を反映（U-27〜U-29、I-DB-15・I-DB-16、I-B-11 を追加。I-DB-01・05・07、I-B-09、E-04、S-10・S-14、U-22 を修正）
  - 2026-11-03: analytics-advisor の画面レビュー（advice/2026-11-03-screens-review.md）と security-auditor の再確認（audits/2026-11-03-design-review-recheck.md）の残りを反映（I-DB-17、E-22 を追加。U-07・U-08・U-19・U-24、I-DB-01・I-DB-05、E-08・E-12・E-19、§9・§10 を修正）
  - 2026-11-03: バッチを Python に（ADR 0004）、書き込みを `batch_writer` に（ADR 0009）、除外リストの変更を SQL エディタに（ADR 0005）変更。§2〜§5・§7 の道具とパスを更新。I-DB-18、S-16〜S-18、A-11 を追加。I-DB-01、I-B-05、I-B-10、I-B-11、U-07、U-08、U-20、U-28、U-29、S-06〜S-10、S-12、S-13、S-15 を修正
  - 2026-11-03: 書き込み経路の監査（以下「経路監査」。docs/security/audits/2026-11-03-write-path-review.md）の W-1、W-3〜W-5、W-7〜W-9、L-1、L-2、L-5〜L-7 を反映（U-30 を追加。§2、§10、U-29、I-B-10、I-B-11、I-DB-18、S-08、S-10、S-18、A-11、§9、§11 を修正）
  - 2026-11-04: 著者の除外（FR-36）を初回対象外に（依頼者の決定、ADR 0005 保留）。I-DB-04 と I-B-10 を欠番に、I-DB-05、I-DB-06、I-DB-16〜18、E-03、E-14、S-17、A-08、A-09、フィクスチャ、§9 の対応表を修正
  - 2026-11-04: tech-writer の整合確認。A-08 に Q-12 の確定を反映。E-09 の「5 回未満」の条件をセルに限定。A-11 の前提を TLS の第 1 に合わせた。§9 に S-16、S-17 を追加
  - 2026-11-05: 構築 1 の実機確認を反映（依頼者の決定）。I-DB-01、I-DB-15 を、Supabase 管理スキーマを除く検査と集合の完全一致に直した。I-DB-01 に、公開ビューへの書き込みの拒否と service_role の検査を足した
  - 2026-11-05: 構築 1 のコードレビューと監査（audits/2026-11-05-build1-review.md）を反映（依頼者の決定）。U-01、U-09〜U-11、I-DB-01、I-DB-08、I-DB-15、I-DB-17、I-DB-18 を修正
  - 2026-11-05: 構築 2 の実装を反映。U-23、I-B-01、S-06 を 03 §4 の著者の取り方（個別の `users/<id>`）に合わせた。I-DB-17 に `pub_article_cumulative` を足した。I-B-11 (b) の `batch_run` の状態、§2 のローカルでの実行、§5 のフィクスチャの置き場所を実装に合わせた。S-06、S-16、S-17 の pytest での検査を追記
  - 2026-11-05: 構築 2 のコードレビューと監査（audits/2026-11-05-build2-review.md）を反映。§2: テストから外部へ接続しない歯止めと、結合テストの接続先の検査（監査 M-1、L-1）。I-DB-17: 統計が 0 行の状態での性能
  - 2026-11-06: 構築 3 の実装に合わせた（§2 と §6 から E2E の spec の対応表 `apps/web/e2e/README.md` を参照。§3 に画面の部品のテスト `tests/screens/**`、U-20 を列の集合の突き合わせに。E-08 の判定、E-17 の LCP 未実施、E-20 の文言、E-21 の実行方法と WebKit の fixme。S-11、S-14 を実装済みに、`build` の最初に fetch-cache を消す。§11 に残りを追加）
  - 2026-11-07: ADR 0010 の確定に合わせ、E-01 の CSP の期待値を確定した値にした
  - 2026-11-07: 最後の改修（実装済み）に合わせた。E-14 を画面ごとの CommonNotes の項目に（05 §2.7）、E-16 を記事の一覧に外部リンクがないことと新しいタブのアイコンに、E-03 に画面のパスの形をした 404 で描き直しがないことを足した

## 1. 方針

- 公開範囲に関わる検査（anon の grant、`_mask`、応答ヘッダ、`NEXT_PUBLIC_`、順位の数字、伏せ値の表示）は **CI で自動化し、落ちたらマージできない**。人の目視だけに頼らない。
- 対象サイト（takatsu-connect.com）と本番の BI・本番の Supabase には、テストから一切触れない（NFR-72、06 §1）。WP REST API と GA4 Data API はモック（固定 JSON）で代える。
- テストの正解値は手計算できる小さなフィクスチャ（記事 12 本、著者 4 人、日 60 日）から作り、受入の「照合」（本番 GA4 との比較）は受入時に人が行う（§8）。
- 伏せ値・二次伏せ・派生指標の規則は `apps/batch/src/takatsu_batch` に集めてあるので、そこを単体テストで厳密に固め、画面側のテストは「表示の規則」に絞る。
- 受入基準（06_acceptance.md）の各 ID に、少なくとも 1 つのテスト（自動）か手順（手動）を対応させる（§9）。

## 2. テストの種類と環境

| 種類 | 対象 | 実行環境 | 道具 | 実行タイミング |
| --- | --- | --- | --- | --- |
| 単体（U） | `apps/batch` の純関数、`apps/web/src/lib` の関数と部品 | Python（バッチ）、Node.js（BI。jsdom は部品のみ） | pytest（バッチ）、Vitest、@testing-library/react（BI） | PR ごと、ローカル |
| 結合 DB（I-DB） | マイグレーション、公開ビュー、RLS、grant | Supabase ローカル（`supabase start`、Docker） | pytest + psycopg で SQL を実行（`apps/batch/tests/db/`）。PostgREST 層は httpx。anon / `batch_writer` / 管理の 3 接続 | PR ごと（CI）、ローカル |
| 結合バッチ（I-B） | `apps/batch` の `daily` / `backfill` / `publish_only` を端から端まで | Supabase ローカル + 偽物とモック（GA4 は固定応答の偽クライアント、WP と Deploy Hook は respx） | pytest、respx | PR ごと（CI） |
| E2E（E） | ビルドした BI の画面・ヘッダ・404・URL パラメータ | CI 内: フィクスチャを入れた Supabase ローカルに対して `next build` → `next start` → Playwright。加えて Vercel の Preview URL に対するスモーク（ヘッダ、noindex、404、主要画面の存在） | Playwright（Chromium、WebKit、Firefox。モバイルは Pixel 5 / iPhone 12 のエミュレーション）。spec は `apps/web/e2e/*.spec.ts`、07 の ID との対応表は `apps/web/e2e/README.md`（構築 3） | PR ごと（CI）。Preview スモークはデプロイ後（未実施。§11） |
| CI の静的検査（S） | ソース、設定、ワークフロー、依存 | GitHub Actions | ESLint の独自ルール、ruff、`grep`、`pip-audit`、`pnpm audit`、gitleaks、actionlint | PR ごと |
| 手動の受入（A） | 06_acceptance.md の「目視」「照合」 | 本番相当（Preview または初回の本番） | 人 | 初回公開前、要件変更時 |

- CI の Supabase ローカルは `supabase/migrations` を適用し、`supabase/seed/test/*.sql` のフィクスチャを入れる。seed にパスワードを置かない（W-4）。`batch_writer` のパスワードは、`supabase db reset` の後に CI では実行時に生成したランダムな値（そのジョブの中で使い捨て）で、ローカルでは `.env` の `LOCAL_BATCH_WRITER_PASSWORD` で、`alter role batch_writer login password ...` として設定する（02 §8）。本番の接続文字列を CI に置かない（06 §9）。CI のローカル環境には pooler と TLS がないので、ローカルの接続先に直接つなぐ（pooler と TLS の確認は A-11）。
- ローカルでの実行（構築 2 で確定）: Docker を起動し、リポジトリ直下で `npx supabase start` と `npx supabase db reset` を実行する。リポジトリ直下の `.env`（git に入れない）に `DATABASE_URL`（ローカルの管理接続）、`LOCAL_BATCH_WRITER_PASSWORD`、`SUPABASE_LOCAL_API_URL`、`SUPABASE_LOCAL_ANON_KEY` を書く。`apps/batch` で `python -m pytest` を実行すると、単体（U）、結合 DB（`tests/db/`）、結合バッチ（`tests/integration/`）がすべて走る。`DATABASE_URL` がなければ結合は skip される。結合バッチは内部表を空にしてから書き込み、`batch_writer` のパスワードも付け替えるので、本番に向かないよう 3 つで止める（`tests/support/localdb.py`。監査 M-1）: (1) `DATABASE_URL` は host が `localhost` / `127.0.0.1` で、`hostaddr` や `service` など宛先を変える指定がないこと。`PGHOSTADDR`、`PGSERVICE`、`PGSERVICEFILE` が環境にないこと。(2) 接続の宛先（`hostaddr`）を `127.0.0.1` に固定する。(3) 表を空にする前に、`batch_run` に GitHub Actions の実行記録（`github_run_id` のある行）がないことを確かめる（ポート転送の先が本番だった場合の歯止め）。
- テストから外部へ接続しない（監査 L-1）: `tests/conftest.py` が、すべてのテストでループバック以外への名前解決と接続を失敗にする。respx を付け忘れたテストが、本物の対象サイトへ問い合わせないようにするため。子プロセスと C 実装（libpq、gRPC）には効かないので、I-B-11 は接続先を偽物と閉じたポートに限っている。
- Preview（Vercel）のビルドは **本番の Supabase の anon キー**で `pub_*` を読む（公開データなので新しい露出はない）か、ステージング用の Supabase プロジェクトを使うかは devops が決める（§11）。Preview に対する Playwright は、データの値を検証せず、構造・ヘッダ・404 だけを見る。

## 3. 単体テスト（pytest: apps/batch、Vitest: apps/web）

`apps/batch/src/takatsu_batch` と `apps/web/src/lib` は行カバレッジ 90% 以上を目標（公開範囲に関わる関数は 100%）。BI 側には、下の U の表のほかに、画面の部品のテスト（`apps/web/tests/screens/**`。画面ごとのフォルダ s01〜s08。jsdom と @testing-library/react）がある（構築 3）。U-01〜U-13、U-22、U-23、U-27〜U-29 は pytest、それ以外は Vitest。関数名は Python では snake_case（`normalize_page_path`、`apply_mask`、`apply_secondary_mask`、`own_median_30d`、`apply_author_hierarchy_mask`、`classify_error`、`log_error` など）。

| ID | 対象（関数） | 検査 | 受入基準 |
| --- | --- | --- | --- |
| U-01 | `normalizePagePath` | 小文字化、クエリ除去の後の空白の除去、末尾スラッシュ補完、`^/([1-9][0-9]{0,9})/$` で記事 ID、`/`・`/category/…`・`/?p=`・`/04812/`（先頭ゼロ）・`/0/`・11 桁以上は「記事以外」 | 02_metrics §3、D-05 |
| U-02 | `normalizeSnsSource` | D-02 の表（完全一致 + 後方一致）。`l.instagram.com` → instagram、`t.co` → x、`threads` → other、`line.me` → line。未対応は `unmapped` を返す | M-11 |
| U-03 | `mapChannel` | GA4 の 9 区分 → 5 区分（AI Assistant、Email、Paid 系 → other） | M-10 |
| U-04 | `applyMask(values, T)` | T = 5 で 1〜4 が null、0 は 0 のまま（D-16 確定: 0 は伏せない）、5 以上はそのまま。`_mask` が `threshold` | FR-73、NFR-33 |
| U-05 | `applySecondaryMask(record)` | 排他的区分で伏せたセルが 1 つだけなら、伏せていないセルのうち値が T 以上で最小のセルも伏せる（0 と T 未満のセルは候補にしない。D-16 確定）。該当がなければ追加しない（例: `{a: 3, b: 0, c: 0}` → a だけ伏せる）。伏せ 0 個・2 個以上では何もしない。同値のときの決定性（固定の区分順で安定）。曜日 × 時間帯の 168 セルにも同じ関数を適用して同じ結果（L-1） | NFR-33（再確認 N-1、設計レビュー M-1、L-1） |
| U-06 | `cumulative(daily, publishedOn)` | 公開日を 1 日目、N = 1〜90。公開前の日は含めない。欠けた日は 0 | M-18、M-20 |
| U-07 | `quantiles(values)`（参照実装） | p25 / p50 / p75（`percentile_cont` と同じ線形補間）。母集団 30 未満で null。12 か月 → 全期間の拡張。分布はバッチでなく公開ビューが計算する（02 §4.1、N-1）ため、この関数はビューの結果と突き合わせる参照実装（I-DB-17）として `apps/batch/tests/support/reference.py` に置く | M-19、M-27 |
| U-08 | `band(value, curve)`（参照実装） | upper / middle / lower の境界（p75 と等しいときは middle、p25 と等しいときは middle）。age < 3 で null。N = min(age, 30) の曲線と比べる（05 §4.2）。ビューの `band_30d` / `band_7d` と突き合わせる参照実装（I-DB-17） | M-19、FR-21 |
| U-09 | `freshness(daysSincePublish)` | 基準日 − 公開日 の 30 / 31〜90 / 91 の境界 | M-21 |
| U-10 | `recentHot / revival` | 基準日 − 公開日 が 15 日以上、直近 7 日 ≥ 20、前 4 週の週平均の 2 倍以上。revival は加えて 91 日以上。境界値（19、20、1.99 倍、2.0 倍） | M-22 |
| U-11 | `milestones(daily)` | 500 / 1,000 / 5,000 / 10,000 の初到達日。同日に 2 つ超えたら両方。evergreen365（基準日 − 公開日 が 365 日以上かつ直近 28 日 ≥ 20） | M-23 |
| U-12 | `ownMedian30d(posts)` | 直近 12 か月・30 日経過の記事の pv30 の中央値。5 本未満は null | M-24 |
| U-13 | `period` 計算（JST、Python） | 基準日から last7 / prev7 / … の start / end、月の `is_confirmed`（月末 + 7 ≤ 基準日）、月の ID。前月・前年同月の ID はバッチでは使わないので、BI の側（Vitest）で検査する。ランナーが UTC でも結果が同じ（期間の計算は暦日だけを受け取り、時刻から暦日への変換は `tz.py` の 1 か所で検査する） | FR-01、NFR-82、02 §2.2 |
| U-14 | `compare(cur, prev)` | 差。比率は分母 ≥ 20 のときだけ（19 で null、20 で値） | FR-01、NFR-96 |
| U-15 | `share(values, total)` | 構成比の分母は合計列。伏せ値セルは比率 null | NFR-96 |
| U-16 | `tenOf(ratio)` | 「10 人中 6 人」。分母 20 未満は null | M-09 |
| U-17 | `fold6(heatmap168)` | 24 時間 → 6 区分、合計と平均。null を含む区分の扱い（null が 1 つでもあれば区分は null） | NFR-99 |
| U-18 | `parseQuery(search, allow)` | 04 §8 の表の全行。正常値、形式違い、許可リスト外、`sort` の条件（絞り込みなし / 親カテゴリのみ / 子カテゴリ / 著者 / 公開年月）、1 つの不正値が他に影響しない、未知パラメータの除去 | FR-03、FR-24、NFR-91、NFR-98 |
| U-19 | `ui-text.ts` の完全性 | すべての指標 ID（M-01〜M-34、M-41）に label と note がある。05 §2.1 の表のキー（`band.*`、`notes.*`、`absent.*`、`lead.*`、`s01.*`〜`s08.*`）がすべて存在する。禁止語（偏り、下位、読まれなかった、少ない、順位、ランキング、あなた）を含まない。「出ません」で終わる文がない（不在の文言は「〜になると出ます」の形。05 §2.3）。GA4 の API 名は括弧の中にだけ現れる | NFR-97、NFR-99 |
| U-20 | `pub-types.ts` と公開ビューの列の突き合わせ | 公開ビューの列名・型が一致。構築 3 の実装では `supabase gen types` を使わず、リポジトリ直下の `tests/snapshots/pub-columns.json`（I-DB-16 のスナップショット）と `apps/web/src/data/pub/schemas.ts` の zod スキーマの列の集合の一致を `apps/web/tests/data/pub-types.test.ts` で確かめ、`pub-types.ts` の型とスキーマのずれはコンパイル時に検出する（schemas.ts の `PubSchemaChecks`） | 01 §3 |
| U-21 | `page-data` の zod スキーマ | 各 `*Data` のサンプルが通る。`null` は伏せ値の列にだけ許される | 04 §3 |
| U-22 | バッチの GA4 リクエスト組み立て | 問い合わせ G1〜G17、G19、G20 の `metrics` / `dimensions` に禁止名（newUsers、totalUsers、engagedSessions、engagementRate、averageSessionDuration、bounceRate、pageReferrer、pageLocation、`customEvent:`）がない。eventName フィルタは scroll だけ（AddToAnyShare は初回対象外。M-4）。地域は country / region / city まで。G19 は sessionDefaultChannelGroup × sessions、G20 は deviceCategory × screenPageViews・sessions で dateRanges が期間集合（Q-36） | M-04〜M-08（廃止）、NFR-32、NFR-37、NFR-38、M-10、M-13 |
| U-23 | バッチの WP リクエスト組み立て | `/wp-json/wp/v2/` 配下だけ。`status` を広げるパラメータがない。`comments` と著者の一覧（`/users`）を呼ばない。著者は個別の `users/<id>` を `_fields=name,slug,link` で取り、メールなど他の項目を求めない（03 §4 の 5）。ID を指定した記事の取得（03 §4 の 4b）も `status=publish` と同じ `_fields` だけ | NFR-34、NFR-35、FR-72、M-42（廃止） |
| U-24 | `apps/web` 部品（jsdom） | `MaskedCell`: null → 「—」+「伏せ値」、一次 / 二次の区別なし。`ArticleTable`: 順位の数字を描かない、`sort` 不許可時に並び UI がない、スマホ幅で 4 列。`BandDot`: 入力は `band` の 3 値（または null）だけ。点の x 座標は 3 つの固定値（12.5% / 50% / 87.5%）のいずれかで、数値を渡す口がない。3 区分の文言、母集団なしで「まだ比較できません」。`LineChart`: 前期間の線に `stroke-dasharray` があり、未確定の日の線と色クラスが異なる。`showPrev=false` で前期間の線が出ない（S-03）。固定行が初期描画から埋まる。`HBar`: 前置き（`lead.*`）を描く。すべての部品の出力に `style=` 属性がない | FR-73、NFR-33、NFR-36、NFR-96、NFR-97、NFR-99、ADR 0008 |
| U-25 | `DataStatus` | is_stale または 今日 − 基準日 ≥ 3 で「更新が遅れています」 | FR-02、NFR-90、D-07 |
| U-26 | 外部リンクの再検証 | `https://takatsu-connect.com/` 配下以外はリンクにしない | FR-04、NFR-91 |
| U-27 | `applyAuthorHierarchyMask(authorCells, articleCells)` | 著者 × 内訳軸 の階層差分（03 §6.1 手順 5）。同じ period・axis・bucket で、その著者の記事セルのうち伏せたもの（threshold / secondary）がちょうど 1 本なら、著者セルの値が T 以上でも `secondary` で伏せる。0 本・2 本以上なら変えない。手順 5 の後に区分内の二次伏せ（U-05）を再判定する。フィクスチャ: 記事 3 本のうち 1 本だけ instagram が 4（伏せ）→ 著者の instagram が伏さり、著者の区分内で伏せが 1 つだけになったので次に小さい T 以上のセルも伏さる | NFR-33（設計レビュー M-2）、05 §4.1 行 12 |
| U-28 | `batch_run.counts` の pydantic モデル | 固定キー（02 §3.6 の一覧）・数値のみ。未知のキー、文字列・配列・オブジェクトの値、負数以外の数値以外は検証が失敗する。`extra="forbid"`、`strict=True` で余分なキーを拒否。`ValidationError` の文字列に入力値が含まれない（`hide_input_in_errors`） | NFR-44（設計レビュー L-6） |
| U-29 | `classify_error(e)` と `log_error(step, kind)` | 03 §14 の分類表の全行: psycopg の `sqlstate` class 28 → `auth`、08 / 53 / 57 と `sqlstate` なしの `OperationalError` → `network`、22 / 23 / 42 → `db`、`sqlstate` なしの `ProgrammingError` → `validation`。GA4 の `ResourceExhausted` → `quota`、`PermissionDenied` / `Unauthenticated` → `auth`、`RetryError` → `network`。`google.auth.exceptions` の例外 → `auth`。`httpx.HTTPError` → `network`。pydantic の `ValidationError` → `validation`。その他 → `unknown`。`log_error` の出力は `step` と `kind` の 2 語だけで、引数の例外の `str()`、`args`、`__cause__`、`diag` の文字列が出力に含まれない | NFR-44（設計レビュー M-8） |
| U-30 | 接続設定の検査（`env.py`、`db.py`） | `conninfo_to_dict` の実効値で判定する。`?host=localhost` を付けた本番の host、`hostaddr` つき、複数 host、Unix ソケットの host、`sslmode` / `sslrootcert` / `service` を含む接続文字列、形式の誤りは、いずれも `validation` で失敗し、メッセージに値が出ない。`localhost` / `127.0.0.1` だけが TLS なしで接続する。それ以外では `psycopg.connect` に定数の `sslmode` と `sslrootcert`（`apps/batch/certs/` の固定の CA）がキーワードで渡る（`psycopg.connect` を偽物に替えて確かめる）。`config.py` の `sslmode` に `require` を入れると mypy か検証で失敗する。libpq の仕様に頼る期待値は ADR 0009 V-1 の確認で確定する | NFR-40、ADR 0009（W-1） |

## 4. 結合テスト（Supabase ローカル: マイグレーションと公開ビューの検査）

前提: `supabase start` → `supabase db reset`（全マイグレーション適用 + `seed/test`）。フィクスチャ: 著者 4 人、記事 12 本、記事が 1 本もない子カテゴリとタグ、日別 60 日、期間別は last7 / prev7 / last28 / prev28 / m2026-09（確定）/ m2026-10、伏せ値になる小さな値と二次伏せになる組み合わせを含む。

| ID | 検査 | 合格条件 | 受入基準 |
| --- | --- | --- | --- |
| I-DB-01 | anon / authenticated / PUBLIC / service_role の権限 | Supabase 管理スキーマ（02 §6 の一覧。基盤が権限を与えており変更しない）を除いて、`information_schema.role_table_grants where grantee in ('anon','authenticated','PUBLIC')` が `public.pub_%` の `SELECT`（anon のみ）だけ。`information_schema.routine_privileges` で同じ grantee に EXECUTE がない（L-4）。シーケンスへの grant がない。`anon` で内部表（`internal.wp_post`、`internal.article_daily` など全部）を select すると `permission denied`（スキーマの usage がない）。`service_role` は `has_schema_privilege('service_role','internal','USAGE')` が false（ADR 0009。前回の N-3 の grant を取り消した）。`pub_*` の `relacl` は所有者と anon の `SELECT` だけで、`postgres` の既定権限（public、`internal`）に所有者以外の grantee がない。anon はすべての `pub_*` を select できる。anon、authenticated、service_role、`batch_writer` はすべての `pub_*` に insert / update / delete / truncate の権限がなく、`set local role service_role` で実行した select / insert / update / delete が `permission denied`（自動更新可能なビューを通じて内部表へ書けないこと）。権限を広げる回帰テストで、`supabase/checks/anon_privileges.sql` と `batch_writer_privileges.sql` が違反を返すこと（CREATE、service_role の `internal`、列単位の grant を含む。監査 L-1）。`batch_writer` の権限は I-DB-18 | NFR-43、NFR-40 |
| I-DB-02 | RLS | `pg_tables` の全表で `rowsecurity = true`。anon で insert / update / delete が拒否される | NFR-43 |
| I-DB-03 | `_mask` 列が出ない | `information_schema.columns` で `table_name like 'pub_%'` の列名に `_mask` を含むものがない | FR-73、NFR-33、02 §2.3 |
| I-DB-04 | 欠番 | 著者の除外は初回対象外（2026-11-04、依頼者の決定）。追加するときに ADR 0005 の検査を戻す。ID は振り直さない | ― |
| I-DB-05 | 親・子カテゴリ・鮮度区分の合計、分布の母集団 | `pub_category_period` の親行・子行が手計算値と一致（親行の distinct の数え方は維持）。`pub_site_period_freshness` の 3 区分の pageviews・post_count の Σ = `pub_article_period.pageviews` の和。`pub_author_period`、`pub_author_category_period` も手計算値と一致。広告記事は `pub_category_period` と `pub_author_category_period` の広告の軸の行だけで数え、他のカテゴリの行に入らない（FR-40）。著者の合計、タグの合計、鮮度区分、公開本数には入る。ビューの 188 が設定値 `AD_CATEGORY_ID` と一致する。記事 0 本の子カテゴリは行がない。`pub_posting_period` に `author_count` 列がない（M-5）。`pub_benchmark_curve` の母集団: 各 (scope, n) 行の `population_size` = `pub_post` にあり `is_ad = false`、`age_days ≥ n`、`population_window` の条件を満たす記事の件数。p25 / p50 / p75 が同じ記事の値だけから U-07 の参照実装で計算した値と一致 | FR-40、FR-10、FR-51、FR-17、FR-21、ADR 0003 判断 4 追記 記事の種類ごとの分布（scope `kind:article` / `kind:event`）が参照実装と一致し、両方に属する記事と親に直接付いた記事が母集団に入り、帯が主な種類の曲線で決まる。ビューの 10 / 9 が設定値と一致する（`tests/db/test_benchmark_by_kind.py`。2026-11-10） |
| I-DB-06 | タグの合計 | `pub_tag_period.pageviews` − Σ（`pub_article_period` のそのタグの記事）= 0。記事 0 本のタグは行がない | FR-42 |
| I-DB-07 | 二次伏せ | フィクスチャの「1 セルだけ 5 未満（他に T 以上のセルがある）」の行で、`pub_site_period_breakdown`（axis = sns / local / new_returning / channel / device_pv / device_sessions / dow / hour。Q-36、ADR 0003 判断 8）/ `pub_article_period_breakdown` / `pub_author_period_breakdown` / `pub_site_daily_channel` / `pub_site_daily_device` / `pub_site_period_heatmap`（L-1）に null が 1 つだけの（期間・軸）組がない。「1 セルだけ 5 未満で他は 0」の行は null が 1 つだけでよい（候補なし。M-1）。著者 × 内訳軸 で記事 1 本だけが伏さる組は著者セルも null（M-2） | NFR-33 |
| I-DB-08 | 伏せ値の生値が取れない | 「適用」の組み合わせの列に 1〜4 の値がない（0 は 0 のまま。D-16 確定）。`pub_article_daily.pageviews`、合計・累積列は生値。`_mask` を持つすべての組に整合の check 制約があり、値と mask が食い違う insert が失敗する。上位 N の 3 表で `sessions` < `MASK_THRESHOLD` の insert が失敗し、制約の値が設定値と一致する（監査 M-2） | FR-73、NFR-33 |
| I-DB-09 | 格納しない組み合わせがない | テーブル・ビュー名と列名に、記事 × 地域、記事 × 曜日 × 時間帯、著者 × デバイス、カテゴリ / タグ × 内訳軸、移動窓の参照元・市別に当たるものがない（名前の許可リストと突き合わせ: 02 §3・§4 の表の名前だけが存在する） | NFR-33、NFR-31、NFR-32 |
| I-DB-10 | 確定月・30 日時点 | `pub_site_month_referrer` / `pub_site_month_city` の period_id がすべて `is_confirmed = true` の月。`pub_article_referrer_30d` は `referrer_30d_computed_on` が入った記事だけ。T 未満の行がない | M-12、M-14、ADR 0003 判断 3 |
| I-DB-11 | ビューの列 = 契約 | 各 `pub_*` の列名と型が `pub-types.ts`（04 §4）と一致（U-20 と同じ生成結果を使う。言語をまたぐので I-DB-16 のスナップショットを介して Vitest 側で比較する） | 04 §2 |
| I-DB-12 | 著者の列 | `pub_author` と `wp_author` の列が display_name / author_slug / author_url（+ 内部の時刻列）だけ。メール・ログイン名・ユーザー ID・アバターの列がない | NFR-35 |
| I-DB-13 | 削除の反映 | 記事を `wp_post` から削除すると、関連する `article_*` の行が cascade で消え、`pub_*` から消える | FR-72、NFR-52 |
| I-DB-14 | マイグレーションの再適用 | 空の DB に全マイグレーションを順に適用して成功。`supabase db diff` が空（スキーマがすべてファイルにある） | NFR-73 |
| I-DB-15 | スキーマの usage | `has_schema_privilege(r, s, 'USAGE')` が、r ∈ {anon, authenticated, public(PUBLIC)} × s ∈ `public` と Supabase 管理スキーマ（02 §6 の一覧）以外の全スキーマ（`internal` を含む）で false。anon と authenticated が usage を持つスキーマの集合は「管理スキーマ + `public`」と完全に一致する（スキーマが増えたら失敗する。本番で一覧が違うときにマイグレーション末尾の検査で失敗するのは意図どおりで、確かめてから一覧を直す。02 §6）。`internal` スキーマに `pub_` で始まるオブジェクトがなく、`public` スキーマに `pub_` 以外の表・ビュー・関数がない。`internal.batch_run.counts` に check 制約があり、文字列値を含む jsonb の insert が失敗する（L-6）。`failed_step` は 02 §3.6 の 8 値、`error_kind` は 6 種別だけを受け付け、自由文字列の insert が失敗する（監査 M-3） | NFR-43（設計レビュー M-7、L-4、L-6） |
| I-DB-16 | 公開ビューの列のスナップショット | `information_schema.columns where table_schema='public' and table_name like 'pub_%'` の（ビュー名、列名、型）の集合が `tests/snapshots/pub-columns.json`（02 §5 の対応表から作る）と完全に一致。列名に `_mask` を含むものがなく、`author_count`・`share_count` がない。差分があれば失敗し、スナップショットの更新には NFR-39 の手順（ADR と security-auditor のレビュー）を PR で示す | NFR-43、NFR-39（設計レビュー M-7、M-4、M-5） |
| I-DB-17 | 分布と帯の計算（ビュー） | `pub_benchmark_curve` の各行が、同じフィクスチャから U-07（`quantiles`）で計算した p25 / p50 / p75・`population_size`・`population_window` と一致（12 か月 → 全期間の拡張、30 本未満で行なし、`scope = cat:<id>` は母集団 30 本以上の子カテゴリだけ、広告を含めない）。`pub_article_summary.band_7d`（age_days ≥ 7 のときだけ）と `band_30d`（N = min(age_days, 30) 日目の累積と曲線 (all, N) の比較）、`pub_author_summary.band_30d`（own_median_30d と曲線 (all, 30)）が U-08（`band`）の結果と一致。age_days < 3・曲線の行なし・値 null で null。p25 / p75 と等しい値が `middle`。`BACKFILL_START` より前に公開した記事（初日から日別がそろわない）は母集団に入らず、`pv_7d`、`pv_30d`、`band_7d`、`band_30d` が null で、`pub_category_period` の中央値にも入らず、`pub_article_cumulative` に行がない。当日に公開した記事は入る。SQL の日付が設定値と一致する。`article_daily` の行を変えると、曲線と帯が次の select で変わる（バッチの再実行なし）。`explain analyze` で `pub_benchmark_curve`、`pub_article_summary`、`pub_article_cumulative` の全行 select がローカルの 1,000 本のフィクスチャで 2 秒以内（超えるなら ADR 0003 判断 4 追記の (c) へ）。統計が古いときの実行計画でも満たすことを、nested loop の強制と、統計が「ページはあるが 0 行」の状態の 2 通りで確かめる（02 §4.1） | M-19、M-20、M-27、FR-21、FR-23 (3)、FR-31 (b)、ADR 0003 判断 4 追記（N-1） |
| I-DB-18 | `batch_writer` の権限 | (1) `information_schema.role_table_grants where grantee = 'batch_writer'` が許可リスト（02 §3.1〜§3.6 の表 × select / insert / update / delete。`batch_run` は delete なし。経路監査 L-2）と完全に一致し、truncate、references、trigger がない。(2) `internal.article_cumulative`、`internal.benchmark_curve`、すべての `public.pub_*` について `has_table_privilege('batch_writer', ..., 'SELECT')` が false。`batch_writer` で接続して `select * from public.pub_post` が `permission denied`。(3) `pg_policies` で `batch_writer_all` が許可リストの全表にあり、他のロール向けのポリシーがない。`pg_roles` で `rolbypassrls`、`rolsuper`、`rolcreaterole`、`rolcreatedb`、`rolreplication`、`rolinherit` がすべて false、`rolconnlimit` が 2。マイグレーションの適用直後（パスワード設定の前）は `rolcanlogin` が false（経路監査 L-1）。ロールの既定の `statement_timeout` が 120 秒。(4) `batch_writer` で許可した表に upsert と delete が成功し、`batch_run` への insert が `counts_is_numeric` の check を通る。`batch_run` への delete は `permission denied`。シーケンスの grant は、この insert が失敗したときだけ足す（経路監査 L-2）。(5) `supabase/migrations` と `supabase/seed` の SQL に `password` の文字列がない（大文字小文字を区別しない。W-4）。(6) `batch_writer` で実行した `create table`、`alter table`、`truncate` が拒否される。(7) すべてのスキーマで `has_schema_privilege` の USAGE と CREATE を見る。CREATE はどこにもない。USAGE の許可は `internal` と、PUBLIC 経由であることを確認した `public` だけ（`pg_catalog` と `information_schema` は USAGE の判定から除く。02 §6）。(8) `information_schema.routine_privileges` と `role_usage_grants` で `batch_writer` が grantee のものが `internal.counts_is_numeric` と必要なシーケンスだけ。(9) `pg_auth_members` で `batch_writer` が member の行が 0 件。(10) `supabase/checks/batch_writer_privileges.sql` が 0 行を返し、その本文がマイグレーションの検査（`0008_privilege_checks.sql`）と一致する（W-8。同じ SQL を A-11 で本番にも流す）。検査のファイルは `information_schema` を読まず、権限のいちばん少ない役割（anon）に切り替えて流しても、0 行であることと、権限を広げたときに違反を返すことが変わらない（2026-11-24） | NFR-43、NFR-22、NFR-40、ADR 0009 |

実装: `apps/batch/tests/db/` に pytest を置き、`DATABASE_URL`（ローカルの管理接続）で psycopg で接続する。`batch_writer` の検査はそのロールで接続し直す。anon の検査は、anon の JWT を使う PostgREST 経由（httpx、ローカルの anon キー）と、`set local role anon` の SQL の両方で行う（PostgREST 層の見落としを防ぐ）。

## 5. 結合テスト（バッチ: GA4 / WP のモック）

| ID | 検査 | 合格条件 | 受入基準 |
| --- | --- | --- | --- |
| I-B-01 | `daily` の端から端 | `batch_writer` で接続し（ローカル）、GA4 の偽クライアント（固定 JSON、問い合わせごと）とモック WP（posts 3 ページ、categories、tags、`users/<id>`）に対して実行し、Supabase ローカルの内部表が期待値（手計算）と一致。`batch_run` に success | FR-70、FR-76 |
| I-B-02 | 直近 7 日の再取得 | 2 回目の実行で GA4 モックの直近 7 日の値を変えると上書きされ、8 日以上前は変わらない。伏せ判定が「伏せ → 表示」に変わる | FR-71、NFR-03、D-08 |
| I-B-03 | 記事の削除・protected | 2 回目の WP モックで 1 本を消し、1 本を `content.protected = true` にすると、両方が関連集計とともに消える | FR-72、NFR-34、NFR-52 |
| I-B-04 | 失敗時 | GA4 モックが 500 / 429 を返すと、`batch_run` に failed と `failed_step` / `error_kind` が入り、ログに工程と種別だけが出る（応答本文、行データ、トークンがない）。ワークフローは失敗で終わり、GitHub の失敗通知メールの対象になる。既存のデータは残る | FR-74、NFR-44、NFR-90 |
| I-B-05 | ログの規律 | 実行ログの全文に、`Bearer`、`eyJ`（JWT）、`postgresql://`、`pooler`、`batch_writer`、著者名、記事タイトル、API 応答の JSON が含まれない。件数と所要時間だけ | NFR-44、03 §15 |
| I-B-06 | WP への問い合わせ | wp/v2 だけ、差分（`modified_after`）、リクエスト間隔 ≥ 設定値（モックが受信時刻を記録）。1 回の daily で posts の全件取得をしない（2 回目） | NFR-72、FR-72 |
| I-B-07 | 割当の記録 | `returnPropertyQuota` の値を実行記録に残し、1 回の daily のリクエスト数が D-01 の見込み（約 30）の 1.5 倍以内 | NFR-61 |
| I-B-08 | バックフィル | 開始日 2025-10-08〜基準日を分割して実行し、`site_daily` の行数が日数と一致。開始日は環境変数 | FR-75、NFR-50 |
| I-B-09 | publish | 成功時に Deploy Hook（モック URL）が 1 回だけ POST される。失敗時は呼ばれない。`publish_only` は取得をせず Hook だけ呼び、`batch_run` に行を書かない（L-7）。実行ログに Hook の URL と応答本文が含まれない（L-8） | NFR-11、ADR 0006 |
| I-B-10 | 欠番 | 除外リストの変更は初回対象外（2026-11-04、依頼者の決定）。ID は振り直さない | ― |
| I-B-11 | 未処理例外 | テスト用のフックで (a) 工程の途中で例外を送出、(b) `threading.Thread` の中の未処理例外、(c) psycopg の接続失敗（誤ったパスワード、存在しない host。接続文字列の形式の誤りも）、(d) psycopg の制約違反（`Failing row contains` を含むエラーを実際に起こす）、(e) GA4 の偽物が `properties/123456789` を含む例外を送出、(f) `httpx` が Deploy Hook の URL を含む例外を送出、(g) pydantic の検証エラー（入力値に秘密らしい文字列を入れる）、(h) 閉じたポートへの実際の gRPC 呼び出し（`GRPC_VERBOSITY` を環境変数で渡さずに実行する。偽の GA4 では gRPC の C 実装の出力を通らないため）、(i) `sys.exit("msg")`、(j) import 時の例外（フック登録より後の遅延 import で起こす）、(k) 独自のレベルとハンドラ（stderr と stdout への `StreamHandler`）を持つロガーへの出力のあとの例外、の 11 通りを起こす。サブプロセスで `python -m takatsu_batch` を実行し、いずれも終了コード 1。(c) と (j) を除いて `batch_run` が `failed` で `error_kind` が分類値（`unknown` を含む）。(c) と (j) は `batch_run` を `failed` にできない（03 §14 の 6。経路監査 L-6）ので、行の状態を求めない。(b) は後始末を挟まずに終えるので `running` のまま残り、次回以降の preflight が `failed` / `unknown` に直す（03 §1、§14 の 6。構築 2 で確定）。この直し方も結合で確かめる。(h) の `error_kind` は `network`。stderr は 0 バイト。stdout / stderr の全文に `postgresql://`、`pooler`、`batch_writer`、`Failing row`、`Key (`、`https://`、`properties/`、`eyJ`、6 桁以上の数字列（`\d{6,}`）、`Traceback`、`File "` が含まれない | NFR-44（設計レビュー M-8）、03 §14 |

モックの応答は `apps/batch/tests/support/batch_scenario.py` に、手で作った固定の値として置く（構築 2 で確定。期待値の手計算と同じ場所で読めるよう、JSON ファイルではなく Python の辞書にした）。GA4 の偽クライアント（`tests/support/fake_ga4.py`）は `BetaAnalyticsDataClient.run_report` と同じ呼び出しの形を持ち、固定の行を `RunReportResponse` に変換して返す（gRPC のモックサーバーを立てない）。問い合わせが 03 §5.4 の 19 種のどれにも当たらなければ失敗にする。WP の偽物は `tests/support/fake_wp.py`。本番から写した値は使わず、手で作る（著者名・タイトルは架空）。

実装: `apps/batch/tests/integration/`。I-B-01〜I-B-09 は `pipeline.run_batch` をテストのプロセスの中で呼び、I-B-11 は本物のエントリを子プロセスで動かす（`tests/support/entry_harness.py` が偽物を差し込み、壊し方を 1 つだけ起こす）。I-B-04 の「ワークフローは失敗で終わる」は、終了コード 1 で確かめる。

### 5.1 WP 取得の中継（ADR 0011）

中継のテストは偽の上流で行い、本物の WordPress に接続しない（NFR-72、ADR 0011 §7）。既存の ID は振り直さず、中継の項目には `R-` を使う。テストの実装との対応と実行結果は未確認（実装監査はテスト名の Grep だけで、実行は CI の `wp-relay` ジョブと `apps/batch` のテストで確かめる）。

| ID | 対象 | 確かめること | 関係 |
| --- | --- | --- | --- |
| R-01 | 認証 | トークンの不一致・欠落、環境変数の未設定や空で 401。本文は空。検査はトークン → メソッド → パスとクエリの順で、未認証の相手にメソッドや値の検証結果を返さない | ADR 0011 §3、NFR-44 |
| R-02 | 許可リスト | GET 以外は 405。パスの完全一致（`..`、エンコード、末尾の `/` を拒否）。表にないキー、重複、必須のキーの欠落、値の形の誤りで 400 | ADR 0011 §2 |
| R-03 | 転送 | 転送先が定数のオリジンに固定される。クエリは検証済みの組から作る。受信ヘッダを転送しない。リダイレクトを追わない。中継の中で再試行しない | ADR 0011 §2、NFR-72 |
| R-04 | 応答 | 返すのは状態コード、2xx の本文、形の合う `X-WP-Total` と `X-WP-TotalPages` と固定のヘッダだけ。4 MB 超で 413、接続不可で 502、20 秒超で 504 | ADR 0011 §4 |
| R-05 | ログ | 1 行に `outcome`、`status`、`duration_ms` だけ。トークン、クエリの値、パスの ID、本文を出さない | ADR 0011 §5、NFR-44 |
| R-06 | バッチの中継あり・なし | 両方とも未設定なら直接接続で `Authorization` と `X-WP-Path` を送らない。片方だけの設定と URL の形の誤りは起動時に失敗し、値をメッセージに入れない。中継の失敗時に直接接続へ切り替えない | ADR 0011 §6 |
| R-07 | 定数の一致 | `_fields` の許可値と `User-Agent` を `contracts/constants.json` に置き、S-16 と同じ形で両方のテストから検査する | ADR 0011 §2、S-16 |

## 6. E2E（Playwright、プレビュー環境）

CI 内の `next build`（Supabase ローカルのフィクスチャ）に対して実行する。Preview URL には E-01〜E-05 だけ（スモーク。デプロイ工程で行う。§11）。

各 ID を実装した spec ファイル（`apps/web/e2e/*.spec.ts`）とスクリプト、件数、fixme は `apps/web/e2e/README.md` の対応表を正とする（本書には写さない）。動かし方は `apps/web/README.md`。Chromium は `pnpm run e2e`、WebKit と Firefox は `pnpm run e2e:browsers`（E-21）。

| ID | 検査 | 合格条件 | 受入基準 |
| --- | --- | --- | --- |
| E-01 | 応答ヘッダ | 全画面（S-01〜S-08、404）で `Content-Security-Policy`（指示の集合が `apps/web/next.config.ts` と ADR 0010 の一覧に完全に一致する。`'unsafe-inline'` は `script-src` の 1 か所だけで、`style-src 'self'`、`script-src-attr 'none'`、`object-src 'none'` を含む）、`X-Content-Type-Options: nosniff`、`Referrer-Policy`、`X-Frame-Options: DENY` / `frame-ancestors 'none'`、`X-Robots-Tag: noindex, nofollow` | NFR-91、NFR-21、06 §6 |
| E-02 | noindex | 全画面の `<meta name="robots">` が noindex, nofollow。`/robots.txt` が `Disallow: /` | NFR-21 |
| E-03 | 404 | 存在しない記事 ID、存在しない slug、不正な形式（`/articles/abc`、`/authors/A%20B`）がすべて同じ状態コード 404 と同じ本文（CommonNotes はない。05 §10）。スタックトレース・内部 URL・SQL がない。画面のパスの形をした 404（例 `/articles/999999`）でも、ブラウザのエラー（描き直し）がない（05 §2.7 の `useRenderedPathname`） | FR-06、FR-23、FR-30、NFR-91 |
| E-04 | 配信される JS と HTML | ビルド出力（`.next/static`、HTML）に `SUPABASE_URL` の値、anon キーの先頭 20 文字、`supabase.co` の文字列が含まれない（CI のビルドではテスト用のダミー値を環境変数に入れ、その値で検索する。L-5）。`NEXT_PUBLIC_` で始まる環境変数がビルド出力に 1 つもない | NFR-42 |
| E-05 | 主要画面の存在 | S-01〜S-08 が 200 で開き、h1 が §1 の問いの文言 | NFR-94 |
| E-06 | 期間切り替えと URL | `?p=last7` などで表示が変わり、URL が同期する。別のコンテキストで同じ URL を開くと同じ表示。`?p=prev28`、`?p=m1999-01`、`?p=<script>` は既定（直近 28 日）になりエラーが出ない | FR-01、FR-06、FR-03、NFR-91 |
| E-07 | 並べ替えの制限 | S-02e で絞り込みなし・親カテゴリのみのとき並び UI がなく、`?sort=pv` を付けても公開日順。著者 / 子カテゴリ / 公開年月で絞ると多い順の UI が出る。少ない順の UI がどこにもない。S-05 は常に並べ替え可 | FR-24、NFR-98 |
| E-08 | 順位の数字がない、0 本の著者がない | S-02a〜S-02e、S-05、S-07b、S-08 の表に連番の列・先頭の数字がない。判定は、見出しに連番・順位の列（`#`、`No.`、「順」「位」「順位」「ランク」）がない、行の先頭のセルが 3 桁までの数（`^\d{1,3}\.?(\s|$)`）でない、「◯ 位」のセルがない、の 3 つ（構築 3 で直した。旧案の `^\d+\.?\s` は「2 日目: 30 回」や「2026 年 11 月」にも当たるため）。S-08 のライターの表に本数 0 の行がなく（フィクスチャの「期間内に公開なし」の著者が載らない）、見出しが「この期間に記事を公開したライター（名前の順）」 | NFR-36、FR-51 |
| E-09 | 伏せ値の表示 | フィクスチャで伏せ値になる区分（一次・二次とも）が「—」と「伏せ値」で、両者の DOM が同じクラス・文言。セルに「5 回未満」の文言がない（説明文の文言は NFR-99） | FR-73、NFR-33、NFR-96 |
| E-10 | 比率の分母 | 分母 19 のフィクスチャで % が出ず差だけ、20 で % が出る | NFR-96、FR-01 |
| E-11 | 色 | 記事・著者の数値要素の computed color が設計トークン（基調色の濃淡とグレー）のいずれかで、赤・緑系の色（hue 0〜20、100〜160）がない。帯の 3 区分が同じ色 | NFR-97 |
| E-12 | 禁止語 | 全画面の本文に「偏り」「下位」「読まれなかった」「順位」「ランキング」「あなた」「鮮度」「（軸）」がない。「出ません」で終わる文がない | NFR-97、NFR-99 |
| E-13 | スマホ幅と中間の幅 | viewport 360 × 740 で、各表が 4 列以下 + 「詳しく」、ヒートマップの列が 6、ページ全体の横スクロールが S-06b 以外で発生しない（記事の画面のサブナビの横送りは表ではないので対象外。05 §2.6）。加えて幅 800px と 1,024px で、全画面のページ全体が横にはみ出さない（details を開いても。記事の表のはみ出しは表の枠の中だけ）（`apps/web/e2e/narrow.spec.ts`、`apps/web/e2e/widths.spec.ts`） | NFR-81、NFR-99 |
| E-14 | 共通説明文 | 出す画面には CommonNotes が 1 つで、閉じた `details` の中にあり（見出し「このページの数字について」が `summary`）、項目はその画面の表のとおり（05 §2.7）。S-04 と 404 にはない。S-08 は 2 項目（公開本数、比率） | NFR-99 |
| E-15 | 著者一覧 | S-04 に数字（`\d`）を含むセルがない。リンクの href に slug があり、テキストノードに slug がない。S-05 の本文にも slug が現れない | FR-30、NFR-35 |
| E-16 | 外部リンク | 全画面の `a[href^="http"]` が `https://takatsu-connect.com/` 配下だけ。記事の一覧（`ArticleTable`。S-02a〜e、S-07b、S-05 の記事の一覧）に外部リンクがない。記事詳細（S-03 の先頭の題名）とライターのページ（S-05 の「高津コネクトの紹介ページ」）に、新しいタブで開く外部リンクと四角と矢印のアイコンがある（05 §2.7） | FR-04、NFR-91 |
| E-17 | 初期表示 | Lighthouse（モバイル、Slow 4G）の LCP ≤ 3.0 秒、HTML サイズ（埋め込み JSON 込み）が 04 §6 の目安以内（gzip 後で S-01 ≤ 40 KB、S-02e ≤ 50 KB、S-03 ≤ 20 KB。`pnpm run check:build`）。超えたら 04 §6 の案を適用。構築 3 では大きさの検査だけを実装した。LCP は未実施（Lighthouse を入れていない。§11） | NFR-10、NFR-12 |
| E-18 | データ更新の遅れ | フィクスチャの `pub_meta.is_stale = true` で DataStatus に「更新が遅れています」 | FR-02、NFR-90 |
| E-19 | 日別推移 | 切り替えが「読まれた回数」「訪問回数」の 2 つだけ。読んだ人の数の選択肢がない。未確定 3 日が薄いクラスで、前期間の線は点線（`stroke-dasharray`）と別のクラス。公開日の点がフィクスチャの公開日に一致。90 日を選ぶと週別が既定で日別に切り替えられる。固定行が初期表示から埋まり、行頭に「グラフの日付をタップすると」の文がある。S-03 の日別推移に前期間の線がない | FR-11、M-26、Q-35 |
| E-20 | 参照元・市別・リンク元の非連動 | 期間を変えても S-01 のリンク元・市別、S-03 のリンク元の値と注記（05 §3・§5 の「月ごとに集計しています。上で期間を選び直しても変わりません。」「公開から 30 日間の集計です。期間を選び直しても変わりません。」）が変わらない。30 日未満の記事は「公開から 30 日たつと出ます」（05 §5 と実装に合わせた。要件の文言との食い違いは §11） | FR-13、FR-15、FR-23 |
| E-21 | ブラウザ | E-05〜E-09 を Chromium、WebKit、Firefox で実行（`pnpm run e2e:browsers` が WebKit と Firefox）。WebKit だけ、E-06 の CSP 違反の検査で期間の select に `style-src-attr` の違反が 1 件出るので fixme にしている（§11） | NFR-80 |
| E-22 | 画面レビューの反映（責めない形） | S-03: 本文に ▲▼ と「前の 28 日と比べて」がなく、「公開からの合計は」がある。h1 が「この記事はどう読まれた？」。`PeriodPicker` が「公開からの読まれ方」「到達のお知らせ」「◯◯さんのこれまでの記事と比べて」の後ろにある。S-05: 「1 人あたり」「真ん中です」（著者の本数の中央値）がなく、(b) の文が「◯◯さんの記事は、公開から 30 日で」で始まり、旧 (e) の文が別行にない。期間内の公開が 0 本のフィクスチャで「どれも、この期間より前に公開した記事です。」（`s05.summary.a.zero`。構築 3 で 05 §6.2 に合わせた）が出て「0 本公開し」が出ない。到達がない期間で「到達のお知らせ」の見出しがない。S-02b・S-05 の `BandDot` の点の `cx` が 3 つの固定値のいずれか。S-01: 「読者はどんな人？」の `<details>` が幅 1280 で `open`、360 で閉。各 HBar の節に「〜のうち」の前置きがある。全画面で「〜になると出ます」の形以外の不在文（「〜のため出ません」）がない | FR-23、FR-31、FR-51、NFR-36、NFR-94〜NFR-99（advice/2026-11-03-screens-review.md 高 1〜5、中） |

## 7. CI の検査

`ci.yml`（PR と main への push。S-01〜S-12、S-15〜S-18 を `checks` ジョブで流す）と `integration.yml`（S-13、S-14、§4〜§6。結果が変わりうるパスを変えたときだけ動き、PR の merge コミットでは動かさない。ADR 0014）。すべて必須チェック。

| ID | 検査 | 実装 | 受入基準 |
| --- | --- | --- | --- |
| S-01 | `NEXT_PUBLIC_SUPABASE` を含む識別子の禁止 | リポジトリ全体（`.env.example`、`vercel.json`、`next.config.*`、ソース）を `grep -r "NEXT_PUBLIC_SUPABASE"` → 1 件でも失敗。加えて ESLint `no-restricted-syntax` で `process.env.NEXT_PUBLIC_*` を `apps/web` の Client Component で禁止 | NFR-42 |
| S-02 | `from('pub_')` 以外のテーブル名の禁止 | ESLint 独自ルール（`apps/web` 内の `.from(` の第 1 引数が文字列リテラルで `pub_` 始まりでなければエラー。変数を渡すのもエラー）。`apps/web/src/data/pub/` 以外で `.from(` を使うのもエラー | ADR 0006、NFR-43 |
| S-03 | `style` prop と `dangerouslySetInnerHTML` の禁止 | `react/forbid-dom-props`（style）、`react/no-danger` | ADR 0008、NFR-91 |
| S-04 | JSX のリテラル日本語の禁止（辞書経由） | `react/jsx-no-literals`（`noStrings`、`ignoreProps`）。例外は `ui-text.ts` | NFR-99、Q-29 |
| S-05 | 禁止語 | `ui-text.ts` と `apps/web` の `grep`（偏り、下位、読まれなかった、順位、ランキング） | NFR-97 |
| S-06 | GA4 / WP の禁止名 | `apps/batch/src` の `grep`（newUsers、totalUsers、engagedSessions、engagementRate、averageSessionDuration、bounceRate、pageReferrer、pageLocation、`/comments`、著者の一覧の `/users`（個別の `/users/<id>` は 03 §4 のとおり使う）、`realtime`、`run_realtime_report`）。同じ検査を pytest（`tests/test_static_rules.py`）でも行う | M-04〜M-08、M-42、NFR-04、NFR-32、NFR-38 |
| S-07 | 直接のログ出力の禁止 | BI は ESLint `no-console`。バッチは ruff T201（`print`）と `banned-api`（`logging`、`traceback`、`pprint` を `log.py`、`errors.py` の外で禁止） | NFR-44 |
| S-08 | 依存の脆弱性 | `pip-audit --require-hashes -r apps/batch/requirements.txt`（例外は `--ignore-vuln` に理由つきで。`--disable-pip` は要確認 ADR 0009 V-6）と `pnpm audit --audit-level=high`（`apps/web`。例外は `pnpm audit` の ignore に理由つきで）。失敗で止める。同じ検査を週 1 の `audit.yml`（`schedule`）でも流し、失敗を通知する（W-9）。本番の `requirements.txt` に `colorama` がない（経路監査 L-7） | 06 §10、NFR-45 |
| S-09 | 秘密の検出 | gitleaks（全履歴は初回、以後は差分）。Supabase のキーの形（`eyJ…` の JWT）、Postgres の接続文字列（`postgresql://` の後に `:` と `@` を含むもの。`pooler.supabase.com` を含むもの）、Deploy Hook URL（`api.vercel.com/v1/integrations/deploy/`）、GCP の鍵（`"type": "service_account"`）のパターンを追加 | NFR-40、NFR-41 |
| S-10 | ワークフローの規律 | actionlint。`permissions:` が全ワークフローにあり、`id-token: write` は GCP 認証ジョブだけ、`pull_request_target` がない、`uses:` がすべて 40 桁 SHA（`grep -E 'uses: .+@[0-9a-f]{40}'` と一致しない行があれば失敗）、schedule のジョブに `if: github.ref == 'refs/heads/main'`。heartbeat の分離（M-3）: `contents: write` が現れるのは `heartbeat.yml` だけ（`grep -l 'contents: write' .github/workflows/*` の結果が `heartbeat.yml` のみ）。`heartbeat.yml` の `uses:` が `actions/checkout` だけで、`run:` に `pnpm`・`npm`・`node`・`pip`・`python` がなく、`secrets.` の参照がなく、`id-token` がない。`daily.yml` の最上位 `permissions` が `contents: read`。`daily.yml` の `uses:` が `actions/checkout`、`actions/setup-python`、`google-github-actions/auth` だけで、`astral-sh/` がどのワークフローにもない。`SUPABASE_BATCH_DB_URL` の参照が `daily` と `backfill` の取得・書き込みのステップだけ。`SUPABASE_BATCH_DB_URL` と `VERCEL_DEPLOY_HOOK_URL` を参照するジョブに `environment: production` がある。`environment:` は `daily.yml` だけに現れる（W-3。ブランチ制限そのものは YAML に現れないので A-11 で確認）。`daily.yml` の `pip install` に `--require-hashes --only-binary :all:` がある（W-9）。`audit.yml` が週 1 の `schedule` を持ち、`permissions` が `contents: read` だけで、`secrets.` の参照と `id-token` がない。自動 merge がない（`gh pr merge`、`--auto`、`automerge` がワークフローに現れない）。`.github/dependabot.yml` に `cooldown` がある（W-9。設定の形は要確認 ADR 0009 V-6）。ワークフローに `PG` で始まる環境変数の設定がない（ADR 0009「TLS」） | NFR-45、ADR 0009 |
| S-11 | 応答ヘッダ | `next build` → `next start` → 全ルートに対して `curl -I` し、E-01 の値を検査（E2E と二重。Playwright が落ちても単独で分かるように）。実装済み: `apps/web/scripts/check-headers.mjs`（`pnpm run check:headers`） | NFR-91 |
| S-12 | 型検査と lint | バッチ: `ruff check`、`ruff format --check`、`mypy --strict`。BI: `tsc --noEmit`、ESLint、Prettier | ― |
| S-13 | マイグレーションと公開ビュー | §4 の I-DB-01〜I-DB-18（スキーマの usage、列のスナップショット、`batch_writer` の権限を含む） | NFR-43 |
| S-14 | ビルド出力の検査 | E-04（`.next/static` と HTML に `SUPABASE_URL` の値と anon キーの先頭 20 文字がない。L-5）と E-17 のサイズ（gzip 後）。実装済み: `apps/web/scripts/check-build-output.mjs`（`pnpm run check:build`）。`pnpm run build` は最初に `.next/cache/fetch-cache` を消す（`scripts/clean-fetch-cache.mjs`。前のビルドの古いデータのページが混ざる不具合の対策） | NFR-42、NFR-10 |
| S-15 | `.env.example` の形 | 各行が `NAME=` だけ（値がない）。本番の名前の一覧（03 §16、06 §3）と一致 | NFR-40 |

| S-16 | 言語をまたぐ定数の一致 | `contracts/constants.json`（`SITE_ORIGIN`、チャネル 5 区分、SNS 5 区分、axis、鮮度区分、移動窓の期間 ID）と、Python の定数、TypeScript の定数が一致することを pytest（`tests/test_contracts.py`）と Vitest の両方で検査 | ADR 0004、FR-04 |
| S-17 | バッチが公開ビューと分布のビューに触れない | `apps/batch/src` の `grep`（`pub_`、`benchmark_curve`、`article_cumulative`、`SERVICE_ROLE`）で 1 件でも失敗。同じ検査を pytest（`tests/test_static_rules.py`）でも行う | ADR 0009 |
| S-18 | 例外の情報を使わない | `apps/batch/src` に対する ruff の `banned-api` と `grep`（`.diag`、`.pgconn`、`.pgresult`、`str(e)`、`repr(e)`、`format_exc`、`format_exception`、`print_exc`、`logging.exception`、`basicConfig`）。`grep` は `str(exc)`、`f"{e}"`、`__context__`、`__traceback__` を見逃すので、`ast` のテストで `apps/batch/src` の全 `except ... as` を調べ、束縛名が `classify_error` への受け渡しにだけ使われていることを検査する（経路監査 L-5。`errors.py` の中は型の判定と `sqlstate` の参照だけを許す）。`__main__.py` と `__init__.py` の最上位の import が標準ライブラリだけで、`__init__.py` に処理がないことも `ast` で検査する（W-7）。pydantic のモデルが共通の基底クラス（`hide_input_in_errors=True`）を継承していることをテストで検査 | NFR-44、03 §14・§15 |

- ローカルでも `pnpm check`（`apps/web`）と `ruff check`、`mypy`、`pytest`（`apps/batch`）で S-01〜S-07、S-12 を同じ設定で実行できるようにする。

## 8. 手動の受入（目視・照合）

06_acceptance.md の「照合」「目視」のうち自動化しないもの。初回公開前に 1 回、要件変更時に該当分。証跡は要件 ID・日付・結果・スクリーンショットの要約（行データや秘密情報なし）。

| ID | 手順 | 受入基準 |
| --- | --- | --- |
| A-01 | GA4 標準レポートとの照合: 確定した任意の 7 日間について、全体の表示回数・セッション・ユーザー、上位 10 記事の表示回数、チャネル別、デバイス別、地域別、曜日 × 時間帯、ランディングページ別、scroll、AddToAnyShare を比べる（基準日の 8 日以上前） | M-01〜M-03、M-06、M-09〜M-17、M-41 |
| A-02 | WP REST API との照合: 公開記事数、著者別・カテゴリ別・タグ別の本数、日別公開本数 | M-26、M-30〜M-33 |
| A-03 | 派生指標の手計算: 記事 3 本の累積、母集団の分位、鮮度、最近 / 久しぶり、到達、自分の過去、以前の記事 | M-18〜M-25、M-27、M-34 |
| A-04 | 画面の言葉: 各画面の言葉が 02_metrics.md「画面での名称」と glossary §1 に一致、GA4 名は括弧のみ、注記が各指標にある、見出しが問いの形、比較の相手が添えられている | NFR-94、NFR-95、NFR-99、M-01〜M-03 の名称 |
| A-05 | 性能: Preview を通常の回線（モバイル回線を含む）で開き、主要な数値とグラフが 3 秒以内。同時 10 人程度の通常操作 | NFR-10、NFR-12 |
| A-06 | ブラウザ: Chrome、Safari、Edge、Firefox の最新版と 1 つ前で全画面 | NFR-80 |
| A-07 | 鮮度: 連続 5 営業日、T 時（7:00 JST）までに前々日（基準日）の分が表示されている | NFR-02 |
| A-08 | 運用: 失敗通知の受信（GitHub のメール。Q-12 確定）、再実行で復旧、60 日停止対策の確認手順、`publish_only` での再生成（Preview 相当の環境で） | FR-74、NFR-70、NFR-71、NFR-11、NFR-73 |
| A-09 | 秘密: Google Cloud の鍵一覧に JSON 鍵がない、Vercel / Actions の環境変数以外に受け渡し経路がない、リポジトリ履歴に鍵・トークンがない | NFR-40、NFR-41、NFR-44 |
| A-10 | 無料枠: 初回公開後 1 か月の請求 | NFR-60 |
| A-11 | 本番の DB 接続（CI のローカル環境に pooler と TLS がないため）。前提: TLS の基準は ADR 0009 の確認項目 1 の結果で第 1（verify-full + 固定した CA）に確定している。第 3 の `require` では実施しない。`alter role batch_writer login password ...` の後、Actions のランナー（`workflow_dispatch` の初回 `backfill`）から pooler に接続して書き込めること。採用した基準で TLS が通ること。`require_auth=scram-sha-256` と `connection limit 2` が pooler 経由で問題ないこと。実行ログに接続文字列の部品が出ていないこと。`supabase/checks/batch_writer_privileges.sql` を本番の SQL エディタで実行して 0 行であること（W-8）。Environment `production` の配備ブランチが main だけで、リポジトリの Secret に同名の値が残っておらず、main 以外のブランチのワークフローからその Secret を使えないこと（W-3。結果の値を記録しない）。中継（ADR 0011）について、初回 `backfill` の wp_fetch が中継経由で成功すること、関数が `api/relay` の 1 つでプレビューがなく、トークンなしの要求が 401 で、リージョンが hnd1 であること（docs/operations/deploy.md 手順 8.5。確認のためだけの問い合わせを WordPress に流さない）。`per_page=100` の応答の実サイズを 1 回確かめること | NFR-43、NFR-44、NFR-45、NFR-72、ADR 0009、ADR 0011 |

## 9. 受入基準との対応表

06_acceptance.md の ID → テスト ID。「自動」は CI で毎回、「手動」は §8。

| 受入 ID | テスト | 種別 |
| --- | --- | --- |
| M-01〜M-03 | A-01、A-04、U-22、E-19（M-03 が日別推移にない） | 手動 + 自動 |
| M-03、M-15 | U-22（dateRanges）、I-B-01、A-01 | 自動 + 手動 |
| M-04、M-05、M-07、M-08（廃止） | U-22、S-06、I-DB-09 | 自動 |
| M-06 | A-01、U-14（分母 20）、E-10 | 手動 + 自動 |
| M-09 | U-16、U-22、A-01 | 自動 + 手動 |
| M-10 | U-03、A-01、A-04 | 自動 + 手動 |
| M-11、M-12 | U-02、U-05、I-DB-07、I-DB-10、A-01 | 自動 + 手動 |
| M-13、M-14、M-16、M-17 | U-05、U-17、U-22、I-DB-09、I-DB-10、A-01、E-13 | 自動 + 手動 |
| M-18、M-20 | U-06、I-DB-08、A-03 | 自動 + 手動 |
| M-19 | U-07、U-08、I-DB-05（母集団）、I-DB-17、A-03 | 自動 + 手動 |
| M-21、M-22 | U-09、U-10、E-08、A-03 | 自動 + 手動 |
| M-23 | U-11、A-03 | 自動 + 手動 |
| M-24 | U-12、A-03 | 自動 + 手動 |
| M-25 | I-DB-05（freshness 集計）、A-03 | 自動 + 手動 |
| M-26 | E-19、A-02 | 自動 + 手動 |
| M-27 | U-07、I-DB-05、I-DB-17、A-03 | 自動 + 手動 |
| M-30〜M-33 | I-B-01、A-02、E-08 | 自動 + 手動 |
| M-34 | A-03、E-20（前年なし） | 手動 + 自動 |
| M-41 | 初回対象外（M-4）。U-22 で AddToAnyShare の問い合わせがないことを確認。I-DB-16 で share_count 列がないこと | 自動 |
| M-42（廃止）、M-43 | U-23、S-06、I-DB-09 | 自動 |
| FR-01 | U-13、U-14、E-06、E-10 | 自動 |
| FR-02 | U-25、E-18、E-19 | 自動 |
| FR-03 | U-18、E-06 | 自動 |
| FR-04 | U-26、E-16、S-16 | 自動 |
| FR-05 | （Q-19 で要と決まったとき: 表と CSV の一致を U で） | ― |
| FR-06 | E-03、E-06 | 自動 |
| FR-10〜FR-17 | E-05、E-19、E-20、E-22（「読者はどんな人？」の折りたたみ、HBar の前置き）、A-01、A-04 | 自動 + 手動 |
| FR-20〜FR-22 | E-08、E-05、E-22（BandDot の固定位置）、I-DB-17（band_30d = 同じ日数の帯）、A-04（4 列、新着の印、注記） | 自動 + 手動 |
| FR-23 | E-03、E-20、E-22（前期間比なし、公開からの合計、節の順序、h1）、A-03、A-04 | 自動 + 手動 |
| FR-24 | U-18、E-07 | 自動 |
| FR-25 | U-10、E-08 | 自動 |
| FR-30 | E-03、E-15 | 自動 |
| FR-31 | A-03、A-04、E-11（矢印の色）、E-22（参考値なし、(b)(e) の統合、0 本の文、到達の見出し） | 手動 + 自動 |
| FR-32 | E-07、E-13 | 自動 |
| FR-33 | I-DB-07、I-DB-09、A-03 | 自動 + 手動 |
| FR-34 | U-10、E-08 | 自動 |
| FR-35（廃止） | E-08、S-05（順位・ランキングの語）、`grep` で `RANKING` の設定名がない（S-06 に追加） | 自動 |
| FR-36 | 初回対象外（2026-11-04、依頼者の決定）。テストなし | ― |
| FR-40 | I-DB-05、A-02、A-04 | 自動 + 手動 |
| FR-41 | E-20、A-03 | 自動 + 手動 |
| FR-42 | I-DB-06、E-08 | 自動 |
| FR-50〜FR-52 | A-02、E-08（0 本の著者が載らない）、I-DB-05（author_count がない。M-5）、E-05（S-08 の主表示に「人のライター」がない） | 手動 + 自動 |
| FR-53 | I-B-01 の変種（GA4 モックが空）で S-08 が描ける（E-05 の変種） | 自動 |
| FR-61 | 初回対象外（M-4）。U-22、I-DB-16、E-05（`/reactions` が 404） | 自動 |
| FR-62（廃止）、FR-63 | U-23、S-06、I-DB-09 | 自動 |
| FR-70 | I-B-01、S-10（schedule）、A-07 | 自動 + 手動 |
| FR-71 | I-B-02 | 自動 |
| FR-72 | I-B-03、I-B-06、U-23 | 自動 |
| FR-73 | U-04、U-05、I-DB-03、I-DB-07、I-DB-08、E-09 | 自動 |
| FR-74 | I-B-04、A-08 | 自動 + 手動 |
| FR-75 | I-B-08 | 自動 |
| FR-76 | I-B-01、I-B-05、E-18 | 自動 |
| NFR-01、NFR-02 | S-10、A-07 | 自動 + 手動 |
| NFR-03 | I-B-02 | 自動 |
| NFR-04 | S-06、U-22 | 自動 |
| NFR-10、NFR-12 | E-17、A-05 | 自動 + 手動 |
| NFR-11 | I-B-09、A-08 | 自動 + 手動 |
| NFR-20 | E-05（ログイン画面がない）、S-02（認証コードがない: `grep -r "auth\." apps/web` が 0） | 自動 |
| NFR-21 | E-01、E-02 | 自動 |
| NFR-22 | S-06（RANKING）、A-09、I-DB-01 | 自動 + 手動 |
| NFR-30〜NFR-32 | I-DB-09、U-22、U-23 | 自動 |
| NFR-33 | U-04、U-05、U-27、I-DB-03、I-DB-07〜I-DB-10、E-09、E-10 | 自動 |
| NFR-34 | U-23、I-B-03 | 自動 |
| NFR-35 | I-DB-12、U-23、E-15 | 自動 |
| NFR-36 | E-07、E-08、E-15、S-05 | 自動 |
| NFR-37、NFR-38 | U-22、I-DB-09 | 自動 |
| NFR-39 | （手順。A-09 の際に ADR と要件の整合を確認） | 手動 |
| NFR-40、NFR-41 | S-09、S-15、A-09 | 自動 + 手動 |
| NFR-42 | S-01、E-04 | 自動 |
| NFR-43 | I-DB-01（service_role に権限がないことを含む）、I-DB-02、I-DB-15、I-DB-16、I-DB-18（`batch_writer` の権限）、S-17、A-11 | 自動、手動（A-11） |
| NFR-44 | I-B-04、I-B-05、I-B-11、U-28、U-29、S-07、S-18 | 自動 |
| NFR-45 | S-08、S-10、A-11（Environment のブランチ制限） | 自動、手動（A-11） |
| NFR-50、NFR-51 | I-B-08、S-06（削除処理・保持依存がない: `grep` で `delete from site_daily` 等がない） | 自動 |
| NFR-52 | I-B-03、I-DB-13 | 自動 |
| NFR-60、NFR-61 | A-10、I-B-07 | 手動 + 自動 |
| NFR-70、NFR-71 | A-08 | 手動 |
| NFR-72 | I-B-06、A-09（スキャン・負荷試験の記録がない） | 自動 + 手動 |
| NFR-73 | I-DB-14、A-08 | 自動 + 手動 |
| NFR-80 | E-21、A-06 | 自動 + 手動 |
| NFR-81 | E-13 | 自動 |
| NFR-82 | U-13、A-04（JST 表記） | 自動 + 手動 |
| NFR-90 | U-25、E-18、I-B-04 | 自動 |
| NFR-91 | E-01、E-03、E-06、E-16、S-11 | 自動 |
| NFR-94、NFR-95 | E-05（h1）、E-22（記事単位の前期間比なし、「あなた」なし）、A-04 | 自動 + 手動 |
| NFR-96 | U-14、U-15、E-09、E-10 | 自動 |
| NFR-97 | U-19、E-11、E-12、S-05 | 自動 |
| NFR-98 | U-18、E-07 | 自動 |
| NFR-99 | U-19、E-13、E-14、A-04 | 自動 + 手動 |

受入基準の ID で対応がないもの: M-40 / FR-60（取得不可、基準未定）、M-50（スコープ外）。FR-05 は Q-19 の回答後。

## 10. テストデータ

- `supabase/seed/test/`: 架空の著者 4 人（`author-a`〜`author-d`）、記事 12 本（広告 1 本、公開日は 2026-08-01〜2026-10-30 に分散、1 本は 365 日以上前）、`site_daily` 60 日、`article_daily` 12 本 × 公開後の日数、期間別表は last7 / prev7 / last28 / prev28 / last90 / prev90 / m2026-08〜m2026-10、`site_month_referrer` / `site_month_city` は m2026-08・m2026-09（確定）だけ。分布（`benchmark_curve`）はビューが計算するため直接は入れず、フィクスチャを 2 版にする: 基本版（記事 12 本。母集団 30 本に満たず「まだ比較できません」の経路）と、拡張版（スクリプトで生成した記事 40 本。公開日は 12 か月の窓の内外に分け、`population_window` の切り替えも通す）。性能計測（I-DB-17）には 1,000 本の生成版を使う。
- S-08・S-05 の「0 本」の経路: `author-c` は last28 に公開なし（以前の記事だけ読まれている）。
- 伏せ値のケースを明示的に含める: 区分 1 つだけが 4 で他に T 以上がある（二次伏せが起きる）、区分 1 つだけが 4 で他がすべて 0（候補なし、二次伏せが起きない。M-1）、2 つが 4（二次伏せが起きない）、0 の区分（D-16。0 のまま出る）、曜日 × 時間帯 で 1 セルだけ 1〜4（L-1）、著者の記事 3 本のうち 1 本だけ instagram が伏さる（階層差分。M-2）、`site_period_breakdown` の channel / device_pv / device_sessions（Q-36）。
- `pub_posting_period` に `author_count` がなく、シェア数の表・列がないことはスナップショット（I-DB-16）で固定する。
- 分母の境界: 19 と 20。
- 累積の境界: 公開 2 日目の記事（まだ比較できません）、7 日目、29 日目、30 日目。
- 本番のデータ（著者名、タイトル、数値）をフィクスチャに写さない。
- `supabase/seed` にロールのパスワードを置かない（W-4、I-DB-18 (5)）。

## 11. 未確定

- Preview（Vercel）のビルドが読む Supabase（本番 anon か、ステージングプロジェクトか）。devops-engineer の決定事項（docs/operations/）。本計画は Preview に対しては構造だけを検査する前提。
- E-17 のサイズの上限値は、構築 3 の実測（2026-11-06）で、未圧縮から gzip 後の値に見直した（04 §6）。本番のデータでもう一度測る。
- CSP の `script-src`（ADR 0008「結果」）が確定したら E-01 と S-11 の期待値を更新する。
- FR-05（CSV）、FR-61（シェア）を初回に含めるかで、U / E の項目を追加する。
- Q-36 は確定（2026-11-03）。I-DB-07 の対象（`pub_site_period_breakdown` の channel / device_pv / device_sessions）と U-22（G19、G20）に反映済み。E-05 の S-01 の期待値は 05 §3 の確定した構成に従う。
- 複数の Python 版や OS での `requirements.txt` の扱い（ADR 0004）、pooler の TLS と `executemany`（ADR 0009）は実装時と A-11 で確認する。
- 中継の未確認の事項（実環境での `redirect: "manual"` の 3xx の見え方、Next.js なしの構成でのハンドラの動作、hnd1 の出口 IP）は ADR 0011 の未確認の事項と A-11 で確かめる。
- U-30 の期待値、I-B-11 (h) と S-10 の Dependabot の検査は、ADR 0009 の V-1、V-6 の確認結果で調整する。Dependabot が pip-compile のハッシュを再生成するかは初回の PR で確かめる（自動化しない）。
- 「Standard Protection」（06 §2.1、M-6）が Hobby で設定できるかの確認結果により、Preview スモーク（E-01〜E-05）の実行方法（Vercel Authentication のバイパストークンの要否）を決める。
- 構築 3 の残り（2026-11-06）:
  - E-20 の文言: 要件（04_functional.md、06_acceptance.md）は「公開後 30 日で集計します」、05 §5 と実装は「公開から 30 日たつと出ます」。本書は 05 に合わせた。要件側を合わせるかは requirements-analyst が判断する（E-20 の該当の検査は fixme）。
  - E-10: 前の期間の値がちょうど 20 の場面がフィクスチャにない（fixme）。フィクスチャを足すか、単体（U-14）で足りるとするかを決める。
  - E-17: LCP は未実施（Lighthouse を入れていない）。入れるか、受入の手動（§8）で測るかを決める。
  - E-21: WebKit だけ期間の select で `style-src-attr` の違反 1 件（fixme）。原因の切り分けは未了。
  - Preview URL のスモーク（E-01〜E-05）はデプロイ工程で行う。
