---
layout: post
title: Claude Teamの初期設定一覧【2026年12月】
description: Claude Teamの組織設定を、Anthropic公式ヘルプの初期値と新規契約した組織の表示値で照合。招待、データ共有、外部通信などを管理画面の順に一覧化します。
date: 2026-12-07 08:36:08 +0900
category: 作業効率化
tags:
- AI
- beginner
thumbnail: /assets/images/blog/2026-12-07-claude-team-initial-settings/thumbnail.webp
thumbnail_alt: 「Claude Team 初期設定一覧 2026年12月」の見出しと、設定を確認する丸メガネの女性のイラスト
excerpt: 引き継いだClaude Teamの設定は、導入時からオンだったのでしょうか。新規契約したTeamの管理画面を開き、初期値の公式記載と検証環境の表示値をメニュー順にまとめました。
---

自身の備忘録を兼ねて、Claude Teamの（膨大な）初期設定値を記事にして残しておこうと思います。

中小企業の情シスの方も、前任者からの引継ぎがイマイチで何をどう変更したかわからなくなった時にぜひ見てください。

Claudeに限らないモダンなSaaSあるあるだと思いますが、設定項目・画面が変わりすぎ問題があります。今回は12月5日時点の情報をまとめていますので、継続的に公式情報をチェックすることをお勧めします。

**確認条件**　

2026年12月5日（日本時間）、新規契約したClaude Team 1組織。Standard 2席の月払いで、プライマリオーナーとして確認。SSOは未設定。契約画面の記録は12月4日。

**凡例**

「明記なし」は、参照した公式ヘルプに初期値の明記を確認できなかった項目

「未確認」は表示値の記録がない項目

「非表示」は確認した条件で項目が画面に出ていない状態、「未設定」は設定欄が空欄か、セットアップ前の表示がある状態。スイッチの「オフ」はその位置を確認できた場合に記載。

## 設定メニュー一覧

- [組織設定](#organization-settings)　[通知](#notifications)・[組織とアクセス](#organization-access)・[請求](#billing)・[使用量](#usage)・[データとプライバシー](#data-privacy)・[機能](#capabilities)・[Git プロバイダー](#git-providers)
- [ユーザー](#users)　[メンバー](#members)
- [製品](#products)　[Claude Code](#claude-code)・[Claude Duet](#duet)・[Claude Ship](#ship)・[Claude Meetings](#meetings)・[Claude in Chrome](#chrome)・[Claude Tag](#tag)
- [クラウド環境](#cloud)　[プロジェクト・Cowork](#projects-cowork)・[Artifacts](#artifacts)・[Claude Design・Office Agents・Claude Science・Claude Academy](#other-cloud)
- [プラグイン](#plugins)　[プラグインと Skills](#plugins-skills)・[コネクタ](#connectors)

## 組織設定
{: #organization-settings}

### 通知
{: #notifications}

製品の「更新」と、メンバーからの「リクエスト」を見る画面です。検証時は「更新（4）」「リクエスト（0）」と表示されました。コネクタの追加リクエストもここに届きます。[コネクタの管理](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)

### 組織とアクセス
{: #organization-access}

| 設定名                   | 初期値（公式）                                                                                                      | 表示値                       | 備考                                                                                     |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------- |
| ロゴ                     | 明記なし                                                                                                            | 未設定                       | 「ロゴを追加」と表示                                                                     |
| チーム名                 | 明記なし                                                                                                            | 契約時に入力した名称         | 組織ごとの契約情報                                                                       |
| 組織の指示               | 明記なし                                                                                                            | 未設定（0/3000）             | 組織内の会話に共通の指示を適用する欄                                                     |
| 社内のサポート窓口       | 明記なし                                                                                                            | 名前・メールアドレスとも空欄 | 空欄時はメンバーのアカウント設定にプライマリオーナーが表示されるとの画面説明             |
| ドメイン                 | 明記なし                                                                                                            | 1件                          | 許可されたメールドメイン                                                                 |
| 検索可能                 | [オン（新規Team）](https://support.claude.com/en/articles/13566435-find-and-join-a-team-or-enterprise-organization) | オン                         | 検出可能なドメインのメールアドレスを持つユーザーが、組織を見つけることが可能             |
| ドメイン › 確認          | 明記なし                                                                                                            | 「未確認」と表示             | メールドメインの確認状態                                                                 |
| シングルサインオン       | 明記なし                                                                                                            | 未設定                       | 設定には確認済みドメインが必要                                                           |
| ユーザープロビジョニング | [招待制（SSO設定手順の記載）](https://support.claude.com/en/articles/13132885-set-up-single-sign-on-sso)            | 招待制                       | ジャストインタイム（JIT）にはSSOが必要                                                   |
| 招待リンク               | [オン（新規Team）](https://support.claude.com/en/articles/13776697-join-an-organization-via-invite-link)            | オン                         | 許可されたドメインの利用者がリンクから参加できる                                         |
| メンバーによる招待       | [オン（新規Team）](https://support.claude.com/en/articles/13133750-manage-members-on-team-and-enterprise-plans)     | オン                         | メンバーからメール招待を申請できる                                                       |
| 新規メンバーの承認       | [管理者が個別に承認](https://support.claude.com/en/articles/13133750-manage-members-on-team-and-enterprise-plans)   | 管理者の承認が必要           | 初期値（公式）はメンバーによる招待の説明に記載。画面の設定は検索経由とメンバー招待に適用 |

#### 「検索可能」の契約時の表示

「検索可能」がオンだと、対象ドメインのメールアドレスを持つ人がチームを見つけ、参加をリクエストできます。検証時は契約画面のチェックが入っていました。[組織の検索と参加](https://support.claude.com/en/articles/13566435-find-and-join-a-team-or-enterprise-organization)

<figure style="margin: 1.5em 0;">
  <a href="/assets/images/blog/2026-12-07-claude-team-initial-settings/fig-01-discoverability.webp" title="図1を拡大表示">
    <img src="/assets/images/blog/2026-12-07-claude-team-initial-settings/fig-01-discoverability.webp" alt="Claude Teamの契約画面で、同じドメインのユーザーによるチームの検索と参加リクエストを許可するチェックが入っている。" width="748" height="76" loading="lazy" decoding="async">
  </a>
  <figcaption>図1　契約画面を開いたときは、チームの検索と参加リクエストを許可するチェックが入っていた（2026年12月4日）。</figcaption>
</figure>

「新規メンバーの承認」は、チームを見つけた人が参加を申請する場合や、メンバーが招待を申請する場合に適用されます。**招待リンクからの参加は、この設定にかかわらず自動承認**です。組織の検索と招待リンクはSSO未設定の組織で利用できます。[組織の検索と参加](https://support.claude.com/en/articles/13566435-find-and-join-a-team-or-enterprise-organization)・[招待リンクでの参加](https://support.claude.com/en/articles/13776697-join-an-organization-via-invite-link)・[メンバーの管理](https://support.claude.com/en/articles/13133750-manage-members-on-team-and-enterprise-plans)

### 請求
{: #billing}

| 設定名           | 初期値（公式） | 表示値                            | 備考                                 |
| ---------------- | -------------- | --------------------------------- | ------------------------------------ |
| ご利用中のプラン | 契約時に選択   | Claude Team、Standard 2席、月払い | 12月4日の契約時に選択した条件        |
| 税 ID            | 明記なし       | 未登録                            | 「税 ID が登録されていません」と表示 |

### 使用量
{: #usage}

| 設定名                        | 初期値（公式） | 表示値         | 備考                                                 |
| ----------------------------- | -------------- | -------------- | ---------------------------------------------------- |
| 使用クレジットをオンにする    | 明記なし       | オフ           | シートの使用量上限に達した後の従量課金を許可する設定 |
| 使用クレジットのリクエスト    | 明記なし       | オン           | メンバーが追加利用を申請する設定                     |
| サービス › Claude Code Review | 明記なし       | セットアップ前 | 当月累計支出・支出上限は「–」表示                    |

追加利用を申請できるかは「使用クレジットのリクエスト」、従量課金で使えるかは「使用クレジットをオンにする」の欄で確認できます。[使用クレジットの管理](https://support.claude.com/en/articles/12005970-manage-usage-credits-for-team-and-seat-based-enterprise-plans)

### データとプライバシー
{: #data-privacy}

| 設定名                                                               | 初期値（公式）                                                                                                         | 表示値           | 備考                                                                     |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------- | ------------------------------------------------------------------------ |
| チャットを共有                                                       | 明記なし                                                                                                               | オン             | 組織のメンバー間でのチャット共有を許可                                   |
| コネクタを使用するチャットを共有                                     | 明記なし                                                                                                               | オン             | 共有相手にはClaudeの回答が表示されるとの画面説明                         |
| 組織内の全員とチャットを共有                                         | [オン](https://support.claude.com/en/articles/16762496-share-a-chat-with-specific-people)                              | オン             | 共有先として組織全体を選べる                                             |
| チャットを外部に共有                                                 | [オフ](https://support.claude.com/en/articles/16762496-share-a-chat-with-specific-people)                              | オフ             | 組織外へのメール招待を制御。契約やデータ保護設定により表示が異なる       |
| クラウドセッションを共有                                             | 明記なし                                                                                                               | オン             | 統合チャットでクラウド実行を使った会話の共有には「チャットを共有」も必要 |
| プロジェクトを共有                                                   | [オン](https://support.claude.com/en/articles/9927533-control-project-sharing-for-your-organization)                   | オン             | 組織内のユーザーやグループへの共有を許可                                 |
| 公開プロジェクト                                                     | [オン](https://support.claude.com/en/articles/9927533-control-project-sharing-for-your-organization)                   | オン             | プロジェクトの共有先に組織全体を選べる                                   |
| メンバーが自分のデータをエクスポートできるようにする                 | 明記なし                                                                                                               | オフ             | メンバー自身による会話データのダウンロードを制御                         |
| チャットの評価                                                       | [明記なし](https://support.claude.com/en/articles/10504844-manage-user-feedback-settings-on-team-and-enterprise-plans) | オン             | メンバーがClaudeの回答を評価し、Anthropicへ送信できる                    |
| 位置情報メタデータ                                                   | 明記なし                                                                                                               | オン             | 市区町村・地域単位のおおまかな位置情報の利用を許可                       |
| モニタリング › Cowork、クラウドでの Cowork、チャットと Cowork の統合 | 明記なし                                                                                                               | プロトコル未選択 | 保存画面にOTLPエンドポイント、プロトコル、ヘッダー、リソース属性の欄あり |
| モニタリング › Office Agents                                         | 明記なし                                                                                                               | プロトコル未選択 | 保存画面にOTLPエンドポイント、プロトコル、ヘッダーの欄あり               |

「公開プロジェクト」の公開先は**組織内の全員**です。オンの場合、作成者はプロジェクトを組織全体に共有できます。チャットやArtifactsの社外共有は、それぞれの項目で確認できます。[プロジェクト共有の管理](https://support.claude.com/en/articles/9927533-control-project-sharing-for-your-organization)

### 機能
{: #capabilities}

#### チャット・データソース・ブラウザへのアクセス・ビジュアル

| 設定名                               | 初期値（公式）                                                                                                                                     | 表示値                                | 備考                                                         |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------ |
| チャットと Cowork が統合されました   | [オン（新規Team）](https://support.claude.com/en/articles/18342806-set-up-and-manage-the-new-unified-claude-experience-for-your-team-organization) | オン                                  | クラウドでのコード実行とファイル作成が前提                   |
| ウェブ検索                           | 明記なし                                                                                                                                           | オフ                                  | 組織単位でチームメンバーのウェブ検索を制御                   |
| インタラクティブコンテンツ           | 明記なし                                                                                                                                           | オン                                  | 第三者サービスを使った地図や画像などの表示を許可             |
| ［組織名］に質問                     | 明記なし                                                                                                                                           | オン                                  | 組織の接続済みデータソースを横断検索する機能                 |
| Claude in Chrome                     | [オン](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls)                                                            | オン                                  | チームでChrome拡張機能を使えるようにする設定                 |
| パスワードマネージャー               | 明記なし                                                                                                                                           | オフ                                  | メンバーのパスワードマネージャーをブラウザ操作と連携する設定 |
| 組み込みブラウザ                     | [オン](https://support.claude.com/en/articles/16635803-set-up-browser-use-in-claude-cowork-for-team-and-enterprise-plans)                          | オン                                  | Claudeの内蔵ブラウザを使えるようにする設定                   |
| 他のブラウザから Cookie をインポート | [オン](https://support.claude.com/en/articles/16635803-set-up-browser-use-in-claude-cowork-for-team-and-enterprise-plans)                          | オン                                  | 組み込みブラウザがオンのときに表示                           |
| サイトの権限                         | 明記なし                                                                                                                                           | すべてのサイトを許可・0件をブロック中 | 組織のサイト制限を表示。製品側の制限も適用される             |
| Artifacts のコネクタを有効にする     | 明記なし                                                                                                                                           | オン                                  | Artifactsで外部のデータソースを使えるようにする設定          |
| インライン可視化                     | 明記なし                                                                                                                                           | オン                                  | 会話内でインタラクティブなチャートや図を生成できる           |

#### ツールの承認

| 設定名                                   | 初期値（公式）                                                                                                         | 表示値 | 備考                                                                                   |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ------ | -------------------------------------------------------------------------------------- |
| 「自動承認」モードを許可する             | [オン](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans)                 | オン   | 対象のチャットやCoworkでメンバーが自動承認を選べる                                     |
| 新しいタスクを「自動承認」モードで開始   | [オン](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans)                 | オン   | 適用時期はプランの提供状況による。選択済みのモードは引き継がれる                       |
| 「Skip all approvals」モードを許可する   | 明記なし                                                                                                               | オフ   | 対象のタスクやブラウザで承認を省くモードを制御                                         |
| コネクタツールで「常に許可」の選択を許可 | [オフ（Coworkの管理）](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans) | オフ   | データに変更を加えるツールの「常に許可」を制御。対象となる機能や例外は公式ヘルプを参照 |

自動承認を**選べるか**と、新しいタスクが自動承認で**始まるか**は別々に確認できます。実際の開始モードにはメンバーがすでに選んだモードも影響します。[Coworkの組織設定](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans)・[統合チャットとCoworkの管理](https://support.claude.com/en/articles/18342806-set-up-and-manage-the-new-unified-claude-experience-for-your-team-organization)

#### コード実行

| 設定名                                      | 初期値（公式）                                                                                                                      | 表示値                     | 備考                                                   |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | ------------------------------------------------------ |
| クラウドでのコード実行とファイル作成        | [オン](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)                                           | オン                       | サーバー側でコードを実行し、ファイルを作成・編集できる |
| 外部ネットワークへの通信を許可              | [概要と設定手順で記載が異なる](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)                   | オン                       | 通信先は下の「ドメイン許可リスト」で指定               |
| プラグインに記載された Web リクエストを許可 | 明記なし                                                                                                                            | オフ                       | プラグインが記載した通信先へのリクエストを制御         |
| ドメイン許可リスト                          | [パッケージマネージャーのみ（Team向け設定手順）](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude) | パッケージマネージャーのみ | 外部ネットワークへの通信がオンのときの許可先           |
| 追加の許可ドメイン                          | 明記なし                                                                                                                            | 追加済みの一覧なし         | パッケージマネージャーに加えて許可するドメインの入力欄 |
| AI 搭載の Artifacts                         | 明記なし                                                                                                                            | オン                       | Artifacts内でClaudeを使う機能を許可                    |

外部通信については、公式ヘルプの「Availability」でTeamの初期状態を**無効**と説明しています。同じ記事の「How to get started」では、Teamは**オンでパッケージマネージャーのみ許可**と説明しています。12月5日の画面では、スイッチはオンで、許可先は「パッケージマネージャーのみ」でした。[ファイル作成・編集と外部通信の設定](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)

<figure style="margin: 1.5em 0;">
  <a href="/assets/images/blog/2026-12-07-claude-team-initial-settings/fig-02-network-egress.webp" title="図2を拡大表示">
    <img src="/assets/images/blog/2026-12-07-claude-team-initial-settings/fig-02-network-egress.webp" alt="「外部ネットワークへの通信を許可」がオンで、「ドメイン許可リスト」に「パッケージマネージャーのみ」と表示されている。" width="609" height="117" loading="lazy" decoding="async">
  </a>
  <figcaption>図2　コード実行環境の外部通信はオンで、許可先は「パッケージマネージャーのみ」（2026年12月5日、組織設定 → 機能）。画面から該当する設定名と表示値を抜粋。</figcaption>
</figure>

このスイッチが制御するのはコード実行環境からの通信です。ウェブ検索、Webフェッチ、MCPコネクタにはそれぞれの設定や権限が適用されます。[コード実行環境のネットワーク設定](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)

#### リモートセッション・メモリ・Claude Desktop・Claude モバイルアプリ

| 設定名                       | 初期値（公式）                                                                                                                         | 表示値                            | 備考                                                     |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- | -------------------------------------------------------- |
| コンピューターへのアクセス   | 明記なし                                                                                                                               | オン                              | ウェブ版などからリンク済み端末を利用する設定             |
| 信頼済みデバイスを要求する   | [オフ](https://code.claude.com/docs/en/remote-control)                                                                                 | オフ                              | リモート接続時の新しい端末の確認を制御                   |
| スケジュール済みタスク       | 明記なし                                                                                                                               | オン                              | クラウドでの定期実行などを許可                           |
| チームのメモリ機能を有効化   | [オン（組織設定）](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)   | オン                              | メンバー単位でのメモリの利用を許可                       |
| メモリ内のセンシティブな話題 | 明記なし                                                                                                                               | オフ                              | チーム側で許可した場合も、保存には各メンバーの選択が必要 |
| コンピューター操作           | [オフ](https://support.claude.com/en/articles/18342806-set-up-and-manage-the-new-unified-claude-experience-for-your-team-organization) | オフ                              | ベータ。端末の画面や許可したアプリをClaudeが操作する機能 |
| アプリへのアクセス           | 明記なし                                                                                                                               | これらのアプリをブロック・登録0件 | 「コンピューター操作」の配下に表示されたアプリ制限       |
| モバイルアプリの制限         | 明記なし                                                                                                                               | 制限なし                          | 組織のモバイルアプリ利用を制限する設定                   |
| Apple Watch 版 Claude        | 明記なし                                                                                                                               | オン                              | Apple Watchからの組織利用を許可                          |

「コンピューターへのアクセス」はリンク済み端末をリモートで使う設定で、「コンピューター操作」はClaudeに画面やアプリの操作を許可する設定です。検証環境では前者がオン、後者がオフでした。[統合チャットとCoworkの管理](https://support.claude.com/en/articles/18342806-set-up-and-manage-the-new-unified-claude-experience-for-your-team-organization)

### Git プロバイダー
{: #git-providers}

| 設定名                             | 初期値（公式） | 表示値 | 備考                                                        |
| ---------------------------------- | -------------- | ------ | ----------------------------------------------------------- |
| GitHub                             | 明記なし       | 未接続 | 接続済みOrganizationなし。「GitHub 連携を有効にする」と表示 |
| 許可されたアカウントのみリンク可能 | 明記なし       | オフ   | GitHubの組織・個人アカウントの新規リンクを制御              |
| GitHub Enterprise                  | 明記なし       | 未接続 | 接続済みインスタンスなし                                    |
| GitLab                             | 明記なし       | 未接続 | ベータ。接続済みインスタンスなし                            |

## ユーザー
{: #users}

### メンバー
{: #members}

「アクティブ」にはプライマリオーナー1人が表示され、組織の概要には2席のうち1席が利用可能と表示されました。メンバーの追加と現在のロールはこの画面で確認できます。[メンバーの管理](https://support.claude.com/en/articles/13133750-manage-members-on-team-and-enterprise-plans)

## 製品
{: #products}

### Claude Code
{: #claude-code}

| 設定名                   | 初期値（公式）                                                 | 表示値             | 備考                                                                       |
| ------------------------ | -------------------------------------------------------------- | ------------------ | -------------------------------------------------------------------------- |
| 管理設定                 | 明記なし                                                       | 詳細未確認         | 組織全体の権限などを管理する別画面への入口                                 |
| デスクトップ             | 明記なし                                                       | オン               | Claude Desktopでのコーディングを許可                                       |
| ブラウザのサイト権限     | 明記なし                                                       | 共通設定へのリンク | サイト制限は「機能」の表を参照                                             |
| クラウドセッション       | 明記なし                                                       | オン               | クラウドでのコーディングを許可                                             |
| Remote Control           | [オフ](https://code.claude.com/docs/en/remote-control)         | オフ               | ローカルのClaude Codeセッションを別端末から続ける機能                      |
| デフォルト環境           | 明記なし                                                       | デフォルトなし     | 新規クラウドセッションで使う環境の選択                                     |
| クイックセットアップ     | [オフ](https://code.claude.com/docs/en/claude-code-on-the-web) | オフ               | ローカルのGitHub認証情報を使ったクラウドセッションのセットアップなどを許可 |
| 高速モード               | 明記なし                                                       | オフ               | 利用には使用クレジットが必要                                               |
| ダイナミックワークフロー | 明記なし                                                       | オン               | Claude Codeで動的なワークフローを許可                                      |
| チャンネル               | 明記なし                                                       | オフ               | MCPサーバーからのイベント受信を許可する機能                                |
| Claude Code 分析         | 明記なし                                                       | オン               | Claude Codeの利用状況を確認できる                                          |
| GitHub アナリティクス    | 明記なし                                                       | オフ               | プルリクエストなどの分析機能                                               |
| GitHub 組織              | 明記なし                                                       | 未接続             | 「GitHub を接続」と表示                                                    |

クラウド共有は「データとプライバシー」、コードレビューは「Claude Ship」、セルフホスト型の接続先は「Git プロバイダー」から管理するよう、画面に案内がありました。Artifactsにも専用メニューがあります。

### Claude Duet
{: #duet}

メニューに「Claude Duet（ベータ）」が表示されました。設定値は未確認です。

### Claude Ship
{: #ship}

| 設定名                          | 初期値（公式） | 表示値                   | 備考                                           |
| ------------------------------- | -------------- | ------------------------ | ---------------------------------------------- |
| レビュー                        | 明記なし       | オフ                     | プルリクエストのレビューを制御                 |
| フォローアップ                  | 明記なし       | オフ                     | PR Stewardによるレビュー後の対応を制御         |
| フォローアップ › 実行対象       | 明記なし       | 対象となるすべての作成者 | この画面ではフォローアップ自体はオフ           |
| フォローアップ › 除外ユーザー   | 明記なし       | 登録なし                 | 「除外されているユーザーはいません」と表示     |
| 承認                            | 明記なし       | 「全体でブロック」と表示 | Claude GitHub Appの接続が必要                  |
| リポジトリ                      | 明記なし       | 未設定                   | GitHub未接続                                   |
| 実行される場所 › デフォルト環境 | 明記なし       | 未設定                   | 画面の案内ではPR Stewardをオンにすると設定可能 |

### Claude Meetings
{: #meetings}

| 設定名                          | 初期値（公式）                                                                      | 表示値                                    | 備考                                     |
| ------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------- | ---------------------------------------- |
| Claude Meetings                 | [オン（全員）](https://support.claude.com/en/articles/18325154-use-claude-meetings) | オン                                      | メンバーが会議にClaudeを追加できる       |
| Meetings with external guests   | [許可](https://support.claude.com/en/articles/18325154-use-claude-meetings)         | オン                                      | 社外ゲストを含む会議への参加を許可       |
| Members’ connectors in meetings | 明記なし                                                                            | オン                                      | 会議中にメンバーのコネクタを利用できる   |
| Google Meet                     | 明記なし                                                                            | Google Calendarコネクタは追加済みとの表示 | 接続の認証状況と会議への参加動作は未確認 |

### Claude in Chrome
{: #chrome}

専用ページの項目は未確認です。「機能」にある組織全体のスイッチはオンで、サイトの権限は「すべてのサイトを許可・0件をブロック中」と表示されました。[Claude in Chromeの管理者設定](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls)

### Claude Tag
{: #tag}

| 設定名                                                | 初期値（公式） | 表示値         | 備考                                                 |
| ----------------------------------------------------- | -------------- | -------------- | ---------------------------------------------------- |
| Claude Tag のセットアップ                             | 明記なし       | セットアップ前 | 「セットアップを開始する」と表示                     |
| アクティビティ › スケジュールされた作業               | 明記なし       | 登録なし       | 「メモリ」「ネットワークイベント」タブの内容は未確認 |
| フェデレーテッドエージェントアクセス › クラウドロール | 明記なし       | 未接続         | 初回接続の案内が表示                                 |
| フェデレーテッドエージェントアクセス › ゲートウェイ   | 明記なし       | 未接続         | 初回接続の案内が表示                                 |
| フェデレーテッドエージェントアクセス › 認可サーバー   | 明記なし       | 未接続         | 初回接続の案内が表示                                 |

## クラウド環境
{: #cloud}

### プロジェクト・Cowork
{: #projects-cowork}

| 設定名                                        | 初期値（公式）                                                                                                                                                         | 表示値 | 備考                                                           |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | -------------------------------------------------------------- |
| プロジェクト（ベータ）                        | [対象のTeamで2026年12月17日から順次オン](https://support.claude.com/en/articles/18672918-turn-on-the-new-version-of-projects-for-your-team-or-enterprise-organization) | 未確認 | 新版のプロジェクト機能。オーナーが事前に無効を選んだ場合を除く |
| Cowork                                        | [オン](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans)                                                                 | 未確認 | 専用ページの従来のCowork。統合機能の表示値は「機能」の表を参照 |
| クラウドでのCowork（Run Cowork in the cloud） | [オン（Team）](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans)                                                         | 未確認 | 公式ヘルプの設定名。専用ページの日本語表記は未確認             |

### Artifacts
{: #artifacts}

#### 共有

| 設定名               | 初期値（公式）                                                                                                      | 表示値 | 備考                                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------ |
| 外部共有             | [明記なし](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans)     | オフ   | 画面に「デフォルト」と表示。リンクを知っている人への公開を制御。管理者による個別許可の仕組みあり |
| 組織外へのメール招待 | [オン（Team）](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | オン   | 特定の社外の相手にメールで招待。契約やデータ保護設定により利用できない場合あり                   |

Artifactsの「外部共有」は、リンクを知っている人が閲覧できる公開方法です。「組織外へのメール招待」は、メールで指定した相手に閲覧を許可する方法です。検証環境では、公開リンクの設定がオフでも、メール招待の設定はオンでした。公開リンクは、管理者が成果物ごとに個別に許可できると案内されています。[Artifactsの管理者ガイド](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans)

<figure style="margin: 1.5em 0;">
  <a href="/assets/images/blog/2026-12-07-claude-team-initial-settings/fig-03-artifacts-sharing.webp" title="図3を拡大表示">
    <img src="/assets/images/blog/2026-12-07-claude-team-initial-settings/fig-03-artifacts-sharing.webp" alt="Artifactsの共有設定。「外部共有」のスイッチはオフで、「組織外へのメール招待」のスイッチはオン。" width="358" height="81" loading="lazy" decoding="async">
  </a>
  <figcaption>図3　Artifactsでは、公開リンクの「外部共有」がオフで、「組織外へのメール招待」がオン（2026年12月5日）。画面から該当する設定名と表示値を抜粋。</figcaption>
</figure>

#### テンプレート

| 設定名                               | 初期値（公式）                                                                                              | 表示値                           | 備考                                                             |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------- | -------------------------------- | ---------------------------------------------------------------- |
| スライド                             | [オン](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | オン                             | Slides                                                           |
| Design                               | [オン](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | オン                             | デザインのテンプレート                                           |
| デザインシステム                     | [オン](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude)        | オン                             | ベータ。色、フォント、コンポーネントなどを再利用する機能         |
| ドキュメント                         | [オン](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | オン                             | Docs                                                             |
| スプレッドシート                     | [オン](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | オン                             | Sheets、ベータ                                                   |
| データ                               | [オン](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | オン                             | Data。オフにすると配下の「ライブ共有」「認定済みクエリ」が非表示 |
| データ › ライブ共有                  | [オン](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | オン                             | 共有元の接続を使ってダッシュボードの結果を表示できる。ベータ     |
| データ › 認定済みクエリ              | [オン](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | オン                             | 信頼済みとしたクエリを組織内で再利用する機能。ベータ             |
| データ › 認定済みクエリ › プラグイン | 明記なし                                                                                                    | 「まだ設定されていません」と表示 | 認定済みクエリを保存するプラグインのセットアップ状態             |
| ホワイトボード                       | [オン](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | オン                             | Whiteboards、ベータ                                              |
| Motion                               | [オン](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | オン                             | 動画などを作るテンプレート。ベータ                               |

「認定済みクエリ」はオンでしたが、同じ画面のプラグイン欄には「まだ設定されていません」と表示されました。この項目の設定状態を照合するときは、スイッチとプラグイン欄の両方を確認できます。[Artifactsの管理者ガイド](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans)

#### 公式ガイドにあるその他の項目

| 設定名            | 初期値（公式）                                                                                              | 表示値 | 備考                                                                                                                         |
| ----------------- | ----------------------------------------------------------------------------------------------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------- |
| Artifacts         | 明記なし                                                                                                    | 未確認 | Artifacts全体を有効にする設定                                                                                                |
| Artifact presence | [オン](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) | 未確認 | 同じArtifactsを開いている組織内のユーザーや作業状況を表示する設定。Artifactsがオンのときに適用。項目名は公式ガイドの英語表記 |

### Claude Design・Office Agents・Claude Science・Claude Academy
{: #other-cloud}

| メニュー                 | 表示値・確認範囲                                                   |
| ------------------------ | ------------------------------------------------------------------ |
| Claude Design（ベータ）  | 専用ページは未確認。「Artifacts」のDesignとデザインシステムはオン  |
| Office Agents            | 専用ページは未確認。「データとプライバシー」にモニタリング欄を確認 |
| Claude Science（ベータ） | メニュー名を確認。設定値は未確認                                   |
| Claude Academy           | メニュー名を確認。設定値は未確認                                   |

**Claude Designの提供終了について：** 単独版のClaude Design（claude.ai/design）は2026年12月14日に終了予定です。新しいデザインはClaudeのArtifactsから作成できます。旧版に残したいプロジェクトがある場合は、終了前に移行するかダウンロードしてください。チャットやコメントは移行されないため、必要な内容は別途保存してください。[Anthropic公式の移行案内](https://support.claude.com/ja/articles/17440474)

## プラグイン
{: #plugins}

### プラグインと Skills
{: #plugins-skills}

| 設定名 | 初期値（公式）                                                                           | 表示値 | 備考                                               |
| ------ | ---------------------------------------------------------------------------------------- | ------ | -------------------------------------------------- |
| Skills | [オン（組織設定）](https://support.claude.com/en/articles/12512180-use-skills-in-claude) | 未確認 | 利用にはコード実行が必要。専用ページの表示は未確認 |

### コネクタ
{: #connectors}

| 設定名                                         | 初期値（公式）                                                                                                | 表示値 | 備考                                                   |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------ |
| メンバーがコネクタをリクエストできるようにする | [オン](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)        | オン   | 組織で有効になっていないコネクタの追加申請を受け付ける |
| コネクタからのファイルのダウンロード           | [オフ](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them) | オフ   | ベータ。接続先からClaudeへファイルを取得する方向       |
| コネクタへのファイルアップロード               | [オフ](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them) | オフ   | ベータ。Claudeから接続先へファイルを送る方向           |

ここでの「ファイル転送」が制御するのは、接続先とのファイルの受け渡しです。接続先で文書を検索する、内容を読み取る、編集するといった操作は、コネクタごとのツール権限も確認してください。今回の記録で照合したのは、追加リクエストとファイル転送の3項目です。[コネクタの管理](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)・[コネクタでのファイル転送](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them)

## おわりに

主要な設定を可能な限り列挙したので、かなり長くなってしまいました。

公式ページに明記のない設定がいくつかありましたし、現時点のスナップショットと考えればかなり有益ではないかと思います。

ここまでお読みいただきありがとうございました。
