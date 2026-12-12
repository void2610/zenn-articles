---
title: "個人ゲーム開発のUnity × AI Agent環境を全部見せる(2026年版)"
emoji: "🧰"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Unity", "ClaudeCode", "AI", "ゲーム開発", "Git"]
published: false
---

こんにちは、void2610です。

この記事は[unity1week Team-Up!! Advent Calendar 2026](https://adventar.org/calendars/13162)の22日目の記事です。昨日の記事はシルバーサウンズさんでした。

@[card](https://adventar.org/calendars/13162)

<!-- TODO: 21日目の記事が公開されたらリンクを貼る-->

今年のアドカレは2枠あり、同じ日の[2枠目](https://adventar.org/calendars/13167)は幽霊文芸部員nonoko666さんの「初めてUnityで1weekに参加した感想」です。そちらもぜひ読んでみてください。

@[card](https://adventar.org/calendars/13167)

## はじめに

ここ1年ほど、Unityでのゲーム開発をClaude CodeなどのAI Agentと一緒に進めています。

この1年で、AIを使ったゲーム開発は大きく変わりました。

- 1年前: Claude Codeなどのエージェントが普及し始めたが、Unityでコンパイルし、コード変更を全て読んでゲームを実際に動かして確かめることは人間の仕事だった。
- いま: エージェントが自分でUnityを操作し、コンパイル・ログ確認・テスト・スクリーンショットまでこなす。ゲームを実際に動かして動作を自分で確かめるところまで来た。

それに合わせて人間の仕事も、1つのセッションに張り付いてコードを書かせるより、複数のエージェントに作業を並列で配り、何を作るかを決め、設計をレビューし、遊んで手触りを判断する方向にシフトしていきました。

コードを書く速さはもうボトルネックではなく、いかにエージェントにルールを守らせ続け、エージェントが自分で動作確認まで行う環境を作るか。にエンジニアの役割が変化した。
というのが実際にエンジニアとして働きながらも趣味でゲーム開発をしている私の実感です。

この記事では、私なりの「いかにエージェントにルールを守らせ続け、エージェントが自分で動作確認まで行う環境を作るか」の答えでもあり、今現在改善を続けている、普段のゲーム開発で使っているライブラリやツールを全て紹介します。

## 全体像

2026年12月時点で、自分がエージェントに作業を任せると、エージェントの作業は次の流れで進みます。

1. 指示書を読み、規約と確認の手順を把握する
2. コードを書く
3. Unityを操作してコンパイルし、エラーを確かめる
4. ゲームを実際に動かし、状態を読んだりUIを押したりして、変更した箇所の動作を確かめる
5. 確かめた手順を自動テストとして残す(作業を任せるほどテストが増えていく)
6. フォーマッタと静的解析で規約違反を確かめる
7. PRを出す
8. CIがテスト全件とフォーマットの検証を流す
9. 人間はCIが通ったものだけをレビューし、遊んで判断する

この流れで特に重要なのは、次の4つです。

- エージェントへの指示と、規約を機械的に守らせる仕組み
- エージェントが自分で動作確認するためのツール
- エージェントの実装をその場限りで終わらせないための考え方
- 複数のエージェントに作業を並列で配る仕組み

ここから先は上記の9工程の順番に沿って、関連するツール・ライブラリを1つずつ紹介していきます。気になるものだけ読んでください。

## 指示書を読む

エージェントは作業の最初に、プロジェクトに置いた指示書とskillを読み、規約と確認の手順を把握します。
AIがやってはいけないこと、守って欲しい手順はできる限り機械的に判定できる方法で縛るのが確実です。
最近は色々なAIエージェントが出てきていますが、Claude Codeはhooksやmods、plugin配布など様々なハーネス機能に早くから対応しているため、長らくClaude Codeをメインで使用しています。

### Claude Codeハーネス: CLAUDE.md / plugin / hook / skill

#### CLAUDE.md

各プロジェクトのCLAUDE.mdにはだいたい次のことを書いています。

- プロジェクト概要
- 開発時の流れ(上記の9工程)
- VContainerとR3を使ったMVPパターンについて
- 導入している外部/自作ライブラリ
- 自作ライブラリに足りないものがあれば、ライブラリ側を直してよいこと

#### unity-standards plugin

全Unityプロジェクトに共通するskills/hooks/modsは、Claude Codeのpluginにまとめて配布しています。中身は次のunity-coding-standardsの節で紹介します。

#### hook

Bashの実行前に走るPreToolUse hookで、「5分を超えうるコマンド」を止めています。

- ツールのtimeoutが5分を超えている
- `uloop` / `run-format.sh` / `git push`などを`timeout`で包まずに呼んでいる

のどちらかに当たると、エージェントに「直してからやり直せ」と返します。

#### プロジェクト固有のskill

共通pluginとは別に、そのプロジェクトでしか使わないskillも置いています。テストの書き方や、テストプレイエージェントにゲームを遊ばせて調整する手順などです。

#### 所感

CLAUDE.mdのプロンプトで一番効果があったのは、「回り道せずに自作ライブラリを積極的に直すこと」と書いたことです。
これを書く前は、ライブラリに機能が足りないとエージェントがゲーム側に回避コードを積み上げてしまっていましたが、今は実装で足りない機能が出てくる度に勝手にAIが自作ライブラリを強化していってくれるので、複数のプロジェクトを同時に回しているととても頼りになります。
hookは、返ってこないフォーマッタを40分近く待ち続けたことがあって入れました。CLAUDE.mdに「timeoutで包め」と書くだけでは守られなかったので、ここも「文章で頼むより機械で止める」です。

### unity-coding-standards: 規約・CI・Claude Code pluginの配布元

@[card](https://github.com/void2610/unity-coding-standards)

#### 概要

もともとはコーディング規約を配るためのリポジトリでしたが、いまは「全プロジェクト共通のもの」を何でも置く場所になっています。

- カスタムRoslynアナライザー(10ルール): `[SerializeField]`への防御的nullチェック禁止、C#の`event`禁止(R3の`Subject<T>`を使う)、`StartCoroutine`禁止、メンバー宣言順など
- `run-format.sh`: アナライザー+ `dotnet format`をまとめて流すスクリプト。CIでは`--verify-no-changes`
- reusable workflow: フォーマット検証・Unityテスト・WebGLビルド・Steamデプロイ。各プロジェクトからは`uses: void2610/unity-coding-standards/.github/workflows/xxx.yml@main`で呼ぶだけ
- Claude Code plugin (`unity-standards`): プロジェクト横断のskills/hooks/modsをまとめたもの

#### アナライザーとフォーマッタ

アナライザーの作り方は別記事にしています。

@[card](https://zenn.dev/void2610/articles/csharp-analyzer-26y02m12d)

#### Claude Code plugin

@[card](https://github.com/void2610/unity-coding-standards/tree/main/plugins/unity-standards)

このリポジトリはClaude Codeのplugin marketplaceも兼ねていて、各プロジェクトの`.claude/settings.json`で有効化しています。

中身のskillはこの6つです。

| skill | 内容 |
| --- | --- |
| `unity-coding-standards` | アナライザーで強制している規約の説明 |
| `liminal-palette-guide` | LiminalPaletteをいつ・どう使うか。検証をシナリオとして残すルール |
| `uloop-guide` | uloopをいつ・どう使うか。使ってはいけないuloop skillの一覧 |
| `prefab-view` | UIのViewをPrefab + `[SerializeField]`で作る手順 |
| `unity-automation-unblock` | Unityのダイアログで自動操作が止まったとき、人間にクリックを頼まずコードで解消する方法 |
| `submodule-workflow` | 自作ライブラリ(サブモジュール)を直すときのGitの手順 |

`liminal-*` / `uloop-*`のskill本体(コマンドの叩き方)は各パッケージが同梱・配布し、plugin側は「いつ・どう使うか」の **運用方針だけ** を持つ、という切り分けにしています。

#### reusable workflow

@[card](https://github.com/void2610/unity-coding-standards/tree/main/.github/workflows)

各プロジェクトのCIワークフローではreusable workflowを`@main`参照にしているので、直すとすぐに全プロジェクトのCIに反映されます。中身は後述のCIの章で紹介します。

#### 所感

AI Agentに規約を守らせるには、文章で頼むより、違反をツールで検出してエラーにし、そもそもマージできなくすることが一番確実です。
これは自分だけの感覚ではなく、OpenAIの「Harness engineering」でも「これらの制約は、カスタムリンター（もちろんCodex生成です）と構造テストによって機械的に適用されます」と書かれていますし、
Grok Botチームのpoteto (Lauren Tan)氏も、講演「All Code Is Slop (Except Mine)」で「繰り返し指摘することはAGENTS.mdにルールを足すのではなく、lintルールにして直し方のわかるエラーメッセージを出す」という話をしていました。

[ハーネスエンジニアリング：エージェントファーストの世界におけるCodexの活用](https://openai.com/ja-JP/index/harness-engineering/)

@[tweet](https://x.com/poteto/status/2121673563489140863)

以前は各プロジェクトの`.claude/`にskillsやhooksをコピーしていて、直すたびに全プロジェクトへ配り直す必要がありましたが、pluginだと1か所直せば全プロジェクトに反映されます。
`unity-automation-unblock`は地味ですが重要で、「The open scene(s) have been modified externally」のようなダイアログでメインスレッドが止まり、uloopから応答が返ってこなくなる事故への対処をまとめています。
エディタが操作不能になると勝手にこのスキルを使って直してくれるので、放置中にタスクが止まってしまうといったことがかなり少なくなりました。

### okf-conventions: `Knowledge/`知識ベース

@[card](https://github.com/void2610/okf-conventions)

#### 概要

`Knowledge/`ディレクトリに、調査結果・採用/見送りの判断・設計のWhyをMarkdownで溜めています。形式はOKF (Open Knowledge Format)で、その規約だけをサブモジュールで配り、中身は各プロジェクトのリポジトリにコミットする、という分け方です。

#### 使い方

CLAUDE.mdには「調査の結論や設計上のWhyは、指示を待たず`Knowledge/`に書く」と書いています。

#### 所感

長く続けているプロジェクトだと、エージェントのはまりどころだけでなく、仕様変更時や技術的トレードオフの判断理由などもしっかり記録されていき、後からエージェントに雑に聞いてもしっかりと答えてくれるようになります。
OKFはGoogleが出したということで早いうちに飛びついて使っていますが、ただMDを並べてリンクするだけなのでかなりシンプルな構造です。
今はAnthropicやCognitionなど各社がエージェントのメモリに関する記事を出しているので、そろそろ何か新しい考え方を取り入れるかもしれません。
また、これはエージェントの記憶全般に言えますが、放っておくと冗長になったり陳腐化したりするので、ときどき人間が読んで整理する必要があります。(AnthropicやOpenAIはdreamingと呼ばれる自動整理機能を持っている様子)

## コードを書く

コードを書くときに使う、全プロジェクト共通のライブラリです。
私は複数の長期プロジェクトを同時に進行させており、「そのゲーム特有の機能」と「他のゲームにも利用できる汎用的な機能」を分けて考え、
そのうち後者はゲーム本体からライブラリとして機能を切り出し、それを全てのプロジェクトに導入することにより、1つのゲームを進めるだけで他のゲームでも使える資産を育てる。といった方針をとっています。
この記事で紹介しているものは全てプロジェクト横断で使えますが、この章で紹介するライブラリ達は特に普段の開発において頻繁に保守しており、次の他のゲームを作る際にも強力な武器となるものが揃っています。
ゲームから切り離したライブラリは全てオープンソースで公開しているので、気になった方はぜひご自身のプロジェクトに導入してみてください。

### my-unity-template: 新規プロジェクトの初期化

@[card](https://github.com/void2610/my-unity-template)

#### 概要

UPMで入れると`Tools > Unity Template`メニューが追加され、ボタン1つで

- よく使うパッケージ(R3 / UniTask / VContainer / LitMotion / uLoopMCP / LiminalPalette / noemaなど)の追加
- フォルダ構成の作成
- 下で紹介するサブモジュールの追加とsymlink作成

までやってくれます。入れるパッケージは`template-config.json`に並べてあるだけなので、使うライブラリが増えたらここに1行足します。

#### 所感

Claude Codeが出た頃に作り始めたものですが、いまは既存プロジェクトを渡して「これと同じ構成にして」と頼めばAIが勝手にやってくれるので、正直最近はあまり使っていません...
ただ、パッケージだけでなくフォルダ構成・設定・サブモジュールまで含めた構成を宣言的に管理できる点には、まだ使い所がありそうです。

### my-unity-utils: 汎用スクリプト集

@[card](https://github.com/void2610/my-unity-utils)

#### 概要

SE / BGM管理、シード管理された乱数、カメラ、シーン遷移、便利な拡張メソッド...といった、どのゲームでも使う汎用スクリプト集です。
ここには1クラスで完結する小さなスクリプトを雑多にまとめていて、それ以上の大きさの機能は、下に紹介するような別の独立したライブラリとして切り出しています。
リポジトリ直下にGitサブモジュールとして置き、`Assets/Scripts/`の下からsymlinkで参照しています。

```text
project/
├── my-unity-utils/            ← submodule
├── my-unity-settings/         ← submodule
└── Assets/Scripts/
    ├── Utils -> ../../my-unity-utils
    └── SettingsSystem -> ../../my-unity-settings
```

#### なぜサブモジュールか

UPMではなくサブモジュールにしている理由は、UPMパッケージより頻繁に小さな編集をすることが多く、その度に別リポジトリを触ってpush、パッケージマネージャーから更新...という手順を踏むのが面倒臭いからです。
UPMとの使い分けについて、詳しくは以前の記事に書きました。

@[card](https://zenn.dev/void2610/articles/git-submodule-26y02m12d)

#### 所感

元々u1wなどのゲームジャムによく参加していたので、ボタンやSE、画面揺れなどの汎用的な機能をすぐに取り出せるということにとてもメリットがありました。
これが一番最初に作った汎用機能ライブラリなのでどこか懐かしいです。(リポジトリ名がとても雑)

### my-unity-settings: 設定画面のシステム

@[card](https://github.com/void2610/my-unity-settings)

#### 概要

ゲーム内の設定画面(音量、画質、データ削除...)を作るためのライブラリです。
R3 / VContainer前提で、設定項目はスライダー・列挙・ボタン・boolの4種類です。値はJSONで保存され、設定画面はゲームパッドでも操作できます。

#### 使い方

プロジェクトごとに違うのは「どんな項目があって、変わったら何をするか」だけなので、そこだけを`ISettingsDefinition`に宣言的に記述します。

```csharp
public IEnumerable<ISettingBase> CreateSettings()
{
    yield return new SliderSetting(name: "BGM音量", desc: "BGMの音量を設定します",
        defaultVal: 0.5f, min: 0f, max: 1f);
    // ...
}
```

#### 所感

設定画面は毎回ほぼ同じなのに、ないとリリースできない部品の代表です。
ここを共通化しておくと、エージェントに頼むときも「項目を1つ足して、変更時にこれを呼んで」で済み、UIやセーブ処理に触らせずに終わります。
これもそろそろ安定してきたのでUPMにしてもいいかも。

### arinn: フォーカスとゲームパッド操作

@[card](https://github.com/void2610/arinn)

個人的にはこの1年で作ったものの中で **一番の発明** だと思っているのがこれです。

#### 背景

uGUIのゲームパッド/キーボード操作にはずっと悩まされてきました。

- 標準のNavigationはSelectableの位置関係から自動で計算されるので、ウィンドウを重ねると背面のボタンにフォーカスが抜けていく
- ウィンドウを閉じるとフォーカスの行き先がなくなり、パッドで何も操作できなくなる
- その場しのぎに`Navigation`を手で配線したり`SetSelectedGameObject`を書き足したりして、プロジェクトごとに毎回違うパッチが積み上がる

#### 設計

arinnはこれを「その場で直す」のをやめて、先に **不変条件** を決めるところから作りました。

- フォーカスは借りたら返す(ウィンドウを開くときに預かり、閉じたら元の場所に返す)
- 方向入力はいま開いている一番手前の画面の中だけで解決する
- フォーカスは常にどこかにある

この3つをライブラリが守ってくれるので、ゲーム側は「画面を開く・閉じる」を書くだけで済みます。仮想カーソルなどの機能もあります。

方向入力でどこにフォーカスが移るかは、基本的にarinnの自動ナビゲーションが決めてくれるので、多くの画面では何も書かずにゲームパッドで操作できます。
ゲームの仕様上、自動の結果では困るところだけ、ナビゲーションの戦略や移動先の方向をコードで明示的に宣言して上書きできます。

#### 所感

これを開発してから、ゲームパッドで「フォーカスが迷子になる」系のバグが完全になくなりました。
毎回地味に時間をかけて悩んでいた部分がなくなったので、一見地味な機能なのですが、エンジニア目線のインパクトはかなり大きいです。
AIとの関係でいうと、今までインスペクター画面で設定したりコードの色々な場所に散らばったりしていたナビゲーション設定を、決まった場所にコードで明示的に宣言できるようになったのが大きいです。
インスペクターの設定と違ってコードを読めば挙動が分かるので、エージェントも既存の設定を読んで同じ書き方でカスタムでき、AIとの相性がとてもいいです。

### cinematic-effect: 演出をコードから宣言的に

@[card](https://github.com/void2610/cinematic-effect)

#### 概要

フェード/フラッシュ/レターボックス/カメラシェイク/放射ブラーなどの演出を宣言的に記述できるライブラリです。
演出の要素を決まった形で実装した後、その要素とパラメータを順に繋ぎ合わせた演出アセットを定義し、それを簡単に再生できます。
オーバーレイCanvasやPostProcess Volumeは初回再生時に自動生成されるように作ることで、シーンへの事前配置が不要になり、可搬性を持たせています。
演出アセットはScriptableObjectとしてGUIで編集して保存できる他、コードからメソッドチェーンで動きを定義することもでき、AIとの相性も考慮しています。

#### 所感

もともとは3月のu1wで「凋落のグランディディエ」を作った時にアート担当メンバーと画面演出を調整しやすくするために作成した機能です。
それをライブラリとして切り出し、いまは自分の他のプロジェクトでもかなり活用しています。

@[card](https://unityroom.com/games/grandidier)

### novel-kit: ノベルパートの共通基盤

@[card](https://github.com/void2610/novel-kit)

#### 概要

VContainer + VitalRouter.MRubyを前提にしたノベルゲームライブラリです。
Rubyのシンプルな文法でシナリオを記述でき、時短のための糖衣構文を書けたり、1クラス定義すればカスタム命令を追加できたりするなど、拡張性と書き心地にこだわっています。
ノベルゲームに必要な文字送り、オート、スキップ機能、立ち絵の切り替え表示、配置など多くの機能を持ちながら、凝った演出が必要なプロジェクトではインターフェースを実装することで簡単に拡張可能な作りになっています。

#### 所感

元はシナリオ担当メンバーにMRubyを書いてもらう予定でしたが、今はシナリオ担当には自分の好きな形式(MDやGoogleドキュメント)でシナリオや演出指示を書いてもらい、それをAIがnovel-kitのシナリオに直すという使い方をしています。
ノベルパートは多くのゲームに地味に登場する機能なので、自分好みの基盤を持っておくととても便利です。

## コンパイルする

### uLoopMCP (uloop): Unity Editorのリモコン

@[card](https://github.com/hatayama/uLoopMCP)

#### 概要

hatayamaさんのuLoopMCPです。CLI (`uloop`) + Agent Skillsの構成で、エージェントからコンパイル・ログ取得・シーン階層の取得・スクリーンショット・Playモード切替・Editor APIの動的実行(`execute-dynamic-code`)などができます。

#### 使い方

どのプロジェクトもCLAUDE.mdの開発ワークフローはだいたいこの形です。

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

これが無いと始まらない、という位置づけです。特に`execute-dynamic-code`でEditor APIを直接叩けるのが強力で、シーンやPrefabの構造変更もYAMLを手で書き換えずにUnityに任せられます。
一方で、使わないと決めている機能もあります。

- `uloop run-tests`: 実行時間の上限があり、`EditorSettings`に差分も出るため、テストは後述の`liminal test`を使う
- `simulate-mouse` / `record-input`系でのゲーム動作確認: その場限りで消えてしまうので、ランタイムの確認はLiminalPaletteを使う

また、当初はMCPサーバーであることを押し出していたuloopが今はCLIツール+skillsに落ち着いたことに私もかなり影響を受けており、下で紹介するLiminalPalette含めて、自分で作るツールではMCPを使わず、扱いやすいCLIとそれを使うためのskillsという構成をとっています。

#### 公式のUnity CLIとの関係

2026年7月にUnity公式のUnity CLIが発表され、11月に1.0.0がリリースされており、現時点でuloopで使っている機能のほとんどに対応するものがあります。
やはり公式には勝てないということで、テスト実行やスクリーンショットのように置き換えやすいところから公式CLIを試し、問題がなければ徐々に移行していくつもりです。
`[CliCommand]`はLiminalPaletteの`[LiminalCommand]`と発想がかなり近いので、LiminalPaletteのコマンドを公式CLIからも呼べるようにする、という方向もありそうだと考えています。

[Meet the Unity CLI: manage Unity from your terminal](https://unity.com/blog/meet-the-unity-cli)

[Unity CLI release notes](https://docs.unity.com/en-us/unity-cli/release-notes/2026/december)

## 動作を確かめてテストに残す

ここがこの記事の中心です。「AIにコードを書かせる」のはもう普通になったので、ボトルネックは **書いたものが実際のゲームで動くかの確認** に移っています。そのためのツールを3つ使っています。

### LiminalPalette: ゲームが自分で公開する操作/観測API

@[card](https://github.com/void2610/liminal-palette)

#### 概要

自作のデバッグコンソール兼コマンド実行ライブラリです。`[LiminalCommand]`を付けたメソッドが、人間向けのコマンドパレット(`Cmd/Ctrl + K`)とAI向けのHTTP APIの両方から叩けるようになり、`[LiminalScenario]`でコマンド列+ assertをE2Eテストとして残せます。
ライブラリ自体の詳細は別記事にまとめたので、ここでは **実際どんなふうに、どれくらい使っているか** だけ書きます。

@[card](https://zenn.dev/void2610/articles/liminal-palette-26y07m20d)

#### 使い方

使い方はだいたい次の3パターンに分かれます。

- 共通の前準備を属性にまとめる: `[LiminalScenario]`を継承した独自属性を作り、「メインシーンをロード → 操作できる状態まで待つ → 新しいプレイを始める」をシナリオ共通の前準備にする。シナリオ本体は検証したいことだけを書けばよくなる
- ジャンプ用のコマンドを用意する: 進行が長いゲームでは「特定の章・場面へ飛ぶ」コマンドを作っておき、シナリオはそこから始める。終盤のバグも数秒で再現できる
- コアループの回帰確認: ゲームの中心のループ(選ぶ → 結果が出る → 状態が増える、など)を1本のシナリオにして、globでまとめて回す

さらに一歩進めて、**AIがゲームを1プレイ通して遊ぶためのAPI** をコマンドとして追加したプロジェクトもあります。「状態を文章で返す」「行動を1つ選んで次の判断点まで進める」の2つがあればLLMが遊べるので、

- 遊ぶ役のClaudeが「初めて遊ぶプレイヤー」として1プレイしてプレイメモを残す
- 調整役のClaudeがプレイメモとログを読み、数値を直してPRにする

という分担をskillにしています。まだ実験段階ですが、デバッグコマンドがそのままエージェント用のゲームAPIになるのはLiminalPaletteを作ってよかった点の1つです。

#### 所感

どのプロジェクトも「動作確認したらシナリオとして残す」というルールをCLAUDE.mdに書いているので、エージェントに作業を任せるほどシナリオが増えていきます。運用の詳細はこちらの記事に書きました。
現状、たまに削ったりもしますが、3プロジェクト合計でコマンドは約400個、シナリオは約360本になりました。

@[card](https://zenn.dev/void2610/articles/unity-e2e-scenario-26y07m20d)

### liminal-cli: LiminalPaletteを叩くCLI

@[card](https://github.com/void2610/liminal-cli)

#### 概要

LiminalPaletteのHTTP APIをラップしたRust製のシングルバイナリです。Unityのメニュー`Tools > LiminalPalette > Install CLI...`から入ります。

#### 使い方

```bash
liminal exec "Player/Health/Set" value=50   # コマンドを 1 つ実行
liminal run "Combat/*"                       # シナリオを glob で一括実行
liminal test editmode                        # Unity Test Runner を回して結果を待つ
liminal test playmode --filter 'Combat.*'
```

実際に`liminal test playmode`でシナリオを2本回すと、こんなふうにゲームが自動で動いてテストが通ります。

![liminal testでシナリオを実行している様子](/images/unity-agent-harness-26y12m22d/liminal-test.gif)

#### 所感

機能としてはcurlをラップしているだけなのですが、AIが頻繁に使うことになるツールなので、呼び出しを少しでも短くし、少しでも直感的に使いやすくすることは重要だと思います。
Rustの練習として最初は手で実装をしていましたが、途中で飽きてしまいClaude Codeに任せたら1時間くらいで終わってしまいました...

### noema: UIを「意味」で触るテストライブラリ

@[card](https://github.com/void2610/noema)

#### 概要

uGUIのUIを、座標やピクセルではなく「role (Button / Textbox / ...)と安定ID」で観測・操作するライブラリです。
IDはViewの`[SerializeField]`フィールド名から自動で決まり(`TitleView/startButton`のような形)、クリックはEventSystemの実Raycastを通すので、「ボタンが別のUIに隠れていて押せない」もテスト失敗として出ます。
LiminalPaletteとの連携機能もあり、`Ui/Click` / `Ui/Text` / `Ui/Visible`などのコマンドが自動で追加されるので、シナリオの中からそのまま使えます。

#### 使い方

よく使っているのは、クリックを「成功するまでポーリングする」ヘルパーにする書き方です。
フェードや演出の途中はクリックが失敗するので、**クリックの成功待ちがそのまま「入力が解禁されるまで待つ」を兼ねる** のがポイントです。

```csharp
// 実 Raycast クリックを成功までポーリングする (演出中の失敗が入力解禁待ちを兼ねる)
static ScenarioStep Click(string id, float timeoutSeconds = 8f) =>
    ScenarioStep.AssertCommandEventually("Ui/Click", new() { ["id"] = id }, $"clicked: {id}", timeoutSeconds);

yield return Click("TitleView/startButton");
yield return ScenarioStep.AssertCommandEventually("Ui/Visible", new() { ["id"] = "MenuView/root" }, "true", 5f);
```

#### 所感

これを入れる前は、テストのためにエージェントが本番コードに`public void ClickStartForDebug()`のようなテスト用APIをどんどん足してしまうのが悩みでした。
今はCLAUDE.mdに「UIの観測・操作のためにView / Presenterへpublicを足さない。読めなければnoemaを拡張する」と書いていて、本番コードがテスト都合で汚れなくなりました。
UIの多いプロジェクトでは、シナリオ中の`Ui/*`の呼び出しが300近くになっています。

### uloopとLiminalPaletteとnoemaの住み分け

3つとも「AIにUnityを触らせるツール」なので混ざりやすく、住み分けをskillに明文化しています。

| やりたいこと | 使うもの |
| --- | --- |
| コンパイル/ログ/シーン構造/スクショ/ Editor API | uloop |
| ゲームの状態を変える・読む、回帰テスト | LiminalPalette (`[LiminalCommand]` / `[LiminalScenario]`) |
| UIを押す・UIの表示を確かめる | noema (`Ui/*`コマンド) |
| テスト実行 | `liminal test` |

## 規約違反を確かめる

フォーマッタと静的解析は、前述のunity-coding-standardsで配布しているカスタムアナライザーと`run-format.sh`で行います。規約違反があればここで検出され、CIでも同じチェックでマージできなくなります。

## PRを出す

### Quartetto: 複数エージェントへの作業の割り振り

最近は、1つのClaude Codeセッションに張り付いて会話しながら作業するのではなく、**指揮役(Conductor)のClaudeに頼んで、複数の作業役(Worker)に並列で作業を配ってもらう** 形に移りつつあります。そのための仕組みをQuartettoという名前で自作しています(いまは非公開です)。

#### 発想

発想の柱は3つです。

- マシンリソースとAPIリソースの抽象化: どのマシンで動かすか、どのアカウントやAPIの枠を使うかを、人間が毎回考えなくていいようにする。タスクは空いているマシンのWorkerに自動で配られる
- 複数プロジェクトの一元管理: 並行して進めている複数のUnityプロジェクトのタスク・PR・判断待ちを、1か所でまとめて見られるようにする
- エージェントのマイクロマネジメントの委譲: 「このファイルを読んで、次はこれをして」という細かい指示出しはConductorに任せ、人間は「何をしたいか」を伝えることと判断だけに集中する

#### 使い方

使うときの流れは次のとおりです。

- 人間はwebの画面からConductorとだけ話す
- Conductorが依頼をタスクに分け、空いているマシンのWorkerに配る
- Workerはタスクごとに`work/tsk_<ID>`ブランチを切ってPRを出し、PRとタスクは自動で結びつけられる
- 人間に判断が要るものだけが「判断のカード」として画面に出てくる

#### 所感

これを作ったモチベーションとしては、以前から楽しみにしていた「Claude Duet」が期待外れな出来で、それなら自分で最強のDuetを作ろうと思ったことです。
最近はこれの改善にかなりの時間を使っていて、どんどんと使いやすくなっています。
特に効果があったのはAPI使用量の分散です。
最近Meta社の「Muse」が大量に無料使用分を配っていて、なんとか無料分を消費したいものの、Claudeに比べてMuseはあまりにも仕事が杜撰で困っていました。
これを使えば自分はClaudeと対話するだけでClaudeが代わりにMuseに詳細な指示を伝えてMuseが止まっていれば勝手に催促を送ってくれるので、とても助かっています。

## CI

最後にCIです。エージェントに任せる量が増えるほど大事になる部分だと思っています。
エージェントの作業は最終的にすべてPRとして届くので、**「CIが通っている」ことが人間がレビューを始める前提** になります。
ローカルでエージェントに「確認しました」と言われても、CIが落ちていれば見ません。

#### ワークフロー

どのプロジェクトも、前述のunity-coding-standardsで配布しているreusable workflowを呼んでいます。

- Format: `run-format.sh --verify-no-changes`。カスタムアナライザーの規約違反をチェックする。
- Test: self-hostedのMacランナーでEditMode / PlayModeテスト。PlayModeにはLiminalScenarioも実行さるため、エージェントが増やしたシナリオがそのままCIでも回る
- PR Preview: WebGLビルドを作成してマージ前に実際に遊んで確かめる。チームのDiscordサーバーに通知を飛ばすこともできる。
- Steam Deploy: mainブランチで手動実行して、最新のmac/windowsビルドをSteamworksのテストブランチにアップロード

#### 所感

「検証用のツール」「機械で止める規約」「エージェントが増やしたシナリオ」を常に正しいかチェックしているのがここです。
CIが信用できるから、エージェントのPRを細かく読まずに済む部分が増えました。
困っている点はUnityならではで、統合テストがgraphics deviceを要求するので`-nographics`を外せるself-hostedランナーが必要になり、GitHub-hostedのLinuxでは回せないテストがあります。
AI時代のエンジニアに求められる役割の一つとして、CI戦略の構築もかなり重要になってきていると感じます。self-hostedランナーを構築した経験は現在の仕事でも大いに役立っています。

## おわりに

まとめると、AI AgentとUnity開発をするうえで効果があったのは次の3つでした。

1. AIが自分で動作確認できるツールを用意する(uloop / LiminalPalette / noema / liminal-cli)
2. 規約は文章で頼むより機械で止める(アナライザー/hook/CI)
3. 共通のものは1か所に集めて配る(サブモジュール/plugin/reusable workflow)

特に1つ目の中心にあるLiminalPaletteについては、設計思想やAPIを別記事で詳しく書いているので、よければあわせて読んでみてください。

@[card](https://zenn.dev/void2610/articles/liminal-palette-26y07m20d)

## 宣伝

今回紹介した内容は以下のゲーム開発にも活用しています。
よければウィッシュリストに追加していただけると嬉しいです！

### 庭小人の庭
植物育成とターン制バトルを組み合わせたデッキ構築型ローグライクゲーム。種から育てたカードで戦略的に戦おう。
https://store.steampowered.com/app/4105720/

### カラーリコレクション
不具合を抱えた自動人形たちの運命を左右する決断を下す、近未来ヒューマンドラマADV。キーワード収集と色合わせパズルで手がかりを集め、マルチエンディングへ分岐する。
https://store.steampowered.com/app/4848670/

### VOID RED
「あなただけ」の記憶構築ADV。記憶を失った少女が記憶を取り戻すためオークションに挑む。
https://store.steampowered.com/app/3997140/

明日の記事はmaroさんです。
