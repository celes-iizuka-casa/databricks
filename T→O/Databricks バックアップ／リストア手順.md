# Databricks バックアップ／リストア手順

| 項目 | 内容 |
|---|---|
| 対象 | Deltaテーブルの更新・削除、Unity Catalogテーブル／VolumeのDROP、外部S3オブジェクトの削除・上書き |
| 利用者 | Databricks基盤、AWS、運用、結合テストの担当者 |
| 前提 | テスト環境またはテスト専用のcatalog、schema、table、Volume、S3 prefixを使用する。本番・共有データで削除試験をしない。 |
| 更新日 | 2026年11月26日。DatabricksおよびAWSの公式仕様を再確認して更新。 |
| 品質判定 | PASS。独立レビュー済み。実環境での復旧試験は未実施。 |

## 1. 先に決めること

| 確認項目 | 確認する値 | 確認場所・操作 | 実施可否の判断 |
|---|---|---|---|
| 復旧対象 | fully qualified name、環境、データ所有者、下流ジョブ、復旧目標時点 | 対象台帳、ジョブ一覧、Catalog Explorer | 対象と責任者が一意でなければ開始しない。 |
| テーブルの管理方式・形式 | Unity Catalog / Hive metastore、Delta / Iceberg、Managed / External | Catalog Explorerで対象tableを開く。SQL Editorでは `SHOW CREATE TABLE <catalog>.<schema>.<table>` と `DESCRIBE DETAIL <catalog>.<schema>.<table>` を実行する。 | `RESTORE TABLE` はDeltaテーブル用。Unity Catalog外のtableに`UNDROP TABLE`を前提にしない。 |
| Time Travelの有効範囲 | 復旧候補version、`delta.logRetentionDuration`、`delta.deletedFileRetentionDuration`、`VACUUM`実行有無 | Catalog Explorerの対象tableで **History** タブを開き、候補versionと変更時刻を確認する。SQL Editorで `DESCRIBE HISTORY <table>` を実行する。 | 復旧候補のtransaction logとdata fileが残っていなければ`RESTORE`しない。 |
| DROP復旧の期限 | catalog / schemaの `Recovery Period Hours`、DROP時刻 | SQL Editorで `DESCRIBE CATALOG EXTENDED <catalog>` と `DESCRIBE SCHEMA EXTENDED <catalog>.<schema>` を実行する。 | schema設定がcatalog設定より優先する。0時間または保持期限切れなら`UNDROP TABLE`は使えない。 |
| Volumeの復旧要件 | Unity Catalog、Databricks Runtime 19以上、volume ID、回復可能状態 | SQL Editorで `SHOW VOLUMES DROPPED IN <catalog>.<schema>` を実行する。削除時刻が監査上必要なら、監査ログなど別の正本から確認する。 | 一覧に表示されるのは回復可能なVolumeだけである。対象が表示されなければ`UNDROP VOLUME`を実行しない。 |
| 外部S3復旧の可否 | bucket、key、version ID、delete marker、Versioning、noncurrent versionのライフサイクル | AWS Consoleの **S3 > Buckets > 対象bucket > Objects > Versions** で確認する。 | Versioningが無効、または対象versionが恒久削除済みならS3から復旧できない。 |
| 実行者の権限 | 下表「2. 役割と必要権限」の要件 | Catalog Explorerの権限画面、SQL Editorの `SHOW GRANTS`、AWS IAM policyを確認する。 | 必要権限を確認できない場合は、広い権限を付与せず、権限管理者へ申請する。 |

## 2. 役割と必要権限

| 作業 | 実行者の役割 | Databricks / Unity Catalogで必要な権限 | AWSで必要な権限 | 実行画面・期待結果 |
|---|---|---|---|---|
| Deltaテーブルの履歴確認 | テーブル運用担当 | SQL Editorを使うための対象SQL Warehouseに対する `CAN USE`。対象catalogの `USE CATALOG`、schemaの `USE SCHEMA`、tableの確認に必要なread権限を持つ。 | なし | **Catalog > 対象table > History** で履歴を閲覧できる。SQL Editorで `DESCRIBE HISTORY` の結果にversion、timestamp、operation、userが表示される。 |
| Deltaテーブルの`RESTORE` | テーブル所有者または復旧実行担当 | tableの `MODIFY`、親catalogの `USE CATALOG`、親schemaの `USE SCHEMA`、SQL Warehouseの `CAN USE`。 | なし | SQL Editorで`RESTORE TABLE`を実行でき、結果にfile数・サイズのrestore metricsが1行返る。 |
| Unity Catalog tableの`UNDROP` | table復旧担当 | 次のいずれか。① relation ownerかつ `CREATE TABLE`、`USE SCHEMA`、`USE CATALOG`、② schema ownerかつ `USE CATALOG`、③ catalog / metastore owner、④ tableの `MANAGE` と `CREATE TABLE`、`USE SCHEMA`、`USE CATALOG`。External tableは、対象external locationまたはstorage credentialで `CREATE EXTERNAL TABLE` も必要。 | 外部data fileを別途戻す場合だけ、S3復旧権限が必要。 | SQL Editorで`UNDROP TABLE`が成功し、対象tableがCatalog Explorerに再表示される。 |
| Unity Catalog Volumeの`UNDROP` | Volume復旧担当 | 次のいずれか。① volume ownerまたはvolumeの `MANAGE` と `CREATE VOLUME`、`USE SCHEMA`、`USE CATALOG`、② schema ownerまたはschemaの `MANAGE` と `USE CATALOG`、③ catalog ownerまたはcatalogの `MANAGE`、④ metastore owner。External Volumeは `CREATE EXTERNAL VOLUME` も必要。 | 外部fileを別途戻す場合だけ、S3復旧権限が必要。 | SQL Editorで`UNDROP VOLUME WITH ID`が成功し、`/Volumes/...` の読込みができる。 |
| external locationの権限確認・付与 | external location owner、`MANAGE`保有者、またはmetastore admin | 確認にはexternal locationの owner、`MANAGE`、`READ METADATA` のいずれか。付与には `MANAGE`、またはmetastoreとstorage credentialへの `CREATE EXTERNAL LOCATION`。 | storage credentialが引き受けるIAM roleの読み書き権限を確認する。read-only検証は`READ FILES`のみ。Databricks経由で書込む場合だけ、`READ FILES`と`WRITE FILES`を併せて付与する。 |
| 外部S3オブジェクトの復旧 | AWS復旧担当 | Databricksから検証する場合は対象external locationの `READ FILES`。Databricks経由で書込みを行う場合は `READ FILES` と `WRITE FILES`。 | 対象bucketの `s3:ListBucketVersions`、対象keyの `s3:GetObjectVersion`、delete marker削除時の `s3:DeleteObjectVersion`、copy時の `s3:PutObject`。SSE-KMS利用時はKMS key policyも確認する。 | AWS Consoleで対象versionを確認・復旧できる。復旧後にDatabricksから対象pathをreadできる。 |

## 3. 共通の画面操作

| 目的 | 画面操作 | 実施内容 | 期待する結果 |
|---|---|---|---|
| table履歴の確認 | Databricksの左メニューで **Catalog** を開き、catalog、schema、tableの順に選択し、**History** タブを開く。 | 復旧候補のversion、変更時刻、operation、変更者を確認し、テスト記録に転記する。 | 復旧対象とするversionが一意に決まる。 |
| SQLの実行 | 左メニューで **SQL Editor** を開く。画面上部のcompute選択で使用可能なSQL Warehouseを指定し、SQLを入力して **Run** を押す。 | 参照SQLと変更SQLを同じ画面に混在させない。事前確認、復旧、復旧後確認を別queryとして保存する。 | 実行SQL、実行時刻、実行者、結果を後から追跡できる。 |
| external locationの確認 | **Catalog > Connect > External Locations > 対象location** を開き、**Permissions** を選択する。 | storage URL、workspace binding、対象principalの権限を確認する。read-only検証は`READ FILES`、Databricks経由で書込む場合だけ`READ FILES`と`WRITE FILES`を確認する。 | 復旧するworkspaceと実行者に必要な最小権限がある。 |
| S3のversion確認 | AWS Consoleで **S3 > Buckets > 対象bucket > Objects** を開き、**Versions** を表示する。 | keyごとのversion ID、delete marker、ETag、サイズ、最終更新時刻を確認する。 | 目的の復旧versionと、削除してよいdelete markerを区別できる。 |

## 3A. 実施順

### 共通準備

| Step | 操作 | 実施場所 | 期待する結果 | 停止条件 |
|---:|---|---|---|---|
| 01 | チケットへ対象、事故内容、実施者、承認者、実施予定時刻を記入する。 | テスト仕様書またはチケット | 対象が`catalog.schema.object`またはS3 bucket / keyまで一意になる。 | 本番・共有データが対象、または承認者が不明。 |
| 02 | 下流job、stream、BI更新を一覧化し、停止またはテスト環境へ切り替える。 | Jobs & Pipelines、BI設定 | 復旧中に書込み・再取込が起きない。 | 停止対象または停止責任者が不明。 |
| 03 | **SQL Editor**を開き、画面上部でSQL Warehouseを選ぶ。 | Databricks左メニュー > SQL Editor | queryを実行できる。 | Warehouseが表示されない、または`CAN USE`がない。 |
| 04 | 実行者の`MODIFY`、`CREATE TABLE`、`CREATE VOLUME`、`MANAGE`、external location権限を確認する。 | SQL Editorの`SHOW GRANTS`、Catalog > Connect > External Locations > Permissions | 選択した復旧方式の最小権限を満たす。 | 権限不足。広い権限を一時付与しない。 |
| 05 | 対象を分類する。 | `SHOW CREATE TABLE`、`DESCRIBE DETAIL`、Catalog Explorer、AWS S3 Versions | A: Delta更新・削除、B: UC tableのDROP、C: UC VolumeのDROP、D: 外部S3 objectのいずれかに決まる。 | table形式、Managed / External、削除対象が未確定。 |
| 06 | 復旧前の比較値を取得する。 | SQL Editor / AWS Console | tableは件数・主キー・代表値・hash、S3はversion ID・ETag・サイズ、Volumeはfile一覧を記録する。 | 比較値がない。 |
| 07 | 復旧後の確認queryを別tabへ保存する。 | SQL Editor | 同一queryで復旧前後を比較できる。 | 復旧成功の判定方法が未定。 |

### A: Deltaテーブルの更新・削除

| Step | 操作 | 実施場所 | 期待する結果 | 停止条件 |
|---:|---|---|---|---|
| 08 | 対象tableを開き、**History**タブで変更直前のversionを確認する。 | Catalog > catalog > schema > table > History | version、timestamp、operation、userを記録できる。 | 復旧候補versionを一意に選べない。 |
| 09 | `DESCRIBE HISTORY <table>` と `SELECT ... VERSION AS OF <version>` を実行する。 | SQL Editor | 候補versionの件数、主キー、代表値、hashが期待値と一致する。 | 候補値が期待と異なる。別versionを確認する。 |
| 10 | 行単位の事故なら、旧versionをソースに対象行だけを`MERGE` / `INSERT`する。 | SQL Editor | 正しい後続更新を残したまま対象行を戻せる。 | 主キー重複または全table復元の影響未承認。 |
| 11 | table全体を戻す承認後、`RESTORE TABLE <table> TO VERSION AS OF <version>`を実行する。 | SQL Editor > Run | `table_size_after_restore`、`num_of_files_after_restore`、`num_removed_files`、`num_restored_files`が表示される。 | SQL error、必要file欠落、意図しないmetrics。 |
| 12 | `DESCRIBE HISTORY`とStep 07の確認queryを再実行する。 | SQL Editor | 新しい`RESTORE` versionが残り、基準値と一致する。 | 差異がある。下流を再開しない。 |
| 13 | 対象jobだけを再実行して、重複、checkpoint、watermarkを確認する。 | Jobs & Pipelines | 二重登録・欠損がない。 | 重複または欠損がある。 |

### B: Unity Catalog tableのDROP

| Step | 操作 | 実施場所 | 期待する結果 | 停止条件 |
|---:|---|---|---|---|
| 14 | `DESCRIBE CATALOG EXTENDED`と`DESCRIBE SCHEMA EXTENDED`で`Recovery Period Hours`を確認する。 | SQL Editor | `UNDROP`が可能な期間である。 | 0時間または保持期限切れ。 |
| 15 | 親catalog・schemaと同名live tableを確認する。 | Catalog Explorer | 親が存在し、同名競合がない。 | parent不在、または競合tableの扱いが未決。 |
| 16 | `SHOW TABLES DROPPED IN <catalog>.<schema>`でtable IDを確認する。 | SQL Editor | 復旧する世代がtable IDで一意になる。 | 対象が一覧にない。 |
| 17 | `UNDROP TABLE <table>`または`UNDROP TABLE WITH ID '<table-id>'`を実行する。 | SQL Editor > Run | `OK`が返り、Catalog Explorerにtableが再表示される。 | SQL error、同名競合。 |
| 18 | owner、privileges、properties、件数、代表データ、制約を確認する。 | Catalog Explorer / SQL Editor | 想定したtableが読める。制約差異を記録し、必要なら再作成する。 | data fileまたは必要な制約が欠落している。 |

### C: Unity Catalog VolumeのDROP

| Step | 操作 | 実施場所 | 期待する結果 | 停止条件 |
|---:|---|---|---|---|
| 19 | `SHOW VOLUMES DROPPED IN <catalog>.<schema>`でvolume IDとownerを確認する。 | SQL Editor | 回復可能なVolumeが一覧に表示される。 | 対象が一覧にない。`UNDROP VOLUME`を実行しない。 |
| 20 | Unity Catalog、Runtime 19以上、親catalog・schema、同名Volumeの有無を確認する。 | Catalog Explorer / SQL Editor | 実行条件が揃う。 | 条件不足または同名競合。 |
| 21 | `UNDROP VOLUME WITH ID '<volume-id>'`を実行する。 | SQL Editor > Run | `OK`が返る。Managed Volumeではfileも復旧対象となる。 | SQL error。別経路へ切り替える。 |
| 22 | `/Volumes/<catalog>/<schema>/<volume>/<path>`でfile一覧と読込みを確認する。 | Catalog Explorer / SQL Editor | 想定fileを読める。 | Managed VolumeをS3 URIで直接操作しようとしている。 |

### D: 外部S3オブジェクト

| Step | 操作 | 実施場所 | 期待する結果 | 停止条件 |
|---:|---|---|---|---|
| 23 | **S3 > Buckets > 対象bucket > Objects > Versions**でkey、version ID、delete marker、ETagを確認する。 | AWS Console | old versionとdelete markerを区別できる。 | Versioning無効、またはold versionが恒久削除済み。 |
| 24 | 最新versionがdelete markerなら、そのdelete markerだけを削除する。更新前の内容へ戻すならold versionを同一keyへcopyする。 | AWS Consoleまたは承認済みCLI / SDK | 目的のversionがcurrentになり、復旧操作もversionとして残る。 | 実データの過去versionを恒久削除しようとしている。 |
| 25 | ETag・サイズを確認し、Databricksから対象pathをreadする。 | AWS Console / SQL Editor | S3 objectとDatabricks読込み結果が基準値と一致する。 | IAM、KMS、bucket policy、external location権限の不足。 |

### 完了処理

| Step | 操作 | 実施場所 | 期待する結果 |
|---:|---|---|---|
| 26 | 件数、主キー重複、NULL率、参照整合性、代表値、file数・サイズ・hashを比較する。 | SQL Editor / AWS Console | 復旧前の基準値と一致する。 |
| 27 | 利用者またはサービスプリンシパルで必要操作を行い、過剰権限がないことを確認する。 | Databricks | 必要操作だけが可能である。 |
| 28 | 実行SQL、S3 version ID、結果、実施者、承認者、時刻をチケットへ保存する。 | テスト仕様書またはチケット | 第三者が操作と判断を追跡できる。 |
| 29 | 承認者へ結果と残課題を報告し、承認後に定常job / pipeline / BI更新を再開する。 | チケット、Jobs & Pipelines | 承認記録を残して通常運転に戻る。 |

## 4. Deltaテーブルの更新・削除を戻す（BR-01）

| 手順 | 画面・SQL | 実施内容 | 期待する結果・停止条件 |
|---:|---|---|---|
| 1 | Catalog Explorerの **History** タブ / SQL Editor | `DESCRIBE HISTORY <catalog>.<schema>.<table>` を実行し、変更直前のversionを特定する。version、timestamp、operation、userを記録する。 | 候補versionが一意に決まる。timestamp指定よりversion指定を優先する。 |
| 2 | SQL Editor | `SELECT count(*) FROM <table> VERSION AS OF <version>`、主キー件数、代表レコード、必要に応じたハッシュを取得する。 | 復旧候補が期待どおりの状態であることを確認する。異なる場合は次のversionを確認し、復旧しない。 |
| 3 | SQL Editor | 行単位の誤更新・誤削除の場合は、旧versionをソースにした`MERGE`または`INSERT`で対象行だけを戻す。 | 正しい後続更新を失わず、対象行だけが戻る。主キー重複が発生したら停止する。 |
| 4 | SQL Editor | テーブル全体を戻す承認がある場合だけ、`RESTORE TABLE <catalog>.<schema>.<table> TO VERSION AS OF <version>` を実行する。 | resultに `table_size_after_restore`、`num_of_files_after_restore`、`num_removed_files`、`num_restored_files` が返る。エラーまたは0件想定外なら下流を再開しない。 |
| 5 | SQL Editor / Job画面 | `DESCRIBE HISTORY`を再実行し、新しいversionに`RESTORE`が記録されたことを確認する。件数・主キー・代表値を比較し、限定した下流ジョブを再実行する。 | データ整合性が復旧前の基準値と一致する。Structured Streamingの重複、checkpoint、watermarkを確認するまで定常実行へ戻さない。 |
| 停止条件 | SQL Editor | `VACUUM`済み、保持期間外、必要data file欠落の場合、`spark.sql.files.ignoreMissingFiles=true` による部分復元を成功扱いにしない。 | deep clone、エクスポート、ソース再取込など、承認済みの別経路へ切り替える。 |

## 5. Unity CatalogテーブルをDROP後に復旧する（BR-03）

| 手順 | 画面・SQL | 実施内容 | 期待する結果・停止条件 |
|---:|---|---|---|
| 1 | SQL Editor | `DESCRIBE CATALOG EXTENDED <catalog>`、`DESCRIBE SCHEMA EXTENDED <catalog>.<schema>` を実行し、`Recovery Period Hours` を確認する。 | 0時間または期限切れなら`UNDROP`を実行しない。 |
| 2 | SQL Editor | 親catalog・schemaが存在することを確認する。同名のlive tableがあれば、影響を確認してrenameするかテストを中止する。 | 対象table名の競合がない。 |
| 3 | SQL Editor | `SHOW TABLES DROPPED IN <catalog>.<schema>` を実行し、table ID、table type、deleted at、ownerを記録する。 | 同名の削除tableが複数ある場合でも、復旧する世代をtable IDで特定できる。 |
| 4 | SQL Editor | 対象が一意なら `UNDROP TABLE <catalog>.<schema>.<table>`、特定世代なら `UNDROP TABLE WITH ID '<table-id>'` を実行する。 | `OK`が返り、対象tableがCatalog Explorerに表示される。 |
| 5 | Catalog Explorer / SQL Editor | owner、privileges、column specification、properties、行数、代表データ、下流読込みを確認する。 | 期待したtable定義とデータが利用できる。primary key / foreign key制約は復元されないため、事前記録と差分があれば`ALTER TABLE ADD CONSTRAINT`で再作成する。 |
| 6 | AWS Console（External tableのみ） | 外部S3のfileが残っているかを確認する。消えている場合は「7. 外部S3オブジェクトを復旧する」を実施する。 | CatalogメタデータとS3 data fileの両方が揃う。 |
| 停止条件 | - | Legacy Hive metastoreのmanaged table、Unity Catalog外のtemporary table、復旧保持期間外。 | `UNDROP`を試行しない。deep clone、エクスポート、または信頼できるソースからの再構築へ切り替える。 |

## 6. Unity Catalog VolumeをDROP後に復旧する（BR-03）

| 手順 | 画面・SQL | 実施内容 | 期待する結果・停止条件 |
|---:|---|---|---|
| 1 | SQL Editor | `SHOW VOLUMES DROPPED IN <catalog>.<schema>` を実行し、volume ID、volume name、ownerを確認する。削除時刻が監査上必要なら、監査ログなど別の正本から取得する。 | `SHOW VOLUMES DROPPED` は復旧可能なVolumeだけを返す。対象が表示されなければ`UNDROP`を実行しない。 |
| 2 | SQL Editor | Unity Catalogであり、実行ランタイムが19以上であることを確認する。 | 一覧に表示されない、または実行要件を満たさない場合は、コピー、外部バックアップ、再取得元の復旧経路へ切り替える。 |
| 3 | SQL Editor | 親catalog・schemaが存在すること、同名のlive volumeが存在しないことを確認する。 | 同名Volumeがある場合は影響を確認してrenameするか、テストを中止する。 |
| 4 | SQL Editor | `UNDROP VOLUME WITH ID '<volume-id>'` を実行する。 | `OK`が返る。Managed Volumeではfilesも復旧対象となる。 |
| 5 | Catalog Explorer / SQL Editor | `/Volumes/<catalog>/<schema>/<volume>/<path>` を使い、file一覧、件数、サイズ、ハッシュ、読込み、後続取込を確認する。 | Managed Volumeではcloud URI（`s3://...`）で直接操作しない。External Volumeでfileがない場合はS3復旧を別途行う。 |
| 停止条件 | - | Volume内の個別fileだけをS3 Versioningで戻そうとしている。 | Managed Volumeの個別fileは、削除前コピー、外部アーカイブ、再取得元のいずれかで復旧する。 |

## 7. 外部S3オブジェクトを復旧する（BR-02）

| 手順 | 画面・操作 | 実施内容 | 期待する結果・停止条件 |
|---:|---|---|---|
| 1 | AWS Console: **S3 > Buckets > 対象bucket > Objects > Versions** | 対象keyのversion ID、delete marker、ETag、サイズ、更新時刻を記録する。 | 復旧対象のold versionと、削除できるdelete markerを区別できる。 |
| 2 | AWS Console | bucketのVersioningが有効であり、noncurrent versionのライフサイクル期限を過ぎていないことを確認する。 | Versioning無効またはversion恒久削除済みなら、S3からは復旧できない。 |
| 3 | AWS Console | 最新versionがdelete markerなら、対象delete markerだけを選択して削除する。 | 直前の実データversionがcurrentになる。過去の実データversionを削除しない。 |
| 4 | AWS Consoleまたは承認済みのAWS CLI / SDK | 更新前の内容へ戻す場合は、採用するold versionを同一keyへcopyし、新しいcurrent versionを作る。 | 復旧操作自体が新しいversionとして残り、追跡可能になる。 |
| 5 | AWS Console / Databricks SQL Editor | version指定の確認でETag・サイズを確認し、Databricksから対象pathをreadする。必要に応じてAuto Loaderの再実行範囲を確認する。 | S3 objectの内容と、Databricksからの読込み結果が期待値と一致する。 |
| 停止条件 | - | 必要なIAM、KMS key policy、bucket policy、external location権限のいずれかが不足している。 | 権限を一時的に広げない。対象bucket・keyに限定した最小権限を、AWS / Security担当の承認後に付与する。 |

## 8. 復旧後の確認と完了条件（BR-04）

| 確認項目 | 確認方法 | 完了条件 | 証跡 |
|---|---|---|---|
| データ整合性 | 復旧前後の件数、主キー重複、NULL率、参照整合性、代表レコード、file数・サイズ・ハッシュを比較する。 | 復旧前に定めた期待値と一致する。差異は原因・業務影響・対応者が記録されている。 | SQL結果、比較表 |
| 下流処理 | 対象ジョブを限定して再実行し、ストリームの重複、checkpoint、watermark、出力先の冪等性を確認する。 | 二重登録、欠損、予期しない再取込がない。 | Job run、ログ |
| 権限・利用可否 | 実際の利用者またはサービスプリンシパルで、table / Volume / external locationへの必要操作を試す。 | 利用者が必要な読込み・処理を行え、不要な更新権限を持たない。 | 実施記録、grants |
| 復旧証跡 | `DESCRIBE HISTORY`、`SHOW TABLES DROPPED`、`SHOW VOLUMES DROPPED`、実行SQL、S3 version ID、実施者、承認者、実施時刻を保存する。 | 操作・判断・結果を第三者が追跡できる。 | テスト証跡、チケット |
| 通常運転への復帰 | データ品質と後続利用の確認を終え、責任者が定常スケジュール再開を承認する。 | 承認前に下流の定常実行を再開しない。 | 承認記録 |

## 9. 実施禁止事項

| 禁止事項 | 理由 |
|---|---|
| `VACUUM`後や保持期間・旧file未確認のまま、Time Travel / `RESTORE`で戻せると判断する。 | 旧versionを構成するfileが失われている可能性がある。 |
| DROP後に同名tableを再作成し、元tableを無条件に`UNDROP`する。 | 復旧対象と現行tableが衝突し、意図しない置換や影響につながる。 |
| Managed VolumeをS3 URIで直接操作・復元する。 | Managed Volumeはcloud URI経由の直接アクセスを許可しない。 |
| S3で実データの過去versionを恒久削除する。 | 特定versionの恒久削除は取り消せない。 |
| `RESTORE`後、下流ストリームの重複を確認せず通常運転へ戻す。 | `RESTORE`はdata-changing operationであり、下流が再度データを処理する可能性がある。 |
| 本番または共有データで、承認・停止計画・復旧失敗時の判断なしにDROP試験を行う。 | テストが実障害となり、復旧不能や利用停止を招く。 |

## 10. 公式根拠

| 対象 | 参照先 | この手順で確認した点 |
|---|---|---|
| SQL Editor | [Databricks SQL editor](https://docs.databricks.com/aws/en/sql/user/sql-editor/)、[Write queries](https://docs.databricks.com/aws/en/sql/user/sql-editor/write-queries) | SQL Editorの開き方、SQL Warehouseの選択、query実行に必要な`CAN USE` |
| Time Travel / RESTORE | [Work with table history](https://docs.databricks.com/aws/en/tables/history)、[RESTORE](https://docs.databricks.com/aws/en/sql/language-manual/delta-restore) | Historyタブ、保持要件、`MODIFY`、restore metrics、下流ストリーム重複、SQL構文 |
| tableのDROP復旧 | [UNDROP](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-undrop-table)、[SHOW TABLES DROPPED](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-aux-show-tables-dropped) | `UNDROP TABLE`の実行条件、権限、table ID、同名競合、制約非復元 |
| Volume復旧 | [Object storage lifecycle in Unity Catalog](https://docs.databricks.com/aws/en/data-governance/unity-catalog/object-storage-lifecycle)、[UNDROP VOLUME](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-undrop-volume)、[SHOW VOLUMES DROPPED](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-aux-show-volumes-dropped) | 7日間の復旧期限、Runtime 19・Unity Catalog条件、volume ID、権限 |
| external location | [Manage external locations](https://docs.databricks.com/aws/en/connect/unity-catalog/cloud-storage/manage-external-locations)、[Unity Catalog privileges reference](https://docs.databricks.com/aws/en/data-governance/unity-catalog/access-control/privileges-reference) | Catalog Explorerでの権限確認・付与、`READ FILES` / `WRITE FILES`、workspace binding |
| S3オブジェクト復旧 | [Restoring previous versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/RestoringPreviousVersions.html)、[Deleting object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html) | delete markerの扱い、old versionのcopy、特定versionの恒久削除は不可逆 |

## 11. 検証状況と残存リスク

| 区分 | 内容 |
|---|---|
| 実施済み | 指定会議要約の読解、Databricks公式ドキュメントとAWS公式ドキュメントの確認、SQL構文・保持期間・必要権限・画面操作の静的突合。 |
| 未実施 | Databricks環境、S3 bucket、catalog / schema / table / volume、IAM、Unity Catalog grants、保持設定、`VACUUM`履歴、ライフサイクル、下流ジョブに対する実機試験。 |
| 残存リスク | 現行構成がUnity Catalog外、Delta以外、保持期間外、または`VACUUM`・S3 lifecycleで既に削除済みの場合、本書の該当手順は使えない。テスト実施前に対象分類と設定確認を完了させる。 |
