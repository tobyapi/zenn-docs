---
title: "AIが感情表現できる文字装飾をMarkdownに入れた"
emoji: "🎭"
type: "tech"
topics: ["markdown","ai","typescript"]
published: false
---

この記事は [趣 Advent Calendar 2026](https://adventar.org/calendars/13589) の12日目の記事です。昨日11日目はjjさんの「2026年 点字を習いました！」でした。趣がありますね。

## はじめに

最近、私は複数のAIエージェントと会話したり、一緒に作業したりできるデスクトップアプリ「AIギルド」を開発しています。

https://github.com/tobyapi/agent-guild

AIにキャラクターのような設定を与えて作業するうちに、AIがもっと感情表現できる手段をつくれないか、AIがこちらに返すのはテキストが中心なのだから、文学がしてきたような「文体そのものを表現や遊びの対象にできる方法」をAIに提供するのは割といいんじゃないか、と思いつきました。

そういうことで、AIギルドでは、AIが文字の大きさや色、傾き、位置を指定できるように Markdown を拡張しました。

## 独自のMarkdown構文

現在時点で実装済みの4種類の構文を紹介します。

### 1. 文字の大きさや色、傾きを変える

```text
:t[えっ！？]{color=red size=2 rotate=-8 weight=bold}
```

![赤色で拡大・回転させた「えっ！？」の表示例](/images/ai-guild-markdown-typography/1.png)

`t` では、発言のうち指定した文字列に書式を当てられます。色や大きさ、回転、太字などを指定できます。例えば、発言のうち声を強めたい部分だけに使えます。

```text
それは……:t[絶対にダメです！]{size=1.6 weight=bold}
```

![発言の一部だけを大きく太字にした「それは……絶対にダメです！」の表示例](/images/ai-guild-markdown-typography/2.png)

どの言葉を強く言ったのか、見た目でも伝えられます。

### 2. 一文字ずつ傾きと位置を変える

```text
:chars[ふらふら……]{bend=5 drift=0.1}
```

![文字ごとに傾きと位置をずらした「ふらふら……」の表示例](/images/ai-guild-markdown-typography/3.png)

`chars` では、文字ごとに角度や位置を変えられます。`bend` では回転角度を、`drift` では横方向のずれを、後ろの文字に向けて少しずつ変えられます。文字ごとに値を並べて指定することもできます。

```text
:chars[がたがた]{rotate="-5 5 -5 5" dy="0 0.2 0 0.2"}
```

![1文字おきに左右の傾きと上下の位置を変えた「がたがた」の表示例](/images/ai-guild-markdown-typography/4.png)

この例では、文字を左右に交互に傾け、1文字おきに上下の位置もずらしています。

### 3. 曲線に沿って文字を配置する

```text
:path[ふわふわ漂う]{d="M10,85 Q300,10 580,85" size=2.4}
```

![SVGパスに沿って弧を描くように配置した「ふわふわ漂う」の表示例](/images/ai-guild-markdown-typography/5.png)

`path` には、文字列を並べたい曲線をSVGパスで指定します。描画にはSVGの `textPath` を使っており、文字を弧に沿わせて、ふわふわ漂う感じを出すときなどに使えます。

### 4. 空白や改行、縦書きを利用する

```text
:::layout{rotate=-5}
ちょっと
       待って
             ください
:::
```

![行頭の空白と傾きを保った「ちょっと 待って ください」の表示例](/images/ai-guild-markdown-typography/6.png)

`layout` では、入力した改行や空白を保ったまま表示できます。縦書きも指定できます。

```text
:::layout{vertical}
これは秘密です。
:::
```

![縦書きで表示した「これは秘密です。」の表示例](/images/ai-guild-markdown-typography/7.png)

通常のMarkdownでは、連続する空白などが整形されて意図した位置に文字が出ないことがあります。上の例では行頭の空白を残して、「ちょっと」「待って」「ください」を少しずつ右にずらしています。

## LLM の HTML/CSS生成 vs 構文の提供

「文体での表現や遊びをAIに提供する」を実現しようとすると

- a. LLMがHTML/CSS生成する
- b. 専用構文を提供し、HTML/CSSはアプリ側がもつ

という2つの方針があると思います。

aについてちょっと考えると以下を思いつきます。
- pros
    - 表現力の広さ
    - 構文の後方互換性を考えなくていい
- cons
    - ナイーブに実装するとセキュリティ上のリスクがある
      - LLMが生成した文章を信頼済みのコードとして扱うので

bはaの pros/cons をひっくり返したものがそのまま言えそうです。

ポイントになるのはこの3つかなあと思います。

1. 本当にaの表現力が必要なのか
    - あらゆる静的ページをチャットログで作れるようになるはず
2. a:bの関係
    - a->b と b->a どちらが two-way door か
    - 一方を作ってから、その上にもう一方を載せたらどうなるか
3. bの構文の後方互換性を保つコスト
    - 設計次第では構文の変更をすると、過去のチャットログの表示が崩れる可能性があったり
    - 新しい構文を追加するときにも、既存の構文とネストさせる場合とか考えないといけなかったり

実装当時の私の所感を雑に書いておくとこんな感じでした。

- 1はあってもいいが、bがあればひとまず十分そう
  - 将来的にはaの表現力が欲しい可能性もあるけど、その時にならないと分からないので、bを実現しつつ、いざやるとなったらaの実現を阻害しないようにしておきたい
- 2は「安全なHTML/CSS描画の土台」の上に b を構築するのが良い気がする
  - LLMに直接HTML/CSSを書かせるのを後から禁止するのは重い
  - 描画自体はHTML/CSSで行いつつ、実際にはLLMは b の構文を通してだけそれを使うようにしておく
  - この土台はaをやる時にもそのまま使えるはず
    - なので、将来表現を広げることも引き返すこともやりやすいはず
- 3は意外と大丈夫そう
  - 新しい構文と既存構文の整合性（組み合わせやネスト）も、「最終的にはどちらもHTML/CSS要素に変換される」という前提にそろえれば一応の整合性が取れると思う

両極端な2案を思いついて、その間をとる hybrid 案をつくるといい感じになることが多くて趣深いなあと思います。

ということで、現時点の実装ではまずシンプルに、専用構文を含む生のMarkdownのままSQLiteに保存し、表示時に毎回HTML/CSSへ変換・サニタイズする方式をとっています。この形なら、テーマ変更やサニタイズ方針の更新を過去ログにも効かせやすく、会話履歴をそのままLLMへ渡せるからです。

## Markdownパーサーの拡張

フロントエンドはReactとTypeScriptで作っています。Markdownの解析には `marked` を使い、独自構文を読む処理は拡張トークナイザーとして実装しました。

インライン構文の解析は、次の正規表現から始めます。

```ts
const INLINE =
  /^:(t|chars|path)\[([^\]\r\n]{1,120})\]\{([^}\r\n]{1,400})\}/;
```

`marked` の拡張機構を使って、`t`、`chars`、`path` に対応するHTMLを生成し、ブロック構文の `layout` には別のトークナイザーを用意しています。

独自構文はMarkdownの一部として解析するため、前後の地の文や太字などと並べて書けます。インライン構文の `[...]` は `]` や改行を含まない最大120文字として切り出しており、書式が合わない入力は独自トークンとして認識しません。コードブロック内では、独自構文もそのままコード例として表示します。

## 入力値の検証

専用構文を作っても、任意の引数をそのままHTMLやCSSに埋め込めば、アプリ側で許可する表示を絞れません。アプリはまず、引数の名前と値を検査します。

数値と文字数には、例えば次の制限を設けています。

| 項目 | 許容範囲 |
|---|---|
| 文字の拡大率 | 0.5〜5倍 |
| 回転角度 | -360〜360度 |
| 文字の位置のずれ | -20〜20em |
| インライン構文の文字列 | 最大120文字 |

色として受け付けるのは、許可リストにある基本色と16進数のカラーコードです。SVGパスは、使えるコマンドや数値の範囲に加え、コマンドごとの引数の個数も検査しています。

### サニタイズ後にスタイルを構築する

構文を読み取ってから画面に出すまでの流れはこんな感じです。

```text
LLMが独自構文を生成
        ↓
markedで構文を解析
        ↓
引数の名前と値を検証
        ↓
data-typo-* 属性を持つHTMLを生成
        ↓
DOMPurifyでサニタイズ
        ↓
値を再検証してCSSを構築
        ↓
画面に表示
```

例えば色や回転を指定すると、アプリはまず `data-typo-color` や `data-typo-rotate` を持つHTMLを生成します。DOMPurifyの `afterSanitizeAttributes` フックでは既存の `style` 属性を取り除いたうえで、値をもう一度検査し、許可した値から必要なスタイルを組み立てます。

メンション用のスタイルも許可した形式かどうかを確認してから作り直し、SVGは連番の `id` と固定の `viewBox="0 0 600 120"` を使ってパスと `textPath` の参照を検証します。モデルが出力した生のHTMLはMarkdownレンダラーでエスケープし、文字として表示します。

こうした検証で受け付ける値やHTML注入のリスクは絞れます。一方で、描画側ではメッセージ単位の `contain: layout` やレイアウト枠のスクロールで崩れを抑えているものの、最大5倍の拡大や最大20emの位置ずれで周囲のメッセージやUIと視覚的に重ならないかは、引き続き注意する必要があります。

## システムプロンプトでの使い方

構文を読めるようにしただけでは、どんな場面で装飾するかをモデルに伝えられません。Rust側で組み立てるシステムプロンプトに、書式と使う場面を記載しています。

```text
src-tauri/crates/guild-domain/src/prompt/
  voice.rs
  voice_compact.md
```

プロンプトでは、普段は装飾なしで書くように指示しています。

- 意味のある短い箇所だけを装飾する
- 色や配置を外しても意味が分かるようにする
- 文字ごとの変形は、短い演技や遊びに使う
- 普段の情報交換では、曲線や縦書きを多用しない
- 装飾なしを求められたら、構文を使わない

読みやすさを保ったまま、例えば一言だけ小さくつぶやく、といった使い方を想定しています。

## 文体と文字の見た目

AIギルドでは、エージェントごとに会話の文体も設定できます。選ぶ語や言い回しと、文字の大きさや位置は別々に指定できます。

内気なキャラクターなら、ためらいがちな言い回しだけで性格が伝わることがあります。そこに、ここぞという場面で文字を小さくしたり位置をずらしたりすると、普段の発言との違いも伝えられます。同じ装飾を毎回繰り返さずに済むよう、人格・言い回し・その場の文字装飾を別々に扱っています。

## 今後試してみたいこと

ここまでの文体の表現では、本から着想を得ていましたが、本ではできないような文字の出し方ってあるよな～と思っています。表示速度を変えて間を取ってみたり、動きでためらいや勢いを出したり、文字列同士の位置関係で会話の場面を表せたら面白そうです。

一方で、指定できる表現を増やすほど、LLMが場面に合うものを選び、読みやすさを保つのは難しくなります。どういう場面ならどの表現がセリフを助け、どこまでをプロンプトやskillでいい感じに出来るかもやっていってます。

## おわりに

「えっ？」を、いつもと同じ大きさで出すか、傾けて出すか。それだけでも、相手がどんな調子で話したのか、読み方が変わります。markdownの拡張もそれ以外も、AIギルドではAIが文字を通してより豊かな感情を表現できる仕組みを作っていこうとしています。

![感情豊かな会話の例](/images/ai-guild-markdown-typography/8.png)
(grokが様々な文体を使っている様子)

## 関連する実装

- [src/features/chat/model/typographyMarkdown.ts](https://github.com/tobyapi/agent-guild/blob/main/src/features/chat/model/typographyMarkdown.ts)
- [src/features/chat/model/typographyValues.ts](https://github.com/tobyapi/agent-guild/blob/main/src/features/chat/model/typographyValues.ts)
- [src/features/chat/model/typographySanitize.ts](https://github.com/tobyapi/agent-guild/blob/main/src/features/chat/model/typographySanitize.ts)
- [src/features/chat/model/markdown.ts](https://github.com/tobyapi/agent-guild/blob/main/src/features/chat/model/markdown.ts)
- [src/features/chat/model/sanitize.ts](https://github.com/tobyapi/agent-guild/blob/main/src/features/chat/model/sanitize.ts)
- [src-tauri/crates/guild-domain/src/prompt/voice.rs](https://github.com/tobyapi/agent-guild/blob/main/src-tauri/crates/guild-domain/src/prompt/voice.rs)
- [src-tauri/crates/guild-domain/src/prompt/voice_compact.md](https://github.com/tobyapi/agent-guild/blob/main/src-tauri/crates/guild-domain/src/prompt/voice_compact.md)
