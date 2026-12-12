---
title: "[Unity, InputSystem] WebGLでスティックの上下操作が効かなくなった時の対処法"
emoji: "🕹️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [Unity, InputSystem, webgl]
published: true
---

## 問題点

UnityでInputSystemを使ってコントローラー操作を実装していた時に、エディタ上では正しく動作するのに、WebGLビルドをした際にスティックの上下操作が効かなくなってしまいました。
ただ上下操作が効かないだけではなく、スティックの左右操作やコントローラー十字ボタンでの操作は正常に動作していました。

## 対処法

この現象の原因は、以下のように`Vector2`の`InputAction`において、コントローラーのスティックをバインディングする際に`Composite`を使っていることにありました。

以下の画像のように、本来、`Left Stick[Gamepad]`をバインディングするだけでいいのに、`Composite`を使用したバインディングをしてしまっていました。

![](/images/is-stick-webgl/1.png)
_間違ったバインディング_

以下の画像のように、`Composite`を使用せずに、`Left Stick[Gamepad]`をバインディングすることで、WebGLビルドでも正常に動作するようになりました。

![](/images/is-stick-webgl/2.png)
_正しいバインディング_

キーボードの場合は、WASDや矢印キーを`Composite`でバインディングする必要がありますが、コントローラーのスティックは`Composite`を使用しないようにしましょう。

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
