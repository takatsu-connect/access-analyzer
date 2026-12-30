# access-analyzer — 高津コネクト アクセス解析 BI

## プロジェクト概要
WordPress で運営する「高津コネクト」(https://takatsu-connect.com/) のアクセス数などを可視化する Web の BI サービスを作る。
工程は 要件定義 → 設計 → 構築 → デプロイ の順に進め、各工程の成果物は docs/ に Markdown で残す。

## 対象サイトについて分かっていること（2026-11-03 にトップページの HTML から確認）
- WordPress 7.1.4。テーマは Snow Monkey、子テーマ takatsuconnect。
- 計測タグは GA4 の gtag.js（測定 ID: G-79CFGF83VT）。Jetpack Stats、WP Statistics、Matomo、Site Kit はトップページから検出されなかった。
- WP REST API（/wp-json/wp/v2/）は公開されており、記事の ID・日付・URL などのメタデータを取得できる。
- 主なプラグイン: snow-monkey-blocks, snow-monkey-forms, wp-ulike, add-to-any, spotlight-social-photo-feeds, official-facebook-pixel。
- GA4 プロパティへのアクセス権、サーバーログの有無、ホスティング先は未確認。要件定義で確認する。

## 工程とエージェント
エージェント定義は .claude/agents/ にある。

| 工程 | エージェント | 主な成果物 |
| --- | --- | --- |
| 要件定義 | requirements-analyst | docs/requirements/ |
| 設計 | architect | docs/design/（ADR は docs/design/adr/） |
| 構築 | backend-engineer, frontend-engineer, qa-engineer, code-reviewer | apps/batch/（日次バッチ、Python）, apps/web/（BI、TypeScript）, apps/wp-relay/（WordPress 取得の中継、TypeScript。ADR 0011）, supabase/migrations/（ADR 0004 の構成。各 apps 配下に tests を置く） |
| デプロイ | devops-engineer | docs/operations/, .github/workflows/, Dockerfile など |
| 横断 | tech-writer | docs/ 全体, docs/glossary.md, README.md |
| 横断 | security-auditor | docs/security/audits/（監査報告。コードや設定は変更しない） |
| 要件定義・設計 | analytics-advisor | docs/requirements/advice/（指標の適切さと見せ方の助言。要件・設計の文書は編集しない） |
| 設計・構築 | web-designer | docs/design/reviews/（画面の見た目と使い勝手の批評。ローカルの画面を撮って見る。コードと設計書は編集しない） |

## docs/ の構成
```
docs/
  requirements/   要件定義（概要、利用者、指標定義、データソース、機能・非機能要件、受入基準、未確定事項）
  requirements/advice/  analytics-advisor の助言（YYYY-MM-DD-題.md。指標の取捨と見せ方。要件への反映は requirements-analyst が行う）
  design/         設計（構成、技術選定、データモデル、パイプライン、API、画面、セキュリティ、テスト計画、トレース表）
  design/adr/     Architecture Decision Record（NNNN-題名.md）
  design/reviews/ web-designer の画面の批評（YYYY-MM-DD-題.md）
  operations/     環境、デプロイ手順、CI/CD、運用手順、監視、コスト
  security/audits/  セキュリティ監査の報告（YYYY-MM-DD-範囲.md）
  glossary.md     用語集
```

## 書き方の約束
- 文書は日本語で書く。各文書の冒頭に「状態（草案 / レビュー中 / 確定）」と「更新日」を書く。
- 要件には ID（指標 M-01、機能 FR-01、非機能 NFR-01 など）を付け、設計・テストから参照する。振り直さない。
- 未確定のことは推測で埋めず、docs/requirements/open_questions.md に質問として残す。
- 認証情報（GA4 のサービスアカウント鍵、API キーなど）はリポジトリに置かない。.env.example に項目名だけ書く。
- セキュリティの規則は .claude/rules/security.md にある。設計・構築・運用のすべての工程で、全エージェントがこれを守る。外れるときは ADR に理由を書く。
- 本番環境と対象サイト（WordPress）を変更する操作は、依頼者の確認なしに実行しない。

## エージェントに依頼するときの約束
- 外部の事実（API 仕様、料金、制限）は、依頼する側が先に集めて、確認日と出典つきの事実票として渡す。
- 読ませるファイルは行範囲つきで列挙し、10 本以内・合計 15 万文字までを目安にする。
- 依頼に所要時間の上限を書き、終了時に所要時間とツール呼び出し回数を報告させる。
- セキュリティ監査（security-auditor）は、要件・設計の確定前、初回公開前、.github/workflows/ や Supabase の権限や認証に触れる変更のあと、定期点検のときに依頼する。致命的・高の指摘は Issue にして修正してから次の工程へ進む。
- 指標と見せ方の助言（analytics-advisor）は、指標定義の確定前、画面設計（05_screens.md）のとき、指標を足すとき、BI 内の説明文を書くときに依頼する。この BI は誰でも見られ、ライターを競わせず、IT に詳しくない人にも分かることを前提にする。助言の採否は依頼者が決め、反映は requirements-analyst と architect が行う。

## 現在の状況
- 2026-11-03: リポジトリを初期化し、エージェント定義と本ファイルを追加。
- 2026-11-03: 全体構成を決定（GitHub Actions の日次バッチ → Supabase → Vercel の BI。ログインなしで公開。リポジトリは public）。security-auditor と .claude/rules/security.md を追加し、初期監査を実施。GitHub の設定を堅牢化（docs/operations/initial_setup.md）。
- 2026-11-03: 要件定義の草案を docs/requirements/ に作成。analytics-advisor（指標と見せ方の助言。docs/requirements/advice/）を追加し、助言を全採用。security-auditor の要件レビュー 2 回（docs/security/audits/）の指摘を反映し、状態を「レビュー中」に。残りは open_questions.md の依頼者回答（Q-04〜Q-07 ほか）と GA4 の確認スクリプトの結果。公開データの線引き（05 §4.1）に関する判断は設計工程で ADR に書く（D-14）。
- 2026-11-03: GA4 の確認結果と Q-04（noindex）・Q-06（無料枠、Hobby）の回答を反映し、要件を「確定」にした。中・低の未確定事項は仮置きで進める。
- 2026-11-04: 設計を docs/design/ に確定（00〜07、traceability、ADR 0001〜0009。ADR 0005 は保留）。バッチは Python、BI は TypeScript。書き込みは専用ロール `batch_writer` で、TLS は verify-full + 固定した CA。著者の非表示の仕組みは初回対象外。Supabase プロジェクトは作成済み。構築に着手。残り: デプロイ工程で Vercel の Standard Protection、GitHub Environment の可否、WIF の設定、Q-29 のライター確認、D-17（CSP の script-src）。
- 2026-11-05: 構築 1（バッチの純粋モジュール、マイグレーション 0001〜0005、権限の検査）と構築 2（日次バッチ本体。WP と GA4 の取得、集計と伏せ値、書き込み、公開、CLI）を完了。コードレビューと監査（audits/2026-11-05-build1-review.md、build2-review.md）の指摘を反映。差分による逆算は粗い区分について許容（ADR 0003 判断 7）。テストは単体、結合 DB、結合バッチ（偽の GA4 と WP、ローカルの Supabase）。ローカルでの実行方法は 07 §2。本物の WordPress、GA4、本番の Supabase には未接続で、マイグレーションも本番には未適用（実機の確認はデプロイ工程の A-11）。次は構築 3（BI、apps/web）。
- 2026-11-06: 構築 3（BI、apps/web）の全画面（S-01〜S-08）を実装。E2E（Playwright。E-01〜E-22）、ビルド出力と応答ヘッダの検査、コードレビュー、監査（audits/2026-11-05-build3-review.md）、文言の助言（advice/2026-11-05-build3-screens-text.md）の指摘を反映。CSP は ADR 0010 の案 A（`script-src 'unsafe-inline'`）で、lint の歯止めと E2E で補う（2026-11-07 に確定。BI は Vercel の既定のドメインで公開し、Vercel の計測機能は本番で使わない）。マイグレーションは本番に未適用（2026-11-07 に依頼者が確認）。apps/web の動かし方と決まりは apps/web/README.md。
- 2026-11-07: 依頼者の確認がすべてそろった（マイグレーションは本番に未適用、公開は Vercel の既定のドメイン、助言 build3-screens-text と pre-measurement-posts を全採用、ADR 0010 確定）。web-designer エージェントを追加し、全画面のデザインレビュー（docs/design/reviews/）を反映。Chrome の拡張機能で画面を確認。構築 3 を完了。次はデプロイ工程（ワークフロー、本番へのマイグレーションの適用、Vercel、A-11 の実機確認）。
- 2026-11-09: デプロイ工程の途中。deploy.md の手順 1〜8 まで完了（本番のマイグレーション、batch_writer のパスワード、Vercel の環境変数、Deploy Hook）。backfill は XServer の国外 API 禁止で失敗したので、国外制限を保ったまま Vercel の東京リージョンの中継 apps/wp-relay を経由する設計にした（ADR 0011、レビュー中）。実装、レビュー、監査、手順書は main にあり、中継の本番デプロイと backfill は依頼者の確認待ちで、BI は未公開。DAILY_ENABLED は false。続きは beads の進行中の Issue から。
- 2026-11-09（続き）: 中継を本番にデプロイし、backfill が成功（227 記事）。DAILY_ENABLED は true。同日、初回公開前の総点検（audits/2026-11-09-pre-launch.md、致命的・高 0）のあと、BI を https://takatsu-connect-analyzer.vercel.app/ で公開した。著者 slug は依頼者が Edit Author Slug で変更済み。CI は main の必須チェックにしない（ADR 0010 判断 7）。残りは A-11 の一部（main 以外から接続文字列を取れないことの実機確認、権限の検査 SQL）と総点検の中・低。
- 2026-11-10: ヘッダの題名の行を基調色の帯にした（docs/design/reviews/2026-11-10-header.md）。サービスの名前を「高津コネクト 読まれ方ノート」に確定（Q-23）。画面の名前は `site.title` の 1 か所で決まる。本番への反映は未確認。残りの作業は beads にある。
- 2026-11-10（続き）: トップページの title をサイト名だけに修正。S-01 のヒートマップを月曜始まりにし、曜日ごと・時間帯ごとの平均を足した（伏せる前の値から作る合計を `site_period_breakdown` の軸 dow / hour に格納、マイグレーション 0006 は本番に適用済み、ADR 0003 判断 8）。サイトアイコン（親サイトの 3 色）をタブ・ヘッダ・フッタに、フッタに Small Piece へのリンク（ADR 0012）を置いた。README にサービス情報を書き、変わるたびに更新する決まり（.claude/rules/service-readme.md）を置いた。すべて本番で確認済み。
- 2026-11-10（続き）: 記事とイベント記事を分けた（依頼者の決定。FR-26）。親カテゴリ「記事」（10）と「イベント」（9）で記事の種類を決め（判定は apps/web/src/lib/derive/sections.ts と 0007 の SQL）、両方に属する記事は両方のタブに出す。「イベント記事」タブ（/events/*、S-10a〜S-10e）を追加。「多くの記事はこの範囲」は同じ種類どうしで比べ（マイグレーション 0007 は本番に適用済み）、両方に属する記事は記事と比べる。全体とライターの画面は種類を分けない。月ごと × カテゴリの子カテゴリは親ごとにまとめ、親の並びは 記事 / イベント / マップ / 広告 に固定。PR #4 で main に merge。
- 2026-11-10（続き）: BI 自身の閲覧を GA4 で計測し始めた（依頼者の依頼。FR-77、ADR 0013）。BI 用のプロパティ「高津コネクト 読まれ方ノート」（測定 ID G-XQCE22FZ2R）。Vercel の Production にだけ `BI_GA4_MEASUREMENT_ID` を置き、空なら計測も CSP の追加もしない。GTM は使わない。送るのはパスまで（クエリ、検索語なし）。GA4 側の拡張計測は「履歴イベントに基づくページの変更」と「サイト内検索」をオフにした。本番の HTML と CSP は確認済み。この Chrome では GA の送信が出ないため、リアルタイムに届くかは依頼者の端末で確認する。
- 2026-11-28: 初回公開前の総点検（2026-11-09）の中・低を反映（PR #16）。本番ビルドの `check:build` は `apps/web/vercel.json`、Supabase CLI は `tools/supabase-cli` のロックファイルで固定し、`npx supabase@<版>` は使わない（呼び方は deploy.md 手順 3）。lint の規則を 2 つ足した（`local/no-dynamic-tag`、`local/internal-link-href`）。Environment `production` の管理者バイパスを切った。S-01 の狭い画面のヒートマップの見出しを 2 行にした（PR #17）。権限の検査 SQL を、実行する役割に左右されない形に書き換えた（PR #18、audits/2026-11-24-privilege-checks-review.md）。同日、本番で検査 2 本を読み取り専用で流して 0 行を確かめ、マイグレーション 0008（検査だけ）を本番に適用した（A-11 の権限の検査 SQL は完了）。
- 2026-11-29: 定期実行が GitHub の遅れで翌未明に動くことを受け入れ、基準日を「GA4 のデータが揃っている、いちばん新しい日」にした（PR #26）。鮮度の要件 NFR-02 は基準日の翌々日 7:00 までの反映に改めた（Q-13 の改訂）。`pub_meta.is_stale` を同じ時刻で判定するマイグレーション 0009 を本番に適用した。A-11 の W-3（main 以外のブランチから接続文字列を取れない）を実機で確かめ、A-11 はすべて完了した。
- 2026-11-30: ADR 0011（WordPress 取得の中継）を確定にした。Vercel の画面で確かめる事項は運用の確認事項として残す。
- 2026-12-30: GitHub Actions の消費を減らした（依頼者の依頼。ADR 0014、監査 audits/2026-12-30-actions-usage-reduction.md）。apps/web と apps/wp-relay の依存の脆弱性を解消。Dependabot は月 1 回、対象ごとに minor・patch と major の 2 本にまとめる。CI は `ci.yml`（軽い検査を 1 ジョブ `checks` に。依存の監査はコードを動かす前）と `integration.yml`（結合と E2E。関係するパスの変更だけで動き、PR の merge コミットでは動かない）に分けた。`integration.yml` が成功していない PR は merge しない。日次バッチの 18:00 の保険の実行をやめた（FR-70、Q-13 を改訂）。
- 2026-12-30（続き）: BI の Vercel のプレビューをやめた（依頼者の決定。使っていなかったうえ、beads の同期が作る `__dolt_remote_info__` ブランチでビルドが失敗し通知が来たため）。Ignored Build Step を「Only build production」にした（06 §2.4、deploy.md 手順 6 の 5）。
