---
title: "個人ゲーム開発の Unity × AI Agent 環境を全部見せる (2026年版)"
emoji: "🧰"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Unity", "ClaudeCode", "AI", "ゲーム開発", "Git"]
published: false
---

<!-- TODO: アドベントカレンダー名・URL・日付 (12/22) を入れる -->
この記事は [〇〇 Advent Calendar 2026](https://qiita.com/advent-calendar/2026/xxx) の 22 日目の記事です。

## はじめに

ここ 1 年ほど、Unity のゲーム開発をほぼ Claude Code などの AI Agent と一緒に進めています。

この 1 年で、AI とゲーム開発の距離感は次のように変わりました。

- 1 年前: AI はチャットでスクリプトを書いてくれる相手で、それを Unity に貼ってコンパイルし、動かして確かめるのは人間の仕事だった
- いま: エージェントが自分で Unity Editor を操作し、コンパイル・ログ確認・テスト・スクリーンショットまでこなす。ゲームを実際に動かして「書いたものが動くか」を自分で確かめるところまで来た
- 人間の仕事: 1 つのセッションに張り付いてコードを書かせるより、複数のエージェントに作業を並列で配り、何を作るかを決め、レビューし、遊んで判断する方に寄ってきた

コードを書く速さはもう問題ではなく、ボトルネックはエージェントが自分で動作確認できるかと、ルールを守らせ続けられるかに移った、というのが実感です。

<!-- TODO: 1 年間の変化は自分の実感に合わせて調整する -->

その過程で、自作ライブラリ・サブモジュール・Claude Code の skill / plugin / hook などが少しずつ積み上がり、気づけば「Unity 開発用のエージェントハーネス」と呼べるくらいの構成になりました。

この記事では、いま並行して開発している 3 つの Unity プロジェクトに共通して入れている道具を紹介します。個々のゲームの話はせず、「全体としてこう組んでいる」というカタログ的な記事です。3 プロジェクトとも、ここで紹介するものはほぼ全部入っています。

最初に全体の流れと一覧をまとめ、そのあと道具ごとの節で詳しく書きます。一覧だけ読めば全体はつかめるので、各節は気になるものだけ読んでください。

## 全体の一覧

### 作業の流れ

エージェントの 1 回の作業は、だいたい次の流れで進みます。

1. エージェントがコードを書く (CLAUDE.md と skill が、どの道具をいつ使うかを指示している)
2. uloop でコンパイルし、エラーがないことを確かめる
3. LiminalPalette と noema でゲームを実際に動かして確かめ、確かめた手順をシナリオとして残す
4. フォーマッタとアナライザーで規約違反を検出する
5. PR を出し、CI で同じ検証をもう一度通す
6. 人間がレビューし、PR Preview で遊んで判断する

### 道具の一覧

| 分類 | 名前 | 何をするか | 所感 |
| --- | --- | --- | --- |
| 共通 | my-unity-template | 新規プロジェクトにパッケージ・フォルダ・サブモジュールを一括で入れる | エージェントに頼めば済むようになってきたが、初期構成の宣言として残している |
| 共通 | my-unity-utils | どのゲームでも使う汎用スクリプト集 (サブモジュール) | その場で直せるので、エージェントがライブラリを育ててくれる |
| 共通 | my-unity-settings | ゲーム内の設定画面のシステム | 項目を足すだけで済み、UI やセーブ処理に触らせずに終わる |
| 共通 | unity-coding-standards | アナライザー・reusable workflow・Claude Code plugin の配布元 | 規約は文章で頼むより、ツールで検出してエラーにするのが一番確実 |
| 共通 | okf-conventions | `Knowledge/` 知識ベースの規約 | エージェントが引っかかったハマりどころが溜まり、次のセッションが同じ問題で止まらなくなる |
| 検証 | uLoopMCP (uloop) | Unity Editor の操作 (コンパイル・ログ・スクリーンショット・Editor API) | これが無いと始まらない。公式の Unity CLI への移行を考え中 |
| 検証 | LiminalPalette | ゲームが公開する操作 / 観測 API と E2E シナリオ | エージェントに任せるほどシナリオが増える |
| 検証 | liminal-cli | LiminalPalette を叩く CLI。テスト実行も | `liminal test` で PlayMode テストを全件流せるようになった |
| 検証 | noema | UI を role と ID で観測・操作するテストライブラリ | テストのために View へ public を足されなくなった |
| 機能 | arinn | フォーカスとゲームパッド操作 | この 1 年で一番の発明。フォーカスが迷子になるバグをほとんど見なくなった |
| 機能 | cinematic-effect | 演出をコードから宣言的に書く | シーンへの事前配置がいらないので、エージェントに頼みやすい |
| 機能 | novel-kit | ノベルパートの共通基盤 | (まとめている途中) |
| ハーネス | CLAUDE.md / AGENTS.md | プロジェクトごとの指示 | 「自作ライブラリは本体を直す選択肢を検討しろ」が一番効果があった |
| ハーネス | unity-standards plugin | プロジェクト横断の skill | 1 か所直せば全プロジェクトに届く |
| ハーネス | hook | 長くかかるコマンドを実行前に止める | ここも文章で頼むより機械で止める |
| ハーネス | プロジェクト固有の skill | 自動プレイ、単体テスト、mutation test | |
| ハーネス | Quartetto | 複数のエージェントへの作業の割り振り | <!-- TODO --> |
| CI | reusable workflow | Format / Test / PR Preview / Steam Deploy | CI が信用できるので、エージェントの PR を細かく読まずに済む部分が増えた |

## 全プロジェクト共通のもの: テンプレートとサブモジュール

### my-unity-template: 新規プロジェクトの初期化

@[card](https://github.com/void2610/my-unity-template)

#### 概要

UPM で入れると `Tools > Unity Template` メニューが追加され、ボタン 1 つで

- よく使うパッケージ (R3 / UniTask / VContainer / LitMotion / uLoopMCP / LiminalPalette / noema など) の追加
- フォルダ構成の作成
- 下で紹介するサブモジュールの追加と symlink 作成

までやってくれます。入れるパッケージは `template-config.json` に並べてあるだけなので、使うライブラリが増えたらここに 1 行足します。

#### 所感

Claude Code が出た頃に作り始めたものですが、いまは既存プロジェクトのリポジトリを渡して「これと同じ構成にして」と頼めばエージェントが勝手にやってくれるので、正直そこまで必須ではなくなってきました。
それでも、パッケージだけでなくフォルダ構成・設定・サブモジュールまで含めた「プロジェクトの初期構成」を宣言的に管理できる点には、まだ価値があると思っています。

### my-unity-utils: 汎用スクリプト集

@[card](https://github.com/void2610/my-unity-utils)

#### 概要

SE / BGM 管理、シード管理された乱数、カメラ、シーン遷移、拡張メソッド ... といった、どのゲームでも使う汎用スクリプト集です。
リポジトリ直下に Git サブモジュールとして置き、`Assets/Scripts/` の下から symlink で参照しています (次の my-unity-settings も同じ置き方です)。

```text
project/
├── my-unity-utils/            ← submodule
├── my-unity-settings/         ← submodule
└── Assets/Scripts/
    ├── Utils -> ../../my-unity-utils
    └── SettingsSystem -> ../../my-unity-settings
```

#### なぜサブモジュールか

UPM ではなくサブモジュールにしている理由は、**利用側プロジェクトで動かしながらその場でライブラリを直せる**からです。詳しくは以前の記事に書きました。

@[card](https://zenn.dev/void2610/articles/git-submodule-26y02m12d)

#### 所感

AI Agent と組み合わせると、この「その場で直せる」ことの利点がかなり大きくなります。
CLAUDE.md に「汎用機能を書く前に my-unity-utils を grep しろ」「引数が足りなければクライアント側で回避せずライブラリを拡張しろ」と書いておくと、エージェントが勝手にライブラリを育ててくれます。
一方で「ゲーム固有のものを汎用ライブラリに混ぜない」はレビューで見ないと崩れるので、そこは人間の仕事として残っています。

### my-unity-settings: 設定画面のシステム

@[card](https://github.com/void2610/my-unity-settings)

#### 概要

ゲーム内の設定画面 (音量、画質、データ削除 ...) を作るためのライブラリです。R3 / VContainer 前提で、設定項目はスライダー・列挙・ボタン・bool の 4 種類です。値は JSON で保存され、設定画面はゲームパッドでも操作できます。

#### 使い方

プロジェクトごとに違うのは「どんな項目があって、変わったら何をするか」だけなので、そこだけを `ISettingsDefinition` に書きます。

```csharp
public IEnumerable<ISettingBase> CreateSettings()
{
    yield return new SliderSetting(name: "BGM音量", desc: "BGMの音量を設定します",
        defaultVal: 0.5f, min: 0f, max: 1f);
    // ...
}
```

#### 所感

設定画面は毎回ほぼ同じなのに、ないとリリースできない部品の代表です。ここを共通化しておくと、エージェントに頼むときも「項目を 1 つ足して、変更時にこれを呼んで」で済み、UI やセーブ処理に触らせずに終わります。

### unity-coding-standards: 規約・CI・Claude Code plugin の配布元

@[card](https://github.com/void2610/unity-coding-standards)

#### 概要

もともとはコーディング規約を配るためのリポジトリでしたが、いまは「全プロジェクト共通のもの」を何でも置く場所になっています。

- カスタム Roslyn アナライザー (10 ルール): `[SerializeField]` への防御的 null チェック禁止、C# の `event` 禁止 (R3 の `Subject<T>` を使う)、`StartCoroutine` 禁止、メンバー宣言順など
- `run-format.sh`: アナライザー + `dotnet format` をまとめて流すスクリプト。CI では `--verify-no-changes`
- reusable workflow: フォーマット検証・Unity テスト・WebGL ビルド・Steam デプロイ。各プロジェクトからは `uses: void2610/unity-coding-standards/.github/workflows/xxx.yml@main` で呼ぶだけ
- Claude Code plugin (`unity-standards`): プロジェクト横断の skill をまとめたもの (後述)

アナライザーの作り方は別記事にしています。

@[card](https://zenn.dev/void2610/articles/csharp-analyzer-26y02m12d)

#### 所感

AI Agent に規約を守らせるには、文章で頼むより、違反をツールで検出してエラーにするのが一番確実でした。CLAUDE.md には「フォーマッタの出力を末尾のサマリだけで判断せず、`warning` / `VUA` の行が残っていないか全文を見ろ」とまで書いています (サマリだけ見て「OK です」と言われることが何度もあったため)。
これは自分だけの感覚ではなく、OpenAI の「Harness engineering」でも「これらの制約は、カスタムリンター（もちろん Codex 生成です）と構造テストによって機械的に適用されます」と書かれていますし、Grok Bot チームの poteto (Lauren Tan) さんも、講演「All Code Is Slop (Except Mine)」で「繰り返し指摘することは AGENTS.md にルールを足すのではなく、lint ルールにして直し方のわかるエラーメッセージを出す」という話をしていました。

[ハーネスエンジニアリング：エージェントファーストの世界における Codex の活用](https://openai.com/ja-JP/index/harness-engineering/)

@[tweet](https://x.com/poteto/status/2121673563489140863)

文字起こしはこちらにあります: [All Code Is Slop (Except Mine) — Transcript](https://sozai.app/transcript/all-code-is-slop-lauren-tan-spacexsi/)

reusable workflow を `@main` 参照にしているので、直すとすぐに全プロジェクトの CI に反映されます。便利ですが、破壊的変更をすると全部同時に壊れるので、input は追加するだけにしています。

### okf-conventions: `Knowledge/` 知識ベース

#### 概要

`Knowledge/` ディレクトリに、調査結果・採用 / 見送りの判断・設計の Why を Markdown で溜めています。形式は OKF (Open Knowledge Format) で、その規約だけをサブモジュールで配り、中身は各プロジェクトのリポジトリにコミットする、という分け方です。

#### 使い方

CLAUDE.md には「調査の結論や設計上の Why は、指示を待たず `Knowledge/` に書く」と書いています。

#### 所感

長く続けているプロジェクトだと、開発ツールまわりのノートだけで 300 行を超え、「ブランチを切り替えたらエディタが応答しなくなる原因と対処」のような、エージェントが自分で引っかかり、自分で書き残したハマりどころが溜まっています。次のセッションのエージェントが同じ問題で止まらなくなるのが一番の価値です。
ただし放っておくと冗長になるので、ときどき人間が読んで整理する必要があります。

## 検証: AI が自分で動作確認するための道具

ここがこの記事の中心です。「AI にコードを書かせる」のはもう普通になったので、ボトルネックは**書いたものが実際のゲームで動くかの確認**に移っています。そのための道具を 4 つ使っています。

### uLoopMCP (uloop): Unity Editor のリモコン

@[card](https://github.com/hatayama/uLoopMCP)

#### 概要

hatayama さんの uLoopMCP です。CLI (`uloop`) + Agent Skills の構成で、エージェントからコンパイル・ログ取得・シーン階層の取得・スクリーンショット・Play モード切替・Editor API の動的実行 (`execute-dynamic-code`) などができます。

#### 使い方

どのプロジェクトも CLAUDE.md の開発ワークフローはだいたいこの形です。

```markdown
1. コードを変更する
2. `uloop compile` でコンパイルし、`uloop get-logs --log-type Error` でエラーが無いことを確認する
3. ロジック変更があれば `liminal test editmode` (必要なら `liminal test playmode`) を回す
4. `./unity-coding-standards/scripts/run-format.sh` を実行する
5. 出力は末尾サマリだけで判断せず全文を確認する
6. 見た目に関わる変更は Play 中に `uloop screenshot` で確認する
7. 結果をユーザーに報告する
```

#### 所感

これが無いと始まらない、という位置づけです。特に `execute-dynamic-code` で Editor API を直接叩けるのが強力で、シーンや Prefab の構造変更も YAML を手で書き換えずに Unity に任せられます。
一方で、使わないと決めている機能もあります。

- `uloop run-tests`: 実行時間の上限があり、`EditorSettings` に差分も出るため、テストは後述の `liminal test` に寄せた
- `simulate-mouse` / `record-input` 系でのゲーム動作確認: その場限りで消えてしまうので、ランタイムの確認は LiminalPalette に寄せた

#### 公式の Unity CLI との関係

2026 年 7 月に Unity 公式の Unity CLI が発表され、11 月に 1.0.0 が出ました (12 月 3 日時点の最新は 1.3.0)。Editor 側で動く Pipeline パッケージ (`com.unity.pipeline`) は、まだ experimental です。
コマンドはかなり揃っていて、コンパイル、テスト実行、スクリーンショット、コンソールログの取得、Play モードの切り替え、C# の eval、`[CliCommand]` 属性でのコマンド追加、開発ビルドの Player への接続など、uloop で使っている機能のほとんどに対応するものがあります。公式ドキュメントには MCP サーバーから Unity CLI へ移る手順のページもあります。
機能の面では uloop とほぼ重なるようになったので、テスト実行やスクリーンショットのように置き換えやすいところから公式 CLI を試し、問題がなければ移していくつもりです。なお、公式 CLI は Unity 6 以降が前提です。
`[CliCommand]` は LiminalPalette の `[LiminalCommand]` と発想がかなり近いので、LiminalPalette のコマンドを公式 CLI からも呼べるようにする、という方向もありそうだと考えています。

[Meet the Unity CLI: manage Unity from your terminal](https://unity.com/blog/meet-the-unity-cli)

[Unity CLI release notes](https://docs.unity.com/en-us/unity-cli/release-notes/2026/december)

<!-- TODO: 公式 CLI への移行方針は自分の考えに合わせて調整する -->

### LiminalPalette: ゲームが自分で公開する操作 / 観測 API

@[card](https://github.com/void2610/liminal-palette)

#### 概要

自作のデバッグコンソール兼コマンド実行ライブラリです。`[LiminalCommand]` を付けたメソッドが、人間向けのコマンドパレット (`Cmd/Ctrl + K`) と AI 向けの HTTP API の両方から叩けるようになり、`[LiminalScenario]` でコマンド列 + assert を E2E テストとして残せます。

ライブラリ自体の詳細は別記事にまとめたので、ここでは**実際どんなふうに、どれくらい使っているか**だけ書きます。

@[card](https://zenn.dev/void2610/articles/liminal-palette-26y07m20d)

#### 使い方

規模感としては、1 プロジェクトあたりコマンドが 80〜170 個、シナリオが 30〜200 本くらいです。3 プロジェクト合計でコマンドは約 400 個、シナリオは約 360 本になりました。
<!-- 数値は 2026-12-09 時点の main を grep したもの。公開前に取り直す -->

使い方はだいたい次の 3 パターンに分かれます。

- 共通の前準備を属性にまとめる: `[LiminalScenario]` を継承した独自属性を作り、「メインシーンをロード → 操作できる状態まで待つ → 新しいプレイを始める」をシナリオ共通の前準備にする。シナリオ本体は検証したいことだけを書けばよくなる
- ジャンプ用のコマンドを用意する: 進行が長いゲームでは「特定の章・場面へ飛ぶ」コマンドを作っておき、シナリオはそこから始める。終盤のバグも数秒で再現できる
- コアループの回帰確認: ゲームの中心のループ (選ぶ → 結果が出る → 状態が増える、など) を 1 本のシナリオにして、glob でまとめて回す

さらに一歩進めて、**AI がゲームを 1 プレイ通して遊ぶための API** をコマンドとして追加したプロジェクトもあります。「状態を文章で返す」「行動を 1 つ選んで次の判断点まで進める」の 2 つがあれば LLM が遊べるので、

- 遊ぶ役の Claude が「初めて遊ぶプレイヤー」として 1 プレイしてプレイメモを残す
- 調整役の Claude がプレイメモとログを読み、数値を直して PR にする

という分担を skill にしています。まだ実験段階ですが、デバッグコマンドがそのままエージェント用のゲーム API になるのは LiminalPalette を作ってよかった点の 1 つです。

#### 所感

どのプロジェクトも「動作確認したらシナリオとして残す」というルールを CLAUDE.md に書いているので、エージェントに作業を任せるほどシナリオが増えていきます。運用の詳細はこちらの記事に書きました。

@[card](https://zenn.dev/void2610/articles/unity-e2e-scenario-26y07m20d)

<!-- TODO: unity-e2e-scenario の記事も同時公開するか確認。しないなら上のカードを外す -->

困っている点としては、コマンドが 150 を超えると名前の付け方 (`Game/` `State/` `Debug/` ...) がプロジェクトごとにぶれてくることです。命名規約をライブラリ側の skill に入れるか検討しています。

### liminal-cli: LiminalPalette を叩く CLI

@[card](https://github.com/void2610/liminal-cli)

#### 概要

LiminalPalette の HTTP API をラップした Rust 製のシングルバイナリです。Unity のメニュー `Tools > LiminalPalette > Install CLI...` から入ります。

#### 使い方

```bash
liminal exec "Player/Health/Set" value=50   # コマンドを 1 つ実行
liminal run "Combat/*"                       # シナリオを glob で一括実行
liminal test editmode                        # Unity Test Runner を回して結果を待つ
liminal test playmode --filter 'Combat.*'
```

#### 所感

目立たない機能ですが、一番効果が大きかったのは `liminal test` でした。uloop のテスト実行は時間の上限があって PlayMode 全件が回し切れなかったのですが、`liminal test` はポーリング型なので分割せずに全件流せます。
もともとパッケージに Python 製の CLI を同梱していたのですが、手元の Python のバージョン違いで動かない事故があり、シングルバイナリに作り直しました。

### noema: UI を「意味」で触るテストライブラリ

@[card](https://github.com/void2610/noema)

#### 概要

uGUI の UI を、座標やピクセルではなく「role (Button / Textbox / ...) と安定 ID」で観測・操作するライブラリです。ID は View の `[SerializeField]` フィールド名から自動で決まり (`TitleView/startButton` のような形)、クリックは EventSystem の実 Raycast を通すので、「ボタンが別の UI に隠れていて押せない」もテスト失敗として出ます。

LiminalPalette が入っていると `Ui/Click` / `Ui/Text` / `Ui/Visible` などのコマンドが自動で追加されるので、シナリオの中からそのまま使えます。

#### 使い方

よく使っているのは、クリックを「成功するまでポーリングする」ヘルパーにする書き方です。フェードや演出の途中はクリックが失敗するので、**クリックの成功待ちがそのまま「入力が解禁されるまで待つ」を兼ねる**のがポイントです。

```csharp
// 実 Raycast クリックを成功までポーリングする (演出中の失敗が入力解禁待ちを兼ねる)
static ScenarioStep Click(string id, float timeoutSeconds = 8f) =>
    ScenarioStep.AssertCommandEventually("Ui/Click", new() { ["id"] = id }, $"clicked: {id}", timeoutSeconds);

yield return Click("TitleView/startButton");
yield return ScenarioStep.AssertCommandEventually("Ui/Visible", new() { ["id"] = "MenuView/root" }, "true", 5f);
```

#### 所感

これを入れる前は、テストのためにエージェントが View に `public void ClickStartForDebug()` のような口をどんどん足してしまうのが悩みでした。
今は CLAUDE.md に「UI の観測・操作のために View / Presenter へ public を足さない。読めなければ noema を拡張する」と書いていて、本番コードがテスト都合で汚れなくなりました。UI の多いプロジェクトでは、シナリオ中の `Ui/*` の呼び出しが 300 近くになっています。

### uloop と LiminalPalette と noema の住み分け

3 つとも「AI に Unity を触らせる道具」なので混ざりやすく、住み分けを skill に明文化しています。

| やりたいこと | 使うもの |
| --- | --- |
| コンパイル / ログ / シーン構造 / スクショ / Editor API | uloop |
| ゲームの状態を変える・読む、回帰テスト | LiminalPalette (`[LiminalCommand]` / `[LiminalScenario]`) |
| UI を押す・UI の表示を確かめる | noema (`Ui/*` コマンド) |
| テスト実行 | `liminal test` |

## 機能ライブラリ

検証系ほど本題ではないので、ここは短めに書きます。

### arinn: フォーカスとゲームパッド操作

@[card](https://github.com/void2610/arinn)

個人的にはこの 1 年で作ったものの中で**一番の発明**だと思っているのがこれです。ナビゲーションの設定をコードで宣言的に書けるので、AI との相性もいいです。

#### 背景

uGUI のゲームパッド / キーボード操作にはずっと悩まされてきました。

- 標準の Navigation は Selectable の位置関係から自動で計算されるので、ウィンドウを重ねると背面のボタンにフォーカスが抜けていく
- ウィンドウを閉じるとフォーカスの行き先がなくなり、パッドで何も操作できなくなる
- その場しのぎに `Navigation` を手で配線したり `SetSelectedGameObject` を書き足したりして、プロジェクトごとに毎回違うパッチが積み上がる

#### 設計

arinn はこれを「その場で直す」のをやめて、先に**不変条件**を決めるところから作りました。

- フォーカスは借りたら返す (ウィンドウを開くときに預かり、閉じたら元の場所に返す)
- 方向入力はいま開いている一番手前の画面の中だけで解決する
- フォーカスは常にどこかにある

この 3 つをライブラリが守ってくれるので、ゲーム側は「画面を開く・閉じる」を書くだけで済みます。仮想カーソルなどもここに入れています。名前は古ノルド語の「炉床」で、ラテン語の *focus* の元の意味 (炉、かまど) と同じです。

#### 所感

入れてから、ゲームパッドで「フォーカスが迷子になる」系のバグをほとんど見なくなりました。毎回いちばん最後に回して、いちばん時間がかかっていた部分がまるごとなくなったので、体感の効果は検証系のツールと同じくらい大きいです。
AI との関係でいうと、「重なって開く画面は必ず arinn の `WindowBase` で開閉する」を CLAUDE.md のルールにしておくだけで、エージェントが書いた UI もそのままゲームパッドで動くようになる、というおまけもあります。

<!-- TODO: 実際に一番困ったエピソード (どのゲームでどう壊れたか) があれば足すと熱が伝わる -->

### cinematic-effect: 演出をコードから宣言的に

@[card](https://github.com/void2610/cinematic-effect)

#### 概要

フェード / フラッシュ / レターボックス / カメラシェイク / 放射ブラーなどの演出を、UniTask ベースのメソッドチェーンで書けるライブラリです。オーバーレイ Canvas や PostProcess Volume は初回再生時に自動生成されるので、シーンへの事前配置がいりません。

#### 所感

「事前配置不要」は AI Agent との相性を意識した設計で、シーンや Prefab をいじらずコードだけで演出を足せるので、エージェントに頼みやすくなりました。

### novel-kit: ノベルパートの共通基盤

@[card](https://github.com/void2610/novel-kit)

#### 概要

VContainer + VitalRouter.MRuby を前提にしたノベルゲームライブラリです。いくつかのプロジェクトやゲームジャム作品でそれぞれ書いていたノベル機能を 1 つにまとめている途中で、API はまだ流動的です。

#### 所感

<!-- TODO: 所感を書く -->

## エージェントハーネス

ここまでのライブラリを、AI Agent が迷わず使えるようにするための「指示」の層です。

### CLAUDE.md (と AGENTS.md)

#### 書いていること

各プロジェクトの CLAUDE.md にはだいたい次のことを書いています。

- 開発ワークフロー (上に載せた 7 ステップ)
- アーキテクチャと asmdef の依存の向き
- 設計原則 (View だけ MonoBehaviour、UI は Prefab で作る、乱数は専用のマネージャー経由 ...)
- 自作ライブラリはオーナー自身が開発しているので、不足があればクライアント側で回避する前にライブラリ側の修正を検討すること

`AGENTS.md` は `CLAUDE.md` への symlink にしていて、Codex など他のエージェントでも同じ指示が読まれるようにしています。

#### 所感

一番効果があったのは最後の「自作ライブラリなので本体を直す選択肢を検討しろ」でした。これを書く前は、LiminalPalette に機能が足りないとエージェントがゲーム側に回避コードを積み上げてしまっていました。

### unity-standards plugin: プロジェクト横断の skill

#### 構成

unity-coding-standards リポジトリは Claude Code の plugin marketplace も兼ねていて、各プロジェクトの `.claude/settings.json` で有効化しています。

```json
{
  "enabledPlugins": {
    "unity-standards@void2610-unity": true
  }
}
```

中身の skill はこの 6 つです。

| skill | 内容 |
| --- | --- |
| `unity-coding-standards` | アナライザーで強制している規約の説明 |
| `liminal-palette-guide` | LiminalPalette をいつ・どう使うか。検証をシナリオとして残すルール |
| `uloop-guide` | uloop をいつ・どう使うか。使ってはいけない uloop skill の一覧 |
| `prefab-view` | UI の View を Prefab + `[SerializeField]` で作る手順 |
| `unity-automation-unblock` | Unity のダイアログで自動操作が止まったとき、人間にクリックを頼まずコードで解消する方法 |
| `submodule-workflow` | 自作ライブラリ (サブモジュール) を直すときの Git の手順 |

`liminal-*` / `uloop-*` の skill 本体 (コマンドの叩き方) は各パッケージが同梱・配布し、plugin 側は「いつ・どう使うか」の**運用方針だけ**を持つ、という切り分けにしています。

#### 所感

以前は各プロジェクトの `.claude/skills/` にコピーしていて、直すたびに全プロジェクトへ配り直す必要がありました。plugin にしてからは 1 か所直せば済みます。
`unity-automation-unblock` は地味ですが重要で、「The open scene(s) have been modified externally」のようなダイアログでメインスレッドが止まり、uloop から応答が返ってこなくなる事故への対処をまとめています。

### hook: 長いコマンドを止める

#### 仕組み

Bash の実行前に走る PreToolUse hook で、「5 分を超えうるコマンド」を止めています。

- ツールの timeout が 5 分を超えている
- `uloop` / `run-format.sh` / `git push` などを `timeout` で包まずに呼んでいる

のどちらかに当たると、エージェントに「直してからやり直せ」と返します。

#### 所感

返ってこないフォーマッタを 40 分近く待ち続けたことがあって入れました。CLAUDE.md に「timeout で包め」と書くだけでは守られなかったので、ここも「文章で頼むより機械で止める」です。

### プロジェクト固有の skill

共通 plugin とは別に、プロジェクトに固有の skill も置いています。例えば、

- 自動プレイとバランス調整 (上で書いた「遊ぶ役」と「調整役」)
- プロジェクトのテスト方針に沿って単体テストを書く skill
- テスト対象のコードをわざと壊して、テストが検出できるかを確かめる mutation test の skill

あたりです。

<!-- TODO: mutation-test の所感があれば -->

### Quartetto: 複数エージェントへの作業の割り振り

最近は、1 つの Claude Code セッションに張り付いて会話しながら作業するのではなく、**指揮役 (Conductor) の Claude に頼んで、複数の作業役 (Worker) に並列で作業を配ってもらう**形に移りつつあります。そのための仕組みを Quartetto という名前で自作しています (いまは非公開です)。

#### 発想

発想の柱は 3 つです。

- マシンリソースと API リソースの抽象化: どのマシンで動かすか、どのアカウントや API の枠を使うかを、人間が毎回考えなくていいようにする。タスクは空いているマシンの Worker に自動で配られる
- 複数プロジェクトの一元管理: 並行して進めている複数の Unity プロジェクトのタスク・PR・判断待ちを、1 か所でまとめて見られるようにする
- エージェントのマイクロマネジメントの委譲: 「このファイルを読んで、次はこれをして」という細かい指示出しは Conductor に任せ、人間は「何をしたいか」を伝えることと判断だけに集中する

#### 使い方

使うときの流れは次のとおりです。

- 人間はスマホの画面から Conductor とだけ話す
- Conductor が依頼をタスクに分け、空いているマシンの Worker に配る
- Worker はタスクごとに `work/tsk_<ID>` ブランチを切って PR を出し、PR とタスクは自動で結びつけられる
- 人間に判断が要るものだけが「判断のカード」として画面に出てくる

#### 所感

<!-- TODO: 所感を書く。例: Unity のエディタは 1 台で 1 プロジェクトしか開けないので、並列化の単位は「マシン × プロジェクト」になる、など -->

## CI

最後に CI です。地味ですが、エージェントに任せる量が増えるほど大事になる部分だと思っています。

エージェントの作業は最終的にすべて PR として届くので、**「CI が通っている」ことが人間がレビューを始める前提**になります。ローカルでエージェントに「確認しました」と言われても、CI が赤ければ見ません。

#### ワークフロー

どのプロジェクトも unity-coding-standards の reusable workflow を呼んでいます。

- Format: `run-format.sh --verify-no-changes`。アナライザーの規約違反もここで失敗する
- Test: self-hosted の Mac ランナーで EditMode / PlayMode テスト。PlayMode には LiminalScenario を回すランナーが含まれるので、エージェントが増やしたシナリオがそのまま CI でも回る
- PR Preview: WebGL で出すプロジェクトでは PR ごとに WebGL ビルドを作ってプレビュー URL を出す。マージ前に実際に遊んで確かめられる
- Steam Deploy: 手動実行で Steam にアップロード

#### 所感

「検証の道具」「機械で止める規約」「エージェントが増やしたシナリオ」が、最後に全部ここに集まってくる、という位置づけです。CI が信用できるから、エージェントの PR を細かく読まずに済む部分が増えました。
困っている点は Unity ならではで、LiminalPalette の UI Toolkit のテストが graphics device を要求するので `-nographics` を外せる self-hosted ランナーが必要になり、GitHub-hosted の Linux では回せないテストがあります。

<!-- TODO: CI まわりで実際に助かったエピソードがあれば足す -->

## おわりに

まとめると、AI Agent と Unity 開発をするうえで効果があったのは次の 3 つでした。

1. AI が自分で動作確認できる道具を用意する (uloop / LiminalPalette / noema / liminal-cli)
2. 規約は文章で頼むより機械で止める (アナライザー / hook / CI)
3. 共通のものは 1 か所に集めて配る (サブモジュール / plugin / reusable workflow)

特に 1 つ目の中心にある LiminalPalette については、設計思想や API を別記事で詳しく書いているので、よければあわせて読んでみてください。

@[card](https://zenn.dev/void2610/articles/liminal-palette-26y07m20d)

明日の記事は 〇〇 さんです。<!-- TODO -->
