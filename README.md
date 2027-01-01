# TaskBoard（仮）

[![CI](https://github.com/keiwebcreate/raise-tech-beginner-edition/actions/workflows/ci.yml/badge.svg)](https://github.com/keiwebcreate/raise-tech-beginner-edition/actions/workflows/ci.yml)

Trello のような、カンバン方式のタスク管理 Web アプリです。ボードにリスト（列）を並べ、タスクをカードとして管理します。

RaiseTech の初級編の課題として、要件定義から AWS への公開までを一通り経験するために作りました。

**目次**

- [アプリの狙い](#アプリの狙い)
- [できること](#できること)
- [操作のようす](#操作のようす)
- [画面の一覧](#画面の一覧)
- [技術スタックと選んだ理由](#技術スタックと選んだ理由)
- [設計とセキュリティの工夫](#設計とセキュリティの工夫)
- [テストと CI の結果](#テストと-ci-の結果)
- [システムの構成と費用](#システムの構成と費用)
- [設計書](#設計書)
- [開発の進め方](#開発の進め方)
- [手元で動かす](#手元で動かす)
- [フォルダ構成](#フォルダ構成)

## アプリの狙い

自分のタスクを、ボードの上で見渡しながら片付けていくためのアプリです。

**書き出す → 並べる → 動かす → 片付ける**

- 「大事さ（重要度）」と「急ぎ具合（緊急度）」を分けて持ち、期限と合わせて、色と印で見分けられるようにしました
- 登録しなくても、ゲストログインですぐに試せます。ゲストごとに別のデータを作るので、ほかの人の操作と混ざりません
- 1人で使うアプリです。ボードの共有はありません

## できること

| 機能 | 画面からできること |
|---|---|
| ログイン | ユーザー登録・ログイン・ログアウト。30分操作しないと自動でログアウトする |
| ゲストログイン | 「ゲストとして試す」で、見本のデータが入ったボードを登録なしで使う。データはログアウトするか、24時間たつと消える |
| アカウント | メールアドレスの変更・パスワードの変更・退会。どれも今のパスワードで本人か確かめる（ゲストにはない） |
| ボード | 複数のボードの一覧・追加（10個まで）・名前の変更・削除。新しいボードには「未着手・作業中・完了」の3つのリストが入る |
| リスト | 追加（1ボードに20個まで）・名前の変更・削除・並び替え |
| カード | 追加（1リストに100枚まで）・詳細の編集・削除。タイトル・説明・重要度・緊急度・期限・ラベルを持つ。説明の中の URL はリンクになる |
| カードの見分け | 期限切れは赤、今日・明日は黄。重要度は左端の帯の色、緊急度が「高」なら「至急」の印 |
| ラベル | 追加（30個まで）・名前と色（8色）の変更・削除。すべてのボードで共通に使う |
| ドラッグ＆ドロップ | カードの並び替えと別のリストへの移動、リストの並び替え。キーボードでもできる（スペースキーでつかみ、矢印キーで動かす） |
| 検索・絞り込み | タイトルと説明を、全角・半角、ひらがな・カタカナの違いを気にせず探す。ラベル・期限・重要度・緊急度でも絞り込める。条件は URL に残る |
| スマートフォンの幅 | ヘッダーを2段にし、操作をハンバーガーメニュー（☰）にまとめる |

AWS には 2026-11-04 に公開して動きを確かめ、そのあと費用を抑えるために消しました。**今は公開していません**（[本番デプロイの結果](#本番デプロイの結果)）。

パスワードを忘れたときの再設定は、メールを送る仕組みが要るため、作っていません。

## 操作のようす

画面に出てくるユーザーとカードは、すべて架空の見本です。赤い丸は、録画用に付けたマウスの位置です。

**カードを追加して動かす**（約15秒）：カードを追加 → 重要度・緊急度・期限を入れて保存 → 「作業中」へドラッグ

<a href="docs/screenshots/demo-1-card.gif"><img src="docs/screenshots/demo-1-card.gif" width="800" alt="カードを追加し、重要度と緊急度と期限を入れて保存し、作業中のリストへドラッグするまでの操作"></a>

**カードを探す**（約12秒）：「ふぉーむ」で検索して「フォーム」のカードを見つける → ラベルで絞り込む → 条件をクリア

<a href="docs/screenshots/demo-2-search.gif"><img src="docs/screenshots/demo-2-search.gif" width="800" alt="ひらがなで検索してカタカナのカードを見つけ、ラベルで絞り込み、条件をクリアするまでの操作"></a>

## 画面の一覧

全11画面（モーダルを含む）です。PC の幅（1280×800）で撮り、1枚だけスマートフォンの幅（390×844）で撮りました。画像を押すと大きく表示します。

<details>
<summary><b>画面の写真15枚を見る（押すと開きます）</b></summary>

### ログイン

| 画面 | 画像 |
|---|---|
| **W-01 ログイン** | <a href="docs/screenshots/w01-login.png"><img src="docs/screenshots/w01-login.png" width="640" alt="ログイン画面。ゲストとして試すボタンがある"></a> |
| **W-02 ユーザー登録** | <a href="docs/screenshots/w02-signup.png"><img src="docs/screenshots/w02-signup.png" width="640" alt="ユーザー登録の画面"></a> |

### ボード

| 画面 | 画像 |
|---|---|
| **W-11 ボード一覧** | <a href="docs/screenshots/w11-board-list.png"><img src="docs/screenshots/w11-board-list.png" width="640" alt="ボード3つのタイルと、ボードを追加するボタン"></a> |
| **W-03 ボード** | <a href="docs/screenshots/w03-board.png"><img src="docs/screenshots/w03-board.png" width="640" alt="3つのリストにカードが並ぶボード。ラベル、期限、至急の印が付いている"></a> |
| **W-03 ボード（検索）** | <a href="docs/screenshots/w03-search.png"><img src="docs/screenshots/w03-search.png" width="640" alt="検索欄に文字を入れ、合うカードだけを表示した状態"></a> |
| **W-03 ボード（絞り込み）** | <a href="docs/screenshots/w03-filter.png"><img src="docs/screenshots/w03-filter.png" width="640" alt="絞り込みの小窓で、デザインのラベルを選んだ状態"></a> |
| **W-03 ボード（ゲスト）** | <a href="docs/screenshots/w03-guest.png"><img src="docs/screenshots/w03-guest.png" width="640" alt="ゲストのボード。データが消える時期の注意書きが出ている"></a> |
| **W-03 ボード（スマートフォンの幅）** | <a href="docs/screenshots/mobile-menu.png"><img src="docs/screenshots/mobile-menu.png" width="300" alt="幅390pxのボード。ハンバーガーメニューを開いた状態"></a> |

### カード・ラベル・確認

| 画面 | 画像 |
|---|---|
| **W-04 カード詳細** | <a href="docs/screenshots/w04-card.png"><img src="docs/screenshots/w04-card.png" width="640" alt="カード詳細。タイトル、ラベル、重要度、緊急度、期限、説明"></a> |
| **W-05 ラベル管理** | <a href="docs/screenshots/w05-labels.png"><img src="docs/screenshots/w05-labels.png" width="640" alt="ラベル管理。ラベル4つと、8色の選択肢"></a> |
| **W-06 確認ダイアログ** | <a href="docs/screenshots/w06-confirm.png"><img src="docs/screenshots/w06-confirm.png" width="640" alt="ボードを削除しますか、という確認"></a> |

### アカウント・そのほか

| 画面 | 画像 |
|---|---|
| **W-07 ページが見つかりません** | <a href="docs/screenshots/w07-not-found.png"><img src="docs/screenshots/w07-not-found.png" width="640" alt="404 の画面"></a> |
| **W-08 退会の確認** | <a href="docs/screenshots/w08-withdraw.png"><img src="docs/screenshots/w08-withdraw.png" width="640" alt="パスワードを入れて退会する確認"></a> |
| **W-09 メールアドレスの変更** | <a href="docs/screenshots/w09-email.png"><img src="docs/screenshots/w09-email.png" width="640" alt="メールアドレスの変更のモーダル"></a> |
| **W-10 パスワードの変更** | <a href="docs/screenshots/w10-password.png"><img src="docs/screenshots/w10-password.png" width="640" alt="パスワードの変更のモーダル"></a> |

</details>

## 技術スタックと選んだ理由

| 分類 | 技術 |
|---|---|
| 画面 | React 19.3・TypeScript 7.0・Vite 8.4・React Router 8.5・@hello-pangea/dnd 18.0（ドラッグ＆ドロップ）・CSS Modules |
| サーバー | Java 25・Spring Boot 4.1（Spring Web MVC・Spring Data JPA・Spring Security・Spring Session JDBC）・Gradle 9.8 |
| DB | PostgreSQL 18・Flyway 12.4（テーブルの作成と変更の管理） |
| 開発環境 | Docker（PostgreSQL）・Node.js 26 |
| CI | GitHub Actions |
| 本番 | AWS シドニー：CloudFront・EC2（Nginx・Spring Boot）・RDS・SSM パラメータストア・Secrets Manager・IAM（Terraform で作る） |

テストと品質チェックの道具：

| 対象 | テスト | 書き方・安全の検査 |
|---|---|---|
| サーバー | JUnit 6.0・MockMvc・Testcontainers 2.0（本物の PostgreSQL） | Checkstyle 14.3・SpotBugs 4.10 |
| 画面 | Vitest 5.0 | oxlint 1.90・Prettier 3.9・TypeScript（型） |
| AWS の構成（手元で流す） | `terraform validate`・`plan` | Trivy（設定の弱い所） |

Java・Spring Boot・React・PostgreSQL・AWS は講座の指定です。そのほかは、次の理由で選びました。

| 選んだもの | 理由 |
|---|---|
| TypeScript | API の形を型にでき、書き間違いを動かす前に見つけられる |
| セッション方式のログイン（Spring Session JDBC） | セッションを PostgreSQL に置くので、サーバーを再起動してもログイン状態が残る |
| `useReducer`＋Context（状態の管理） | 追加のライブラリがいらない |
| CSS Modules | 見た目を部品ごとに分けられ、クラス名がぶつからない |
| @hello-pangea/dnd | 別のリストへの移動・アニメーション・キーボードの操作が、初めから付いている |
| Flyway | テーブルの変更の履歴が SQL で残り、手元と AWS で同じテーブルを作れる |
| Testcontainers | 本番と同じ PostgreSQL でテストでき、GitHub Actions でも動く |
| Terraform | 同じ環境を何度でも作り直せ、構成の変更が Git に残る |

細かい版は [詳細設計書 5.1](docs/detailed-design.md#51-使っているバージョン2026-10-31-時点) にあります。

## 設計とセキュリティの工夫

1. **他人のデータに触れさせない**：データを1件探すときは、必ず「ID ＋ 持ち主」の条件で探します。他人のデータも、存在しないデータも、同じ「ない（404）」にします（[テーブル設計書 7章](docs/database-design.md#7-所有者の確認要件-u-05)）
2. **SQL の回数を増やさない**：ボードを開くときの SQL は、カードの枚数に関係なく4回です。カード1枚ごとに SQL が走る「N+1 問題」を避けています（[詳細設計書 3.8.1](docs/detailed-design.md#381-ボードの取得a-06)）
3. **並び順と上限を壊さない**：2つのタブから同時に操作しても、番号が重なったり上限を超えたりしないように、ボードの行をロックしてから変えます（[詳細設計書 3.8.2](docs/detailed-design.md#382-並び替えa-11a-15)）
4. **ログインの安全**：パスワードは BCrypt でハッシュ化し、ログインのたびにセッション ID を変えます。CSRF（ほかのサイトからの勝手な操作）は、トークンの照合で防ぎます（[詳細設計書 3.8.3](docs/detailed-design.md#383-ログインa-02とセッション)）
5. **総当たりと大量作成を防ぐ**：同じ接続元からのログインの失敗は15分に10回まで、ゲストの作成とユーザー登録は、それぞれ1時間に10回までです。同時に送られても数え漏れないように、DB のロックをかけてから数えます（[詳細設計書 3.8.8](docs/detailed-design.md#388-回数制限要件-u-10)）
6. **エラーの形をそろえる**：API のエラーは Problem Details（RFC 9457）の JSON にそろえ、種類を表す `code` を付けます。画面はこの `code` で表示を変えます（[API 設計書 4章](docs/api-design.md#4-ステータスコードとエラー)）
7. **DB のパスワードを残さない**：アプリ用のパスワードは Terraform が作ってパラメータストアに暗号化して入れ、Git にも Terraform の記録（state）にも残しません（[デプロイ手順書 7.2](docs/deployment.md#72-db-のパスワードの渡し方要件-ns-12)）

## テストと CI の結果

2027-01-02 に、`main`（コミット `22edcde`）を手元で流した結果です。

| 種類 | 結果 |
|---|---|
| サーバー（JUnit） | 176件・失敗0（22クラス） |
| サーバーの書き方・不具合の検査（Checkstyle・SpotBugs） | 成功 |
| 画面（Vitest） | 67件・失敗0（5ファイル） |
| 画面の検査（oxlint・Prettier・型チェック・ビルド） | 成功 |

- サーバーは、API を実際に呼ぶ形のテストが中心です。所有者の確認・並び順・上限・入力チェック・ログインを確かめます
- 画面は、ロジックのある部分（期限の表示・URL のリンク化・検索・入力チェックなど）だけをテストします。画面を通した自動の E2E テストはなく、ブラウザで手で確かめました

ほかに、API は24個・画面は11個・DB のテーブルは9個（うち2個はログインのセッション用）です。

## システムの構成と費用

### 開発中

```mermaid
flowchart LR
    browser["ブラウザ<br>React"]
    vite["Vite<br>:5173"]
    api["Spring Boot<br>:8080"]
    db[("PostgreSQL 18<br>:5432")]

    browser -- "画面" --> vite
    browser -- "/api/..." --> vite
    vite -- "/api を転送" --> api
    api -- "JPA" --> db
```

画面も API も `http://localhost:5173` から使います。Vite が `/api` を Spring Boot へ転送するので、CORS の設定がいりません。

### 本番（AWS）

構成は [`terraform/`](terraform/) にコードで書いています。2026-11-04 に実際に作って動きを確かめ、`terraform destroy` で全部消しました。**今は AWS で動いていません。**

```mermaid
flowchart LR
    browser["ブラウザ"]
    cf["CloudFront<br>（HTTPS）"]
    subgraph aws["AWS シドニーリージョン ・ VPC"]
        subgraph pub["パブリックサブネット"]
            subgraph ec2["EC2（Amazon Linux 2023）"]
                nginx["Nginx<br>:80"]
                web["画面のファイル<br>（React をビルドしたもの）"]
                api["Spring Boot<br>127.0.0.1:8080"]
            end
        end
        subgraph priv["プライベートサブネット"]
            rds[("RDS<br>PostgreSQL 18")]
        end
        ssm["SSM パラメータストア<br>（DB のパスワード）"]
    end

    browser -- "https" --> cf
    cf -- "http（CloudFront からだけ）" --> nginx
    nginx -- "/" --> web
    nginx -- "/api を転送" --> api
    api -- "5432（EC2 からだけ）" --> rds
    api -. "起動の前に読む<br>（IAM ロール）" .-> ssm
```

- CloudFront の無料の住所と証明書で HTTPS にします。EC2 の 80 番には、CloudFront からしか届きません
- 開発中の Vite と同じように、Nginx が `/api` を Spring Boot へ転送します
- RDS はインターネットから見えない場所に置き、EC2 からだけつながるようにします
- 費用の見積もり：約 1.1 USD／日・約 34 USD／月（2026-11-04 の料金。税別）。使うときだけ作り、終わったら消します

### 本番デプロイの結果

2026-11-04 に、4つの段階（ネットワークと EC2 → RDS → アプリ → HTTPS）に分けて作り、確かめてから消しました。

| 項目 | 結果 |
|---|---|
| 画面と操作 | HTTPS の URL でログイン画面が出て、操作できた |
| HTTPS と Cookie | http で開くと https に移る。セッションの Cookie に HttpOnly・Secure・SameSite が付く |
| CSRF の対策 | トークンなしの POST は 403 |
| スクリプトの埋め込み | カードのタイトルに入れた `<script>` は、文字のまま表示された |
| DB と EC2 への直接の接続 | 自分のパソコンから RDS へも、EC2 の 80 番へもつながらない |
| 消す | AWS の部品26個を約20分で消した。消し忘れがないことも AWS CLI で確かめた |

作り直すのにかかる時間の目安は、30分ほどです。

**わかっている制限**

- CloudFront と EC2 の間は HTTP のままです（証明書を付けるためのドメインを買っていないため）
- 本番のログを CloudWatch Logs に14日残す要件（NO-05）は、まだ作っていません
- 本番での応答時間（要件 NP-02）を測った記録はありません

詳しい結果・費用・手順は [デプロイ手順書](docs/deployment.md) にあります。

## 設計書

| 見たいもの | 文書 |
|---|---|
| 何を作るか・非機能の要件・受け入れ基準 | [要件定義書](docs/requirements.md) |
| 画面と画面遷移、メッセージ | [画面設計書](docs/screen-design.md#3-画面遷移図)・[ワイヤーフレーム](docs/wireframes.html)（手元に取得してブラウザで開きます） |
| テーブルと ER 図 | [テーブル設計書](docs/database-design.md#2-er図) |
| API の一覧とエラーの形 | [API 設計書](docs/api-design.md#3-api一覧) |
| プログラムの分け方と処理の流れ | [詳細設計書](docs/detailed-design.md) |
| AWS の構成・費用・作り方と消し方 | [デプロイ手順書](docs/deployment.md)・[Terraform のコード](terraform/) |
| 動きを確かめるための試作品 | [モックアップ](mockup/README.md) |

## 開発の進め方

- **先に設計してから作る**：要件定義 → 画面 → テーブル → API → モックアップ → 詳細設計の順に決め、設計書に残してから実装しました
- **イシュー → ブランチ → PR**：`main` には直接 push せず、Squash and merge で取り込みます
- **CI が通らないとマージできない**：`main` の保護で、次の2つを必須にしています

| チェック | 中身 |
|---|---|
| `backend` | JUnit・Checkstyle・SpotBugs |
| `frontend` | oxlint・Prettier・Vitest・型チェック・ビルド |

- 開発には AI（Claude Code）を使っています。守ってもらうルールは [CLAUDE.md](CLAUDE.md) に書いています

## 手元で動かす

必要なもの：Java 25（JDK）・Node.js 26・Docker（Docker Desktop など）・Git。

### 1. DB のパスワードを環境変数に入れる

パスワードはファイルに書かず、環境変数 `DB_PASSWORD` から読みます。好きな値を決めて入れてください（PowerShell の例。そのターミナルの中だけ有効です）。

```powershell
$env:DB_PASSWORD = '好きなパスワード'
```

macOS・Linux は `export DB_PASSWORD='好きなパスワード'`。

- DB と Spring Boot の両方が読むので、`docker compose` と `bootRun` は、この変数を入れたターミナルで流します
- **2回目からも同じ値を入れてください。** DB のパスワードは、最初に起動したときの値で決まります

### 2. DB とサーバーを起動する

リポジトリのいちばん上で流します。

```bash
docker compose up -d
cd backend
./gradlew bootRun        # Windows は .\gradlew.bat bootRun
```

テーブルは、起動したときに自動でできます（Flyway）。ログに `Started TaskBoardApplication` が出たら起動しています。

### 3. 画面を起動する

別のターミナルで、リポジトリのいちばん上から流します。

```bash
cd frontend
npm ci
npm run dev
```

`http://localhost:5173` を開き、「ゲストとして試す」を押すか、「新規登録はこちら」からアカウントを作ります。

| ポート | 使うもの |
|---|---|
| 5173 | 画面（Vite） |
| 8080 | API（Spring Boot） |
| 5432 | PostgreSQL |

ほかのアプリが使っていたら、止めてから起動してください。

### テストを流す

| 対象 | コマンド |
|---|---|
| サーバー（テスト・書き方・不具合の検査をまとめて） | `backend/` で `./gradlew check`（Docker が必要。テスト用の DB は自動で立ち上がる） |
| 画面 | `frontend/` で `npm run lint`・`npm run format:check`・`npm test`・`npm run build` |

止めるときは、Spring Boot と画面はそれぞれのターミナルで Ctrl+C、DB は `docker compose stop` です（データは残ります）。

## フォルダ構成

| 場所 | 中身 |
|---|---|
| `backend/` | Spring Boot（API） |
| `frontend/` | React（画面） |
| `docs/` | 設計書・デプロイ手順書・画面の画像 |
| `terraform/` | AWS の構成（Terraform） |
| `deploy/` | EC2 に置く設定（Nginx・systemd など） |
| `scripts/` | EC2 の準備と、アプリを送るスクリプト |
| `mockup/` | 動きを確かめるための試作品（本番では使わない） |
| `compose.yaml` | 開発用の DB（Docker） |
| `.github/workflows/` | CI |
