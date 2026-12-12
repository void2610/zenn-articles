---
title: "AIの動作確認がテスト資産になるUnity用コマンドパレット「LiminalPalette」を作った"
emoji: "🎨"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Unity", "csharp", "ClaudeCode", "AI", "testing"]
published: true
---

## はじめに

Claude CodeなどのAI Agentの登場で、ゲーム制作のコードを書く工程はほとんどAIに任せられるようになりました。
書いたコードが実際のゲームで正しく動くかの確認も、Unity Editorを操作するツールを使えばAIに任せられます。
ただ、そうした確認はその場限りの操作だけになりがちで、デバッグ機能としてもテストとしても残りません。

私は最近、この問題を解決するUnity用のデバッグコンソール/コマンド実行ライブラリ **LiminalPalette** を開発し、活用しています。
人間にはVS Code風のコマンドパレット、AI AgentにはHTTP APIという形で、同じデバッグコマンドを両者に公開するライブラリです。
動作確認に使った操作がそのまま常設のデバッグ機能と回帰テストの資産として残るように設計しています。
ある程度運用が安定してきたので、LiminalPaletteがどのようなものか、どのように活用しているかを紹介したいと思います。

@[card](https://github.com/void2610/liminal-palette)

## LiminalPaletteとは

VS Codeのコマンドパレット風UIを持つ、Unity用のデバッグコンソール/コマンド実行ライブラリです。

具体的には以下のことができます。

- ファジー検索付きコマンドパレット: `Cmd/Ctrl + K`で開くVS CodeライクなUI (Editor / Runtime両対応、UI Toolkit製)
- 型解決済み引数UI: `int` / `float` / `string` / `bool` / `enum` / `Vector2/3/4` / `Color` / `[Flags] enum` / `UnityEngine.Object`派生を自動で入力フォーム化
- コマンド列+ assertによるシナリオ: `[LiminalScenario]`で宣言し、UI / HTTP / CIから回帰テストとして実行
- HTTP API: localhostで`/api/v1/{health, commands, execute, logs, state, scenarios, scenarios/run}`を提供
- Productionビルド除外: asmdefの`defineConstraints`でPlayerビルドにデバッグコードが混入しない
- Claude Code Skills同梱: メニューから1クリックでAI Agent連携をセットアップ

`[LiminalCommand]`属性をつけるだけで、任意のC#メソッドを **Editor / Runtime / HTTP APIの3経路から統一的に実行できる** ことが最大の特徴です。

単純なデバッグコンソールとして利用するだけでも便利ですが、HTTP API経由でAI Agent (Claude Code等)やCLIからコマンドを呼び出せるため、
AI Agentが自律的に実装の動作確認をする、複数のコマンドを組み合わせてE2Eテストを実装するといったユースケースにも活用できます。

## 設計思想: デバッグ機能を使い捨てにしない

デバッグ機能の失敗には二通りあります。
一つはそもそも残さないこと。再利用できる形で残すコストが高いためで、デバッグメニューのUIを組んで配線するくらいなら、と一時的な`if (Input.GetKeyDown(...))` / `Debug.Log(...)`に流れた経験のある方も多いのではないでしょうか。
もう一つは残したのに使われないこと。書いた本人ですら存在を忘れたまま、ただの汚い検証コードとして放置されます。

LiminalPaletteは次の2点でこの問題を解決します。

| 特徴 | 効果 |
| --- | --- |
| 属性1つで登録が完了する | 「ちゃんと残す」コストが「その場しのぎ」と同じになる |
| 同じコマンドを機械からも叩ける | 人間が押すだけの機能で終わらず、テストの部品になる |

1つ目だけでは単に手軽なだけで使い捨てを量産する方向にも働きます。
コストが下がったうえで、残したものが最初から「人間の操作UI」「AIの操作API」「E2Eテストの部品」を兼ねていることに意味があります。
テストの部品になったコマンドは回帰テストが走るたびに実行されるので、書いた本人が存在を忘れても使われ続けます。これが2つ目の失敗「残したのに使われない」への答えです。

そして2つ目の性質によって、動作確認そのものをAI Agentに渡せるようになります。
AI Agentは実装のたびにHTTP APIでコマンドを叩いて挙動を確かめられ、その確認に使ったコマンド列を`[LiminalScenario]`として固めれば、動作確認プロセスがそのままE2E回帰テストとして残ります。
「実装 → 動作確認 → 確認手順のテスト化」というサイクルをAI Agentが一人で回せるようになり、人間の介入は結果の確認と判断だけに減ります。

この設計の利点が大きくなるのは、「日々の動作確認を`[LiminalScenario]`として資産化し、E2E回帰テストを貯め続ける」という運用ルールと組み合わせたときです。
実プロジェクトでその運用をどう回しているかは別記事にまとめているので、ライブラリの機能より運用のほうに興味がある方はそちらへどうぞ。

@[card](https://zenn.dev/void2610/articles/unity-e2e-scenario-26y07m20d)

## 基本の使い方

### 1. コマンドを書く

デバッグしたいメソッドに属性を付けるだけです。

```csharp:Player.cs
using R3;
using UnityEngine;
using Void2610.LiminalPalette;

public class Player : MonoBehaviour
{
    [LiminalObservableField("Player/Health")]
    public ReactiveProperty<int> Hp { get; } = new(100);  // 現在値が UI に常時表示される

    [LiminalCommand("Player/Health/Set", Description = "プレイヤーの HP を設定する")]
    public void SetHealth(int value) => Hp.Value = value;
}
```

`[LiminalObservableField]`を付けたR3の`ReactiveProperty<T>`は、パレットUIに現在値がpush駆動で常時表示されます。
属性はプロパティとフィールドのどちらにも付けられ、`ReadOnlyReactiveProperty<T>` / `Observable<T>`も対象です(publicメンバーであることが条件)。
「HPを書き換えるコマンド」と「現在のHPの監視」がワンセットで手に入るイメージです。

### 2. VContainerに登録

```csharp:GameLifetimeScope.cs
public class GameLifetimeScope : LifetimeScope
{
    protected override void Configure(IContainerBuilder builder)
    {
        builder.RegisterComponentInHierarchy<Player>();
        builder.RegisterEntryPoint<LiminalPaletteEntryPoint>();   // 1 行で接続完了
    }
}
```

インスタンスメソッドのコマンドはVContainer経由で解決されるので、staticメソッドに限定されません。

:::message
VContainerとR3は必須依存ではありません。staticメソッドのコマンドだけならこのステップごとVContainerを省略でき、`[LiminalObservableField]`を使わないならR3も不要です。
とはいえどちらもUnityのDI / Reactiveライブラリのデファクトスタンダードなので、インスタンスメソッドのコマンド化・状態観測とあわせて導入をおすすめします。
:::

### 3. パレットから実行

- **Editor**: `Cmd/Ctrl + K`でエディタウィンドウとしてパレットを開き、"Player Set"などとファジー検索 → 引数を入力してRun。
- **Play Mode**: 同じ操作で半透明オーバーレイとして実際のゲーム画面の上に重なってパレットが開きます。

![Play Mode中にパレットからコマンドを実行している様子](/images/liminal-palette-26y07m20d/palette.gif)

:::message
ショートカット機能にはUnityのエディタAPIを使っているため、UnityエディタのGUIからショートカット割り当てを変更することも可能です。
:::

### 4. HTTP APIから実行

Editor起動時にBearerトークンが`~/.liminal-palette/token`へ自動生成され、localhostにHTTPサーバーが立ち上がります。

```bash
TOKEN=$(cat ~/.liminal-palette/token)

curl -s -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -X POST http://127.0.0.1:7610/api/v1/execute \
     -d '{"path":"Player/Health/Set","args":{"value":100}}'
# → {"success":true,"value":null,...}
```

シェルから叩けるということは、CIスクリプトやAI Agentからもゲームを操作できるということです。

## シナリオ機能

単発コマンドに加えて、`[LiminalScenario]`属性で「コマンドを順次実行するシナリオ」をC#で宣言できます。
「敵スポーン → アイテム所持 → 特定ステージへワープ」のような連続操作をボタン1つで再現できるほか、HTTP API (`/api/v1/scenarios/run`)経由でCIから走らせて統合テストとしても使えます。

```csharp:CombatScenarios.cs
public static class CombatScenarios
{
    [LiminalScenario("Combat/EnemyTakesDamage", Description = "敵にダメージを与えて HP が減ることを検証")]
    public static IEnumerable<ScenarioStep> EnemyTakesDamage()
    {
        yield return ScenarioStep.Run("Enemy/Spawn", new() { ["type"] = "Goblin" });
        yield return ScenarioStep.AssertEquals("Enemy/Hp", 100, "spawn 直後は満タン");
        yield return ScenarioStep.Run("Enemy/Damage", new() { ["amount"] = 30 });
        yield return ScenarioStep.WaitFrames(1);
        yield return ScenarioStep.AssertEquals("Enemy/Hp", 70, "30 ダメージ後は 70");
    }
}
```

これで`Cmd/Ctrl + K` → Scenarioタブに`Combat/EnemyTakesDamage`が並び、Run Scenarioで全ステップが順次実行されて、各ステップの ✓ / ✗ と所要時間が表示されます。

ステップは`ScenarioStep`のstaticファクトリで組み立てます。
いずれも末尾に任意引数`description`を取れるため、下の表では省略しています。

| ステップ | 説明 |
| --- | --- |
| `Run(path, args)` | `[LiminalCommand]`を呼ぶ。失敗でfail-fast |
| `WaitSeconds(seconds)` / `WaitFrames(frames)` | 実時間/フレーム数で待機 |
| `AssertEquals(fieldPath, expected)` / `AssertNotEquals(...)` | `[LiminalObservableField]`の現在値を検証 |
| `AssertEventually(fieldPath, expected, timeoutSeconds)` | 値が期待値になるまで待ってから検証 |
| `AssertCommandReturns(path, args, expected)` | コマンドの戻り値を検証 |
| `LoadScene(sceneName)` | シーンをロード |

`description`は実行結果に表示されるラベルになります(上のコード例の`"spawn 直後は満タン"`がこれです)。

ただの`yield return`の列なので、C#の制御構文(ループや条件分岐、ヘルパーメソッド)をそのまま使ってシナリオを組めるのがポイントです。

## AI Agent連携(Claude Code Skills)

Claude CodeからHTTP APIを叩くためのAgent Skillsをpackageに同梱しています。Unityのメニューから

```text
Tools > LiminalPalette > Install AI Skills...
```

を選ぶと、プロジェクトルートの`.claude/skills/`に8個の`liminal-*` skillがコピーされます。Claude Codeを再起動すれば、

> 「LPのコマンド一覧を見せて」
> 「Player/Health/Setを50で実行して」

のような自然言語の指示で、Claude Codeが適切な操作を自動選択してくれます。

実際の開発では、Claude Codeが機能を実装した後、必ずコマンドを叩いて挙動を確かめ、結果を報告するように`CLAUDE.md`へ記載しています。
うまく動いていたら、その確認に使ったコマンド列を`[LiminalScenario]`として永続化するようにも指示しているので、動作確認をするたびにテストケースがどんどん増えていきます。

AI Agentとの統合方法としてMCPサーバーではなく「Agent Skills + CLIツール」という構成を採っているのは、同じ構成をとっている[uLoopMCP](https://github.com/hatayama/uLoopMCP)の使用感の良さに影響を受けています。
skillは「いつ・どう使うか」の知識だけを持ち、実際の操作はCLIに任せるこの構成は、MCPと違って常駐プロセスが不要で、skillの中身がただのテキストなのでプロジェクトごとのカスタマイズも容易です。

そのCLI側として、HTTP APIをラップするRust製シングルバイナリ **liminal-cli** を公開しています。Unityのメニュー`Tools > LiminalPalette > Install CLI...`から入れられます。
トークンの読み込みやポートの特定を自動でやってくれるので、curlを直接組み立てるより人間にもスクリプトにも扱いやすくなります。

```bash
liminal exec Player/Health/Set value=100
liminal run "Title/*" --report out.xml  # シナリオを glob で一括実行 + JUnit XML 出力
liminal test playmode                   # Unity Test Runner を回して結果を待つ
```

実際に`liminal test playmode`でシナリオを2本回すと、こんなふうにゲームが自動で動いてテストが通ります。

![liminal testでシナリオを実行している様子](/images/unity-agent-harness-26y12m22d/liminal-test.gif)

@[card](https://github.com/void2610/liminal-cli)

:::details インストールされる8個のskill一覧

| skill | 用途 |
| --- | --- |
| `liminal-overview` | 全skillのエントリーポイント |
| `liminal-find-port` | LPサーバーの生存確認・ポート特定 |
| `liminal-list-commands` | コマンドと引数スキーマの一覧取得 |
| `liminal-execute` | コマンドの単発実行 |
| `liminal-get-state` | `[LiminalObservableField]`の現在値取得 |
| `liminal-get-logs` | コマンド実行履歴の取得 |
| `liminal-list-scenarios` | シナリオの一覧取得 |
| `liminal-run-scenario` | シナリオの実行(glob一括対応) |

:::

## uLoopMCPとの使い分け

UnityをAI Agentから操作するツールとしては[uLoopMCP](https://github.com/hatayama/uLoopMCP)が有名です。
LiminalPaletteはこれを置き換えるものではなく、責務が異なるので併用するのが前提です。私も両方を使っています。

| | uLoopMCP | LiminalPalette |
| --- | --- | --- |
| 対象 | Unity Editorそのもの | ゲーム内ロジック |
| 主な用途 | コンパイル確認/シーン階層取得/Inspector配線/スクショ/Playモード切替 | コマンド実行/状態観測/シナリオによる回帰テスト/テスト実行(`liminal test`) |
| 抽象度 | Editor APIを直接叩く汎用操作 | ゲーム側が属性で公開した意味のあるAPI |
| 確認の残り方 | その場の操作で完結する | コマンド/シナリオとして資産になる |

一言でいうと、uLoopMCPは「Unity Editorのリモコン」、LiminalPaletteは「ゲームが自分で公開する操作/観測API」です。
前者は何も準備せずに使える代わりに、操作がゲームの意味を持ちません。
後者はゲーム側に属性を書く手間がかかる代わりに、「HPを50にする」「Day1まで進める」といったゲームの語彙でAIに操作を渡せます。
また、uLoopMCPによる単発の動作確認は実行して終わりですが、LiminalPaletteで行った確認はコマンドやシナリオの形でプロジェクトに蓄積されていきます。冒頭で述べた「確認が残らない」問題を解くのはこの性質です。

なので、コード編集後のコンパイル確認やシーン構造の把握はuLoopMCP、ランタイムのゲーム動作確認やテストはLiminalPalette、という住み分けになります。

## おわりに

この記事で扱っているソースコードは以下のリポジトリで公開しています。
動作要件やインストール手順の詳細はリポジトリのREADMEを参照してください。
フィードバックやIssueも歓迎です。

@[card](https://github.com/void2610/liminal-palette)

LiminalPaletteを実際のプロジェクトで運用している事例と、シナリオを資産化していく具体的な運用ルールについては、別記事にまとめています。
よければこちらもご覧ください。

@[card](https://zenn.dev/void2610/articles/unity-e2e-scenario-26y07m20d)

## 参考文献

- [hatayama/uLoopMCP](https://github.com/hatayama/uLoopMCP)
- [Cysharp/R3](https://github.com/Cysharp/R3)
- [hadashiA/VContainer](https://github.com/hadashiA/VContainer)

-----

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
