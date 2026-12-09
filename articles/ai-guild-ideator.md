---
title: "AIエージェントに「発案者」という役職を作った話 ― 問題を解くAIと、問題を変えるAI"
emoji: "💡"
type: "tech"
topics: ["ai","llm","aiエージェント"]
published: false
---

## はじめに

最近、私は複数のAIエージェントとチャンネルで話したり、一緒に作業できるデスクトップアプリ「AIギルド」を開発しています。

https://github.com/tobyapi/agent-guild

このアプリを作り始める以前から、特に難しい設計や実装をさせているとき、AIエージェント達が詰まると堂々巡りになったり、良くない選択をすることが時々目について、何とかならんかな～と思っていました。

そこで、今ある案の前提を見直して別の仕組みを提案する、発案者（Ideator）という役割を、AIギルドに作りました。

## 関連研究

AIエージェントの協働研究では、主に次のような問いが調べられています。

- **仕事の分担**（[Kim et al., 2026](https://www.nature.com/articles/s42256-026-01268-y)）
    - どのような課題なら単体より分担が役立つか
- **情報の持ち寄り**（[Li, Naito & Shirado, 2026](https://proceedings.mlr.press/v306/li26ej.html)）
    - 別々の情報を持つエージェント同士で集団推論が成立するか
- **回答の相互検討**（[Du et al., 2024](https://proceedings.mlr.press/v235/du24e.html)）
    - 複数のLLMが議論することで誤りが減るか

私がここで知りたいのは、そこから一歩ずれた「AIに相談したとき、仕組みの違う案が出てくるかどうか」という点です。以下では、AIによる発想の均質化と多様性の回復に関する研究を三つの観点に分けて整理します。

### 1. 個々の出来は上がっても、全体としては似通う

- **[Doshi & Hauser (2024) — Generative AI enhances individual creativity but reduces the collective diversity of novel content](https://doi.org/10.1126/sciadv.adn5290)**（Science Advances）
  - 短編小説を書くときにAIからアイデアを得た参加者は、一編ごとの創造性などで高い評価を受けました
  - 一方で、AIを使った参加者の作品同士は似通う傾向がありました
- **[Moon, Green & Kushlev (2025) — Homogenizing effect of large language models (LLMs) on creative diversity](https://doi.org/10.1016/j.chbah.2025.100207)**（Computers in Human Behavior: Artificial Humans）
  - 2,200件の大学入学志望エッセイを対象に、文章を一つ追加するごとに新しいアイデアがどれだけ増えるかを比較しています
  - 人間が書いた方が新しいアイデアは速く増え、件数が増えるほどGPT-4との差が広がりました
  - 著者らが試した範囲では、プロンプトや生成パラメータを変えてもこの差は残っています
- **[de Rooij & Biskjaer (2026) — Does generative AI make us think alike?](https://doi.org/10.1080/0144929X.2026.2726451)**（Behaviour & Information Technology）
  - 人間とAIの共同創作に関する19件の研究をまとめたメタ分析で、AIを使うと作品同士が似る効果が小さいながら統計的に有意に認められました
  - 均質化の強さは課題の性質に左右され、意味的な制約が強い発想課題ほど表れやすいと報告されています

これらの結果から、AIの案を評価するときは「一案ごとの出来」と「案を並べたときに仕組みがどれだけ違うか」を分けて見る必要があると言えます。

### 2. モデルを変えても回答は似通う

AIギルドでは、ClaudeやCodex、Ollamaのローカルモデルなど、異なるバックエンドで動くエージェントを同じチャンネルに入れられます。しかし、モデルを変えるだけでは多様な案は出にくいことが報告されています。

- **[Wenger & Kenett (2026) — Large language models are homogeneously creative](https://academic.oup.com/pnasnexus/article/5/3/pgag042/8529001)**（PNAS Nexus）
  - 102人の人間と22種類のLLMに発想を広げる三つの課題を出して比較しました
  - LLM同士の回答は人間同士の回答よりも似通っていました
- **[Jiang et al. (2025) — Artificial Hivemind: The Open-Ended Homogeneity of Language Models (and Beyond)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/754d5a526a5ee5a47220664a0eb92751-Abstract-Datasets_and_Benchmarks_Track.html)**（NeurIPS）
  - 正解が一つに定まらないユーザーの質問を約26,000件集めてLLMの回答を比較しました
  - 同じモデルを繰り返し使ったときだけでなく、異なるモデルに変えたときにも回答が似通う傾向があり、著者らはこの現象をArtificial Hivemindと呼んでいます

エージェントを増やしたときには、何体呼んだかやどの会社のモデルを使ったかに加え、実際にどれだけ違う案が出たかそのものを確かめる必要があります。

### 3. 出力手順や視点の設計で、多様性は取り戻せる

一方で、推論時の聞き方や枠組みを構造化することで、多様性を広げたり保ったりできた報告もあります。

- **[Zhang et al. (2026) — Verbalized Sampling: How to Mitigate Mode Collapse and Unlock LLM Diversity](https://proceedings.mlr.press/v306/zhang26hy.html)**（ICML）
  - アライメント時の典型性バイアスによって起きるモード崩壊を原因として捉え、一度の問いかけで複数の回答とそれぞれの確率を出させる手順（Verbalized Sampling）を提案しました
  - 創作課題では通常のプロンプトと比べ、再学習なしで多様性の指標が1.6〜2.1倍に改善したと報告されています
- **[Wan & Kalman (2026) — Diverse AI personas can mitigate the homogenization effect in human-AI collaborative ideation](https://doi.org/10.1016/j.chbah.2026.100289)**（Computers in Human Behavior: Artificial Humans）
  - 10種類の異なる人格設定で300件の物語の筋書きを生成し、人間の執筆に使いました
  - 多様な筋書きを渡した場合、作品の多様性は人間だけで執筆した場合と同程度に保たれたと報告されています

### 関連研究から言えることと、まだ仮説にとどまること

以上の研究を総合すると、まず次の方針には一定の根拠があると言えます。

- **単純な工夫やモデル追加だけでは均質化は解けにくい**
  - 普通の聞き方やパラメータ調整（Moon et al., 2025）、別モデルの組み合わせ（Wenger & Kenett, 2026; Jiang et al., 2025）だけでは、回答が定番へ収束しやすくなります
- **「どう引き出すか」を構造化した発想手順（スキル）を作ることに意味がある**
  - 均質化の大きな要因は、モデル内部の限界よりもデフォルトの引き出し方によるモード崩壊や画一的な視点にあります（Zhang et al., 2026; Wan & Kalman, 2026）
  - Moon et al.で単純な調整では差が残ったことと併せて見ると、漠然と別案を頼むのではなく、収束の構造を外す手順をスキルとして丁寧に設計する方向に筋があります

一方で、関連研究だけでは補強しきれない点も残ります。

- **表現の広がりと「前提転換＋成立性」の差**
  - 先行研究の多くは物語や創作テキスト上の多様性を測っており、暗黙の前提を書き換えつつ実用上の成立性も保つ手順（後述の `concept-shift`）が同様に効くか、他の手法より優れるかはまだ検証が必要です
- **スキル設計の効果と、役職分離の効果の切り分け**
  - Zhang et al.やWan & Kalmanが示したのは単一モデルに対する手順・視点の工夫であり、「発案者」を独立したエージェントとして分離することに上積みがあるかは既存研究からは言えません
- **課題への依存性**
  - 均質化の出方は課題の制約の強さに左右される（de Rooij & Biskjaer, 2026）ため、どの問題でも同じ手順が一律に効くとは限りません

AIギルドではこの整理を踏まえ、まず収束を外すための発想スキル `concept-shift` を用意したうえで、それを独立した役割「発案者」として切り出すことで、単一エージェントにスキルを渡した場合や、発案者のいない複数エージェント構成以上の違いが出るのかを確かめようとしています。

## AIギルドの4つの役割

AIギルドでは、エージェントの役割を次の4種類に分けています。

| 役割 | 主な責務 |
|---|---|
| 作業者（Worker） | 調査や制作、実装と検証 |
| 専門家（Expert） | 専門的な助言や批評、レビュー |
| 発案者（Ideator） | 前提の見直しと、別の仕組みの提案 |
| マネージャー（Manager） | 方針の決定、作業の委譲、結果の取りまとめ |

作業者は与えられた目的を達成する方法を考え、実行します。専門家は提案された方法や成果物を専門知識に照らして評価し、発案者は検討中の方法が置いている前提を見直して、そこを変えた場合の案を出します。

一つのLLMにすべてを頼むこともできます。AIギルドで役割を分けたのは、仕事を頼む条件と結果の見方を変えたいことに加え、それまでの検討の流れや既存案の文脈に引きずられにくい立場を別にしたかったからです。案を出した本人がそのまま自分の案を評価する構造を避け、前提を揺さぶる役割と成立性を検証する役割を切り離すことで、異なる仕組みの案が残りやすくなるかという仮説を置いています。

そのため、発案者は案を出すところまでを担当します。案が条件を満たすか、実際に実現できるかは専門家に見てもらい、マネージャーが提案と評価を受け取って採用を決めます。

## 発案者のスキル concept-shift

発案者が使うスキルに `concept-shift` があります。

[concept-shift/SKILL.md](https://github.com/tobyapi/agent-guild/blob/main/src/shared/assets/skills/concept-shift/SKILL.md)

このスキルでは、案を出す前に、今の案がどんな前提で成り立っているかを整理します。ユーザーが指定した必須条件と、その分野の慣習、自分が置いた仮定を分けたうえで、どの前提に手を入れるかを選びます。

### 前提を変える8つの操作

スキルに定義した操作は次の8つです。

| 操作 | 内容 |
|---|---|
| ASSUMPTION_SHIFT | 前提を反転・移動する |
| PROBLEM_REFRAME | 問題の表現や目的を変える |
| CONTRADICTION | 対立する要求を分離・解消する |
| STRUCTURAL_ANALOGY | 異分野の構造を転用する |
| CONSTRAINT_REWRITE | 生成規則として制約を変更する |
| RELATION_RECOMBINE | 要素間の関係を組み替える |
| ABDUCTIVE_LEAP | 現象を説明する別の仕組みを仮定する |
| VALUE_SHIFT | 成功や価値の評価軸を変更する |

変更前後のルールと、その変更で何ができるようになり、何が失われるかを書き出してから案を作ります。

```text
old_rule: 変更前の規則
operation: 選んだ操作と変更内容
new_rule: 変更後の規則
new_possibilities: 新しい規則によって可能になること
cost_or_tradeoff: 新たに失われるもの
ideas: 新しい規則から導かれる具体案
```

### 案を整理する4つの軸

`concept-shift` では、発案者が候補を整理して並べる段階の目安として、出てきた案を次の4軸（0〜3点）で見比べます。

- T：変革性（Transformationality）
- V：価値（Value）
- C：成立性（Coherence / Feasibility）
- D：多様性（Diversity）

この点数は、既存のルールのまま実現できる案をふるい落とし、提案候補同士を見比べるための内部的な目安です。実際に条件を満たすか、運用上の落とし穴がないかといった独立した評価は専門家に委ね、採用の判断はマネージャーが行います。

## 発案者を呼ぶ条件

案を追加で考えてもらうたびに、時間とトークンを使います。実装方針が決まってから新しい案を持ち込むと、すでに進めた作業をやり直すこともあります。

発案者を呼ぶかどうかは、マネージャーがスキル `universal-manager` に沿って決めます。この判断を、選択肢の充足性と呼んでいます。

- [universal-manager/SKILL.md](https://github.com/tobyapi/agent-guild/blob/main/src/shared/assets/skills/universal-manager/SKILL.md)
- [選択肢の充足性に関するガイド](https://github.com/tobyapi/agent-guild/blob/main/src/shared/assets/skills/universal-manager/references/OPTION-SUFFICIENCY.md)

### 手持ちの案で決められるか

マネージャーは、重要な方針を決める前や、新しい根拠が出て前提が変わったときに、次の三つを確かめます。

1. 現在の案に、目的と必須条件を満たすものがありますか。
2. どの案も同じ前提に頼っていたり、同じ条件で失敗したりしませんか。
3. 今ある根拠で決められますか。小さな検証をすれば決められますか。

目的と必須条件を満たし、試してうまくいかなければ元に戻せるなら、案が一つでも採用できます。反対に、5案あってもすべてが同じ未確認の前提に頼っているなら、その前提が崩れたときに使える案が残りません。

### 発案者に相談する条件

`universal-manager` では、例えば次のようなときに発案者への相談を検討します。

| 状況 | 発案者に求めること |
|---|---|
| 全案に共通する欠点がある | 異なる仕組みを用いた案 |
| 必須条件が両立しない | 矛盾を解消する案 |
| 同じ前提で失敗が続く | 前提や方式を変更する案 |
| 重大で後戻りが難しい変更を行う | 段階的に試行・撤退できる案 |
| 意見が対立している | 双方の要求を両立する案 |

意見が割れたときは、何が分かれば決められるかを先に考えます。二つの方式の性能差で迷っているなら作業者に計測してもらい、原因が分からず専門知識が必要なら専門家に診断を頼みます。

| 不足しているもの | 担当する役割 |
|---|---|
| 選択肢そのもの | 発案者 |
| 事実や実測値 | 作業者 |
| 専門的な判断 | 専門家 |
| 選択・意思決定 | マネージャー |

このように、判断に足りないものが「選択肢そのもの」であるときに発案者を呼びます。

### 探索を終了する条件

`universal-manager` では、発案者への相談は原則1回で、判断を変え得る案を多くても3件程度求めます。有力な追加案がないという回答も受け付けます。

次のような場合は、案を探すのを切り上げます。

- 目的と必須条件を満たす案があります。
- 案を増やしても採用する方針が変わりそうにありません。
- 案をさらに考えるより、小さな試作で確かめる方が時間や費用を抑えられます。
- 残っている判断に対して、案を探し続ける時間や費用が見合いません。

どこで切り上げるかは、マネージャーがスキルの指示を読んで判断します。普段は手持ちの案で進め、共通の前提が行き詰まりの原因になったときにだけ別の案を出せるようにしておきたいです。

## 役割分担の効果をどう測るか（今後の検証）

この仕組みで前提の異なる案が実際に増え、行き詰まりの解消につながるかは、まだ検証が必要です。発案者を独立させたことで差が出るのか、単一エージェントにスキルを渡した場合や、発案者のいない複数エージェント構成と何が違うのかを、今後は次の観点で確かめていきたいと考えています。

### 比較したい構成

まずは同じ課題に対して、推論に使う総トークン数や呼び出し回数といった計算予算をできる限り揃えたうえで、次の構成を並べて比べます。

| 条件 | 内容 |
|---|---|
| A | 単一のエージェントにアイデアを出させる |
| B | 単一のエージェントに `concept-shift` を付与する |
| C | 単一のエージェントに発想から批評、選択まで行わせる |
| D | 発案者を置かない複数エージェント（作業者・専門家・マネージャー） |
| E | 発案者・作業者・専門家・マネージャーに役割を分ける |
| F | Eに加えて異なるモデルを組み合わせる |

### 先行研究の指標と、追加で測りたい軸

関連研究の多くは、回答同士の似通い度合いを**テキスト埋め込みのコサイン類似度**や、試行を追加するごとに新しいアイデアがどれだけ増えるかを見る **Diversity Growth Rate**、意味空間上のばらつき指標で測っています。

まずはこうした自動計算しやすい指標を取り入れ、条件ごとに案の広がりや収束の度合いを定量的に比べられるようにしたいです。

一方で、文章の埋め込み類似度だけで比べると数え方を誤ることがあります。言い回しや細部の仕様が違うだけで距離が開いて見えても、同じ前提に立っていれば仕組みとしては同じ案です。逆に、説明が簡素でも置いている前提や評価軸が変わっていれば、別の仕組みとして数えるべき案になります。

そのため、埋め込みベースの指標に加えて次の軸も合わせて確認します。

- **仕組みの異なる案の数**
  - どの前提や制約を変更したかで案を分類し、重複を除いた本質的な選択肢の数を数える
- **成立性と採用への寄与**
  - 前提を変えた案のうち、専門家のレビューや小さな検証を通過し、堂々巡りの解消や方針転換につながった割合を見る
- **コストとの釣り合い**
  - 最終成果物の評価に対し、増えたトークン数・所要時間・やり直し回数が見合うかを確認する

### 今後取り組みたい追加検証

基本の構成比較に加えて、次の点も今後の課題として検証していく予定です。

- **課題タイプごとの効き方の違い**
  - 均質化の度合いは課題の制約の強さに左右されるため、仕様が固い設計・実装で行き詰まった場面と、より開かれた企画・創作課題の両方で効果の差を確かめる
- **既存の多様化手法との比較・併用**
  - `concept-shift` 単体だけでなく、Verbalized Sampling や多様な人格設定と並べたときに、仕組みの違いや成立性にどのような差が出るか、併用するとさらに広がるかを試す
- **呼び出し条件のチューニング**
  - 選択肢の充足性ルールが「呼びすぎ（コスト増・手戻り）」と「呼ばなさすぎ（堂々巡りの放置）」のどちらに傾きやすいかを実行ログから見直す

## おわりに

複数のAIに仕事を分ければ、独立した作業を並列に進められます。AIギルドではそれに加えて、前提を疑う人、案を試す人、成果を評価する人、採否を決める人にも仕事を分けています。

難しい設計や実装でエージェントたちが堂々巡りに陥ったとき、発案者を呼ぶことで前提から仕組みを変えた選択肢が出てくるのか。単一のエージェントにスキルを渡した場合や、発案者のいない複数エージェント構成とも並べながら、そこを比べてみたいです。

## 参考文献

- Du et al. (2024). [Improving Factuality and Reasoning in Language Models through Multiagent Debate](https://proceedings.mlr.press/v235/du24e.html). ICML.
- Doshi & Hauser (2024). [Generative AI enhances individual creativity but reduces the collective diversity of novel content](https://doi.org/10.1126/sciadv.adn5290). Science Advances.
- Moon, Green & Kushlev (2025). [Homogenizing effect of large language models (LLMs) on creative diversity](https://doi.org/10.1016/j.chbah.2025.100207). Computers in Human Behavior: Artificial Humans.
- Jiang et al. (2025). [Artificial Hivemind: The Open-Ended Homogeneity of Language Models (and Beyond)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/754d5a526a5ee5a47220664a0eb92751-Abstract-Datasets_and_Benchmarks_Track.html). NeurIPS.
- Kim et al. (2026). [Capable language models can outgrow the benefits of collaboration](https://www.nature.com/articles/s42256-026-01268-y). Nature Machine Intelligence.
- Li, Naito & Shirado (2026). [Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs](https://proceedings.mlr.press/v306/li26ej.html). ICML.
- Wenger & Kenett (2026). [Large language models are homogeneously creative](https://academic.oup.com/pnasnexus/article/5/3/pgag042/8529001). PNAS Nexus.
- de Rooij & Biskjaer (2026). [Does generative AI make us think alike?](https://doi.org/10.1080/0144929X.2026.2726451). Behaviour & Information Technology.
- Zhang et al. (2026). [Verbalized Sampling: How to Mitigate Mode Collapse and Unlock LLM Diversity](https://proceedings.mlr.press/v306/zhang26hy.html). ICML.
- Wan & Kalman (2026). [Diverse AI personas can mitigate the homogenization effect in human-AI collaborative ideation](https://doi.org/10.1016/j.chbah.2026.100289). Computers in Human Behavior: Artificial Humans.

## 関連する実装

- [src-tauri/crates/guild-domain/src/agent/templates.rs](https://github.com/tobyapi/agent-guild/blob/main/src-tauri/crates/guild-domain/src/agent/templates.rs)
- [src/shared/assets/skills/concept-shift/SKILL.md](https://github.com/tobyapi/agent-guild/blob/main/src/shared/assets/skills/concept-shift/SKILL.md)
- [src/shared/assets/skills/universal-manager/SKILL.md](https://github.com/tobyapi/agent-guild/blob/main/src/shared/assets/skills/universal-manager/SKILL.md)
- [src/shared/assets/skills/universal-manager/references/OPTION-SUFFICIENCY.md](https://github.com/tobyapi/agent-guild/blob/main/src/shared/assets/skills/universal-manager/references/OPTION-SUFFICIENCY.md)
