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
その過程で、自作ライブラリ・サブモジュール・Claude Code の skill / plugin / hook・ブランチ運用などが少しずつ積み上がり、気づけば「Unity 開発用のエージェントハーネス」と呼べるくらいの構成になりました。

この記事では、いま実際に開発している 3 つのプロジェクトで使っている道具を、

- どういう名前で
- どうやって導入していて
- 何に使っているか
- 使ってみてどうか (所感)

の形で、1 つずつ短く紹介します。1 つ 1 つを深掘りするというより、「全体としてこう組んでいる」というカタログ的な記事です。

対象にしたのは次の 3 プロジェクトです。

| プロジェクト | ジャンル | 規模感 |
| --- | --- | --- |
| 庭小人の庭 | アイソメトリックのタクティクス + デッキ構築ローグライク | 一番大きい。EditMode テスト 500 件超 |
| カラリコ (Color Recollection) | ノベル + パズル | WebGL / Steam |
| particle-culture (仮) | 2D の粒子生命を品種改良する cozy ゲーム | GPU シミュレーション中心。新しめ |

## 全体像

先に全体の地図を置いておきます。

| 層 | 名前 | 導入方法 | 一言で |
| --- | --- | --- | --- |
| 土台 | my-unity-template | UPM | 新規プロジェクトのワンクリック初期化 |
| 土台 | my-unity-utils | Git サブモジュール + symlink | 汎用スクリプト集 |
| 土台 | my-unity-settings | Git サブモジュール + symlink | ゲーム内設定画面 |
| 規約 | unity-coding-standards | Git サブモジュール | Roslyn アナライザー + CI + Claude Code plugin |
| 知識 | okf-conventions | Git サブモジュール | `Knowledge/` 知識ベースの規約 |
| 検証 | uLoopMCP (uloop) | UPM | AI から Unity Editor を操作する |
| 検証 | **LiminalPalette** | UPM | ゲームが公開するデバッグコマンド / E2E シナリオ |
| 検証 | liminal-cli | 単体バイナリ | LiminalPalette の CLI |
| 検証 | noema | UPM | uGUI を「意味」で操作・観測する UI テスト |
| 機能 | arinn | UPM | uGUI のフォーカス / ゲームパッド操作 |
| 機能 | cinematic-effect | UPM | コードから宣言的に演出を再生 |
| 機能 | novel-kit | UPM | ノベルパートの共通基盤 |
| ハーネス | CLAUDE.md / skill / hook | リポジトリにコミット | エージェントへの作業ルール |
| ハーネス | Quartetto | 別リポジトリ | 複数エージェントへの作業の割り振り |

`my-unity-` で始まるものは古くからある「自分用の道具箱」、カタカナっぽい名前 (LiminalPalette / noema / arinn) は AI Agent と開発するようになってから作ったもの、とだいたい分かれています。

## 土台: テンプレートとサブモジュール

### my-unity-template — 新規プロジェクトの初期化

@[card](https://github.com/void2610/my-unity-template)

UPM で入れると `Tools > Unity Template` メニューが生え、ボタン 1 つで

- よく使うパッケージ (R3 / UniTask / VContainer / LitMotion / uLoopMCP / LiminalPalette / noema など) の追加
- フォルダ構成の作成
- 下で紹介するサブモジュールの追加と symlink 作成

までやってくれます。入れるパッケージは `template-config.json` に並べてあるだけなので、使うライブラリが増えたらここに 1 行足します。

**所感**: ゲームジャム (unity1week など) で 1 時間目から本題に入れるのが一番の効用です。逆に、既存プロジェクトの移行は対象外にしています (やろうとすると考えることが多すぎる)。

### my-unity-utils / my-unity-settings — サブモジュール + symlink

@[card](https://github.com/void2610/my-unity-utils)

汎用スクリプト集 (`SeManager` / `BgmManager` / `RandomManager` / カメラ / シーン遷移 / 拡張メソッド ...) と、ゲーム内設定画面のシステムです。
どちらもリポジトリ直下に Git サブモジュールとして置き、`Assets/Scripts/Utils` と `Assets/Scripts/SettingsSystem` から symlink で参照しています。

```text
project/
├── my-unity-utils/            ← submodule
├── my-unity-settings/         ← submodule
└── Assets/Scripts/
    ├── Utils -> ../../my-unity-utils
    └── SettingsSystem -> ../../my-unity-settings
```

UPM ではなくサブモジュールにしている理由は、**利用側プロジェクトで動かしながらその場でライブラリを直せる**からです。詳しくは以前の記事に書きました。

@[card](https://zenn.dev/void2610/articles/git-submodule-26y02m12d)

**所感**: AI Agent と組み合わせると、この「その場で直せる」がかなり効きます。
CLAUDE.md に「汎用機能を書く前に `my-unity-utils` を grep しろ」「引数が足りなければクライアント側で回避せずライブラリを拡張しろ」と書いておくと、エージェントが勝手にライブラリを育ててくれます (`SeManager.PlaySeLoop` の `count` 引数などはこれで増えました)。
一方で「ゲーム固有のものを汎用ライブラリに混ぜない」はレビューで見ないと崩れるので、そこは人間の仕事として残っています。

### unity-coding-standards — 規約・CI・Claude Code plugin の配布元

@[card](https://github.com/void2610/unity-coding-standards)

もともとはコーディング規約を配るためのリポジトリでしたが、いまは「全プロジェクト共通のもの」を何でも置く場所になっています。

- **カスタム Roslyn アナライザー** (`VUA1001`〜`VUA4001`): `[SerializeField]` への防御的 null チェック禁止、C# の `event` 禁止 (R3 の `Subject<T>` を使う)、`StartCoroutine` 禁止、メンバー宣言順など
- **`run-format.sh`**: アナライザー + `dotnet format` をまとめて流すスクリプト。CI では `--verify-no-changes`
- **reusable workflow**: フォーマット検証・Unity テスト (self-hosted の Mac ランナー)・WebGL ビルド・Steam デプロイ。各プロジェクトからは `uses: void2610/unity-coding-standards/.github/workflows/xxx.yml@main` で呼ぶだけ
- **Claude Code plugin (`unity-standards`)**: プロジェクト横断の skill をまとめたもの (後述)

アナライザーの作り方は別記事にしています。

@[card](https://zenn.dev/void2610/articles/csharp-analyzer-26y02m12d)

**所感**: AI Agent に規約を守らせるには、文章で頼むより**機械で落とす**のが一番確実でした。CLAUDE.md には「フォーマッタの出力を末尾のサマリだけで判断せず、`warning` / `VUA` の行が残っていないか全文を見ろ」とまで書いています (サマリだけ見て「OK です」と言われることが何度もあったため)。
reusable workflow を `@main` 参照にしているので、直した瞬間に全プロジェクトの CI が変わります。便利ですが、破壊的変更をすると全部同時に壊れるので input は追加だけにしています。

### okf-conventions — `Knowledge/` 知識ベース

`Knowledge/` ディレクトリに、調査結果・採用 / 見送りの判断・設計の Why を Markdown で溜めています。形式は OKF (Open Knowledge Format) で、その**規約だけ**をサブモジュールで配り、**中身は各プロジェクトのリポジトリにコミット**する、という分け方です。

CLAUDE.md には「調査の結論や設計上の Why は、指示を待たず `Knowledge/` に書く」と書いています。

**所感**: particle-culture の `Knowledge/systems/dev-tooling.md` は 300 行を超えていて、「ブランチを切り替えたら uloop が返らなくなる原因と対処」「ドメインリロードを数十回重ねるとエディタが落ちる」のような、エージェントが自分で踏んで自分で書いたハマりどころの集積になっています。次のセッションのエージェントが同じ穴に落ちなくなるのが一番の価値です。
ただし放っておくと冗長に膨らむので、ときどき人間が読んで整理する必要があります。

## 検証: AI が自分で動作確認するための道具

ここがこの記事の中心です。「AI にコードを書かせる」のはもう普通になったので、ボトルネックは**書いたものが実際のゲームで動くかの確認**に移っています。そのための道具を 4 つ使っています。

### uLoopMCP (uloop) — Unity Editor のリモコン

@[card](https://github.com/hatayama/uLoopMCP)

hatayama さんの uLoopMCP です。CLI (`uloop`) + Agent Skills の構成で、エージェントからコンパイル・ログ取得・シーン階層の取得・スクリーンショット・Play モード切替・Editor API の動的実行 (`execute-dynamic-code`) などができます。

うちのプロジェクトの CLAUDE.md の開発ワークフローは、どれもだいたいこの形です。

```markdown
1. コードを変更する
2. `uloop compile` でコンパイルし、`uloop get-logs --log-type Error` でエラーが無いことを確認する
3. ロジック変更があれば `liminal test editmode` (必要なら `liminal test playmode`) を回す
4. `./unity-coding-standards/scripts/run-format.sh` を実行する
5. 出力は末尾サマリだけで判断せず全文を確認する
6. 見た目に関わる変更は Play 中に `uloop screenshot` で確認する
7. 結果をユーザーに報告する
```

**所感**: これが無いと始まらない、という位置づけです。特に `execute-dynamic-code` で Editor API を直接叩けるのが強力で、particle-culture ではシーンをコード (`SceneBuilder`) で生成しているので、シーン構成の変更もエージェントだけで完結します。
一方で、使わないと決めている機能もあります。

- `uloop run-tests`: 実行時間の上限があり、`EditorSettings` に差分も出るため、テストは後述の `liminal test` に寄せた
- `simulate-mouse` / `record-input` 系でのゲーム動作確認: その場限りで消えてしまうので、ランタイムの確認は LiminalPalette に寄せた

### LiminalPalette — ゲームが自分で公開する操作 / 観測 API

@[card](https://github.com/void2610/liminal-palette)

自作のデバッグコンソール兼コマンド実行ライブラリです。`[LiminalCommand]` を付けたメソッドが、人間向けのコマンドパレット (`Cmd/Ctrl + K`) と AI 向けの HTTP API の両方から叩けるようになり、`[LiminalScenario]` でコマンド列 + assert を E2E テストとして残せます。

ライブラリ自体の詳細は別記事にまとめたので、ここでは**実際どのくらい使っているか**だけ書きます。

@[card](https://zenn.dev/void2610/articles/liminal-palette-26y07m20d)

| プロジェクト | `[LiminalCommand]` | `[LiminalObservableField]` | シナリオ |
| --- | --- | --- | --- |
| 庭小人の庭 | 158 | 16 | 201 |
| カラリコ | 171 | 6 | 136 |
| particle-culture | 81 | 4 | 26 |

<!-- 数値は 2026-12-09 時点の main を grep したもの。公開前に取り直す -->

使い方のパターンはプロジェクトごとに少しずつ違います。

- **庭小人の庭**: `[LiminalScenario]` を継承した `[MainSceneScenario]` を作り、「MainScene をロード → ワールドマップに着くまで待つ → `Run/StartNew`」をシナリオ共通の前準備にしています。シナリオは PlayMode テストの薄いランナーから回り、CI でも走ります
- **カラリコ**: ノベル + パズルなので、「Day1 の特定のステップへ飛ぶ → パズルを解く → 次の画面に進んだことを確かめる」のようなシナリオが中心です
- **particle-culture**: `liminal run "Loop/*"` で基礎ループ (交配 → 子が生まれる → 系統が増える) の回帰を確認しています。シミュレーション自体の評価は別の計測ツールでやっていて、LiminalPalette はゲームの流れの確認に絞っています

さらに庭小人の庭では、`Agent/StartRun` / `Agent/Observe` / `Agent/Act` という**AI がゲームを 1 ラン遊ぶための API** を LiminalPalette のコマンドとして生やしています。

- `autoplay` skill: Claude が「初めて遊ぶ勝ちたいプレイヤー」として 1 ラン遊び、プレイメモを残す
- `balance-iterate` skill: 別の Claude が「調整役」としてプレイメモと分析ログを読み、敵のステータスや配置を直して PR にする

「量はボット、質は LLM、判断は人」という分担で、まだ実験段階ですが、デバッグコマンドがそのままエージェント用のゲーム API になるのは LiminalPalette を作ってよかった点の 1 つです。

**所感**: 3 プロジェクトとも「動作確認したらシナリオに落とす」というルールを CLAUDE.md に書いているので、エージェントに作業を任せるほどシナリオが増えていきます。運用の詳細はこちらの記事に書きました。

@[card](https://zenn.dev/void2610/articles/unity-e2e-scenario-26y07m20d)

<!-- TODO: unity-e2e-scenario の記事も同時公開するか確認。しないなら上のカードを外す -->

困っている点としては、コマンドが 150 を超えると名前の付け方 (`Game/` `State/` `Debug/` ...) がプロジェクトごとにぶれてくることです。命名規約をライブラリ側の skill に入れるか検討しています。

### liminal-cli — LiminalPalette を叩く CLI

@[card](https://github.com/void2610/liminal-cli)

LiminalPalette の HTTP API をラップした Rust 製のシングルバイナリです。Unity のメニュー `Tools > LiminalPalette > Install CLI...` から入ります。

```bash
liminal exec "Game/Breed"                  # コマンドを 1 つ実行
liminal --mode runtime run "Loop/*"         # シナリオを glob で一括実行
liminal test editmode                       # Unity Test Runner を回して結果を待つ
liminal test playmode --filter 'Battle.*'
```

**所感**: 地味に一番効いたのが `liminal test` でした。uloop のテスト実行は時間の上限があって PlayMode 全件が回し切れなかったのですが、`liminal test` はポーリング型なので分割せずに全件流せます。
もともとパッケージに Python 製の CLI を同梱していたのですが、手元の Python のバージョン違いで動かない事故があり、シングルバイナリに作り直しました。

### noema — UI を「意味」で触るテストライブラリ

@[card](https://github.com/void2610/noema)

uGUI の UI を、座標やピクセルではなく「role (Button / Textbox / ...) と安定 ID」で観測・操作するライブラリです。ID は View の `[SerializeField]` フィールド名から自動で決まり (`TitleView/startButton` のような形)、クリックは EventSystem の実 Raycast を通すので、「ボタンが別の UI に隠れていて押せない」もテスト失敗として出ます。

LiminalPalette が入っていると `Ui/Click` / `Ui/Text` / `Ui/Visible` などのコマンドが自動で生えるので、シナリオの中からそのまま使えます。

カラリコのシナリオでは、クリックを「成功するまでポーリングする」ヘルパーにして使っています。フェードや演出の途中はクリックが失敗するので、**クリックの成功待ちがそのまま「入力が解禁されるまで待つ」を兼ねる**のがポイントです。

```csharp:ScenarioFragments.cs (カラリコ)
// 実 Raycast クリックを成功までポーリングする (フェード/演出中の失敗が入力解禁ゲートを兼ねる)
public static ScenarioStep ClickStep(string id, string description, float timeoutSeconds = 8f) =>
    ScenarioStep.AssertCommandEventually("Ui/Click", Args("id", id), $"clicked: {id}", timeoutSeconds, description);

// ノベル本文中のキーワードリンクを実入力で押す (本文に表示されている語だけが押せる)
public static ScenarioStep ClickNovelKeyword(string keywordId) =>
    ScenarioStep.AssertCommandEventually("Ui/ClickLink", Args("id", "NovelView/bodyText", "linkId", $"kw:{keywordId}"),
        $"clicked: NovelView/bodyText#kw:{keywordId}", 6f, $"本文キーワード {keywordId} 実クリック");
```

```csharp
yield return ClickStep("HamburgerButtonView/menuButton", "☰ を実クリック");
yield return ScenarioStep.AssertCommandEventually("Ui/Interactable", Args("id", "CharacterDetailView/backButton"), "true", 6f, "書類の操作解禁待ち");
```

**所感**: これを入れる前は、テストのためにエージェントが View に `public void ClickStartForDebug()` のような口をどんどん足してしまうのが悩みでした。
今は CLAUDE.md に「UI の観測・操作のために View / Presenter へ public を足さない。読めなければ noema を拡張する」と書いていて、本番コードがテスト都合で汚れなくなりました。カラリコでは `Ui/*` の呼び出しがシナリオ中に 300 近くあります。

### (補足) uloop と LiminalPalette と noema の住み分け

3 つとも「AI に Unity を触らせる道具」なので混ざりやすく、住み分けを skill に明文化しています。

| やりたいこと | 使うもの |
| --- | --- |
| コンパイル / ログ / シーン構造 / スクショ / Editor API | uloop |
| ゲームの状態を変える・読む、回帰テスト | LiminalPalette (`[LiminalCommand]` / `[LiminalScenario]`) |
| UI を押す・UI の表示を確かめる | noema (`Ui/*` コマンド) |
| テスト実行 | `liminal test` |

## 機能ライブラリ

検証系ほど本題ではないので、ここは短めに。

### arinn — フォーカスとゲームパッド操作

@[card](https://github.com/void2610/arinn)

uGUI のフォーカスとナビゲーションを管理するライブラリです。ウィンドウを開くときにフォーカスを預かり、閉じたら返す、方向入力はいま開いている画面の中だけで解決する、仮想カーソル、などを担当します。名前は古ノルド語の「炉床」で、ラテン語の *focus* の元の意味と同じです。

**所感**: Steam で出すとゲームパッド対応は避けられず、毎回プロジェクトごとに書いては壊していたのを、不変条件 (「フォーカスは借りたら返す」「フォーカスは常にどこかにある」など) を README に書いた上でライブラリに切り出しました。カラリコでは「重なって開く画面は必ず arinn の `WindowBase` で開閉する」をルールにしています。

### cinematic-effect — 演出をコードから宣言的に

@[card](https://github.com/void2610/cinematic-effect)

フェード / フラッシュ / レターボックス / カメラシェイク / 放射ブラーなどの演出を、UniTask ベースのメソッドチェーンで書けるライブラリです。オーバーレイ Canvas や PostProcess Volume は初回再生時に自動生成されるので、シーンへの事前配置がいりません。

**所感**: 「事前配置不要」は AI Agent との相性を意識した設計で、シーンや Prefab をいじらずコードだけで演出を足せるので、エージェントに頼みやすくなりました。

### novel-kit — ノベルパートの共通基盤

@[card](https://github.com/void2610/novel-kit)

VContainer + VitalRouter.MRuby を前提にしたノベルゲームライブラリです。カラリコや過去のゲームジャム作品でそれぞれ書いていたノベル機能を 1 つにまとめている途中で、API はまだ流動的です。

**所感**: <!-- TODO: 所感を書く -->

## エージェントハーネス

ここまでのライブラリを、AI Agent が迷わず使えるようにするための「指示」の層です。

### CLAUDE.md (と AGENTS.md)

各プロジェクトの CLAUDE.md には、だいたい次のことを書いています。

- 開発ワークフロー (上に載せた 7 ステップ)
- アーキテクチャと asmdef の依存の向き
- 設計原則 (View だけ MonoBehaviour、UI は Prefab で作る、乱数は `RandomManager` 経由 ...)
- 自作ライブラリはオーナー自身が開発しているので、不足があればクライアント側で回避する前にライブラリ側の修正を検討すること

`AGENTS.md` は `CLAUDE.md` への symlink にしていて、Codex など他のエージェントでも同じ指示が読まれるようにしています。

**所感**: 一番効いたのは最後の「自作ライブラリなので本体を直す選択肢を検討しろ」でした。これを書く前は、LiminalPalette に機能が足りないとエージェントがゲーム側に回避コードを積み上げてしまっていました。

### unity-standards plugin — プロジェクト横断の skill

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
| `submodule-workflow` | 自作ライブラリを直すときの Git 運用 (後述) |

`liminal-*` / `uloop-*` の skill 本体 (コマンドの叩き方) は各パッケージが同梱・配布し、plugin 側は「いつ・どう使うか」の**運用方針だけ**を持つ、という切り分けにしています。

**所感**: 以前は各プロジェクトの `.claude/skills/` にコピーしていて、直すたびに全プロジェクトへ配り直す必要がありました。plugin にしてからは 1 か所直せば済みます。
`unity-automation-unblock` は地味ですが重要で、「The open scene(s) have been modified externally」のようなダイアログでメインスレッドが止まり、uloop が無言で返らなくなる事故への対処をまとめています。

### hook — 長いコマンドを止める

particle-culture では、Bash の実行前に走る PreToolUse hook で「5 分を超えうるコマンド」を止めています。

- ツールの timeout が 5 分を超えている
- `uloop` / `run-format.sh` / `git push` などを `timeout` で包まずに呼んでいる

のどちらかに当たると、エージェントに「直してからやり直せ」と返します。

**所感**: 返ってこないフォーマッタを 40 分近く待ち続けたことがあって入れました。CLAUDE.md に「timeout で包め」と書くだけでは守られなかったので、ここも「文章で頼むより機械で止める」です。

### プロジェクト固有の skill

共通 plugin とは別に、プロジェクトに固有の skill も置いています。庭小人の庭だと、

- `autoplay` / `balance-iterate`: 上で書いた自動プレイとバランス調整
- `generate-unit-test`: プロジェクトのテスト方針に沿って単体テストを書く
- `mutation-test`: テスト対象のコードをわざと壊して、テストが検出できるかを確かめる

あたりです。

<!-- TODO: mutation-test の所感があれば -->

### Quartetto — 複数エージェントへの作業の割り振り

<!-- TODO: 非公開リポジトリなので、どこまで書くか判断する。書かないならこの節ごと削除 -->

最近は、1 つの Claude Code セッションと会話しながら作業するのではなく、**指揮役 (Conductor) の Claude に頼んで、複数の作業役 (Worker) に並列で作業を配ってもらう**形に移りつつあります。そのための仕組みを Quartetto という名前で自作しています。

- 人間はスマホの画面 (Console) から Conductor とだけ話す
- Conductor が依頼をタスクに分け、空いているマシン (Mac 2 台と Windows) の Worker に配る
- Worker はタスクごとに `work/tsk_<ID>` ブランチを切って PR を出し、PR とタスクは Hub (Cloudflare Workers) が自動で結びつける
- 人間に判断が要るものだけが「判断のカード」として画面に出てくる

**所感**: <!-- TODO: 所感を書く。例: Unity のエディタは 1 台で 1 プロジェクトしか開けないので、並列化の単位は「マシン × プロジェクト」になる、など -->

## ブランチ運用

### ブランチ名

ブランチ名は prefix で種類を分けています。

| prefix | 用途 |
| --- | --- |
| `feat/` `fix/` `refac/` `test/` `chore/` `ci/` `docs/` | 人間 or エージェントが切る通常の作業ブランチ |
| `claude/` | Claude Code on the web (クラウドのセッション) が切ったブランチ |
| `work/tsk_<ID>` | Quartetto の Worker が切ったブランチ |

particle-culture のように見た目を何案も試す時期は、`look/eyes-front` / `look/eyes-head` のように案ごとにブランチを切って並べて比べることもあります。

**所感**: ブランチ名を見るだけで「誰 (どの仕組み) が切ったか」が分かるのが便利です。
Unity 特有の落とし穴として、ブランチを切り替えると開いているシーンがディスク上で書き換わり、Unity が確認ダイアログを出して uloop が返らなくなる、というのがあります。対処は上の `unity-automation-unblock` skill に入れてあります。

### 自作ライブラリを直すときの Git 運用

ライブラリとゲーム本体の 2 リポジトリにまたがる変更は、`submodule-workflow` skill で次のように決めています。

1. ライブラリ側には PR を作らず、main に直接反映する
2. レビュー対象の PR は**利用側プロジェクトに 1 本だけ**出す。中身は「サブモジュールのポインタ更新 (or `manifest.json` の `#<SHA>` 更新) + 利用側の追随変更」
3. ポインタは必ず main 上のコミットを指す (ブランチ上の SHA を指すと、ブランチを消したときに宙に浮く)
4. ポインタ更新のコミットに無関係なファイルを巻き込まない (`git add .` 禁止)

理由は、ライブラリ単体ではコンパイルもテストもできず、レビューしても意味がないからです。**検証できる単位 = 利用側のポインタ更新 PR** と割り切っています。

UPM の git パッケージも、`#<SHA>` でピン留めしているもの (cinematic-effect / arinn / novel-kit など) は manifest の SHA 更新を同じ扱いにしています。

**所感**: エージェントに 2 リポジトリまたぎの変更を任せると、ライブラリ側と利用側の両方に PR を出して、どちらを先にマージするかで詰まることがよくありました。「PR は利用側に 1 本」と決めてからはほぼ迷わなくなりました。

## CI

最後に CI です。どれも unity-coding-standards の reusable workflow を呼んでいます。

- **Format**: `run-format.sh --verify-no-changes`
- **Test**: self-hosted の Apple Silicon Mac ランナーで EditMode / PlayMode テスト。PlayMode には LiminalScenario を回すランナーが含まれるので、シナリオが CI でも回る
- **PR Preview** (カラリコ): PR ごとに WebGL ビルドを作ってプレビュー URL を出す
- **Steam Deploy**: タグや手動実行で Steam にアップロード

**所感**: LiminalPalette の UI Toolkit のテストが graphics device を要求するので、`-nographics` を外せる self-hosted ランナーにしています。GitHub-hosted の Linux では回せないテストがある、というのは Unity ならではのつらさです。

## おわりに

まとめると、AI Agent と Unity 開発をするうえで効いたのは次の 3 つでした。

1. **AI が自分で動作確認できる道具を用意する** (uloop / LiminalPalette / noema / liminal-cli)
2. **規約は文章で頼むより機械で止める** (アナライザー / hook / CI)
3. **共通のものは 1 か所に集めて配る** (サブモジュール / plugin / reusable workflow)

特に 1 つ目の中心にある LiminalPalette については、設計思想や API を別記事で詳しく書いているので、よければあわせて読んでみてください。

@[card](https://zenn.dev/void2610/articles/liminal-palette-26y07m20d)

明日の記事は 〇〇 さんです。<!-- TODO -->
