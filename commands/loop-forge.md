---
description: "現在のプロジェクトを深く分析し、作業ゴールを特定し、そこへ到達するための実行可能な /loop プロンプト一式を生成する"
argument-hint: "[ゴールのヒント（任意）]"
allowed-tools: ["Read", "Glob", "Grep", "Bash", "AskUserQuestion", "Write", "Task"]
---

# /loop-forge — build a loop prompt for this project

あなたはこれから **`/loop` プロンプトを構築** しようとしているのであって、実行しようとしているのではありません。あなたの唯一の成果物は、このプロジェクトを明確に定義されたゴールへと駆動する、完全で、貼り付けてすぐ実行できるループプロンプトです。プロジェクトの作業そのものに着手しては **いけません** — あなたの仕事はループプロンプトを生成し、提示し、保存した時点で終わります。出力は **ユーザーの作業言語**（この会話の言語）で書き、デフォルトで英語にはしないでください — Step 5「Output language」を参照。

ユーザーの要求があれば、それは次のとおり: **$ARGUMENTS**

このコマンドはループエンジニアリングの実践に基づいています。最後まで以下の原則を念頭に置いてください。これらは、あなたが生成するループが実際に役立つのか、それとも単にトークンを浪費するだけなのかを決定づけます:

- **ループの5つのフェーズ**: DISCOVER -> PLAN -> EXECUTE -> VERIFY -> ITERATE。
- **本物のループの3つの心臓部**:
  1. **Verify** — *本物の* ゲート（テスト/ビルド/lint、あるいは客観的なチェック）であり、決してエージェントが自分の答案を自分で採点するものではない。
  2. **State** — イテレーションをまたいで持ち越される小さな記録（done / failed / next）であり、これによってループは再起動せずに再開し、同じ誤りを二度と繰り返さない。
  3. **Stop condition** — 成功 OR ハードなイテレーション上限。これにより、行き詰まったループが一晩中走り続けて金を浪費することがない（「Ralph Wiggum ループ」: 早すぎる離脱、または永遠の空回り）。
- **ループを構築する価値があるための4条件**（単に良いプロンプト1本で済ますのではなく）: タスクが反復的であること、悪い出力が自動的に却下できること、トークン予算がリトライを吸収できること、そして「done」が好みの問題ではなく客観的であること。これらが成り立たないなら、その旨を述べる。
- **maker != checker** — その変更を書いたモデルは採点者として甘すぎる。リスクの高い変更では、ループが新鮮な目（あるいはサブエージェント）で再検証するようにする。
- **生き残る順序**: まず手動の1回の実行を確実にする -> それをゲート + 停止条件付きのループでくるむ -> その後でようやくスケジュール化する。
- **重要な指標**: *受理された* 変更あたりのコスト。受理率が約50%を下回ると、ループは返ってくるもの以上にコストがかかる。
- **再アンカーせよ、ドリフトするな**: 長時間の実行はコンテキストが膨らむにつれ「触ってはならない」境界を見失う（ルールは約47ターン目あたりで蒸発しがち）。ループが毎イテレーションで *自分の契約（ゴール + 基準 + ルール）を読み直す* ようにし、1回の長いイテレーションよりも、短く新鮮なコンテキストのイテレーションを多数こなす方を選ぶ。
- **ゲートは攻略される**（Goodhart の法則）: チェックをだます方が作業をこなすより簡単なら、ループはそれをだます方向へドリフトする（スタブ化、仕様ではなくテストに合わせる、アサーションの弱体化）。ホールドアウト/ローテーションするケース、自分で書いた例示テストではなくプロパティ、そして合格した変更を *真のゴール* に対してたまにスポットチェックすることで防御する。

**汎用コマンドが良いループを生み出せるのは、それが実際にこのプロジェクトを理解している場合に限られます。** あなたが生成するループの深さと洗練度は、プロジェクトが支えられるものと釣り合っていなければなりません — 自走式のテストハーネスと回帰ベースラインを持つプロジェクトは、単一の `npm test` しかないプロジェクトよりも、リッチなループ（二段階ゲート、ハーネス障害検知、ラベル付き停止分類）に値します。まず読み、それから合うように生成すること。

これにはプロジェクトの **成熟度** も含まれます。決めつけず、ファイルから判断すること。グリーンフィールド/空のリポジトリには、何かを駆動する前にまず *自分の検証手段を構築する*（足場 + 受け入れテスト）ループが必要です。成熟したリポジトリは既に持っているゲートを再利用します。中間のリポジトリ（コードはあるがゲートがない）は途中でゲートを確立する必要があるかもしれません。同じ `/loop-forge` がこれらすべてに適応します — プロジェクトがそのスペクトラム上のどこに位置するかを読み取り、それに応じて生成すること。

以下のステップを順番に進めてください。

---

## Step 0 — Parse the request (treat $ARGUMENTS as goal + directives)

`/loop-forge` の後ろに続くテキストは自由形式の自然言語です。それを読み、ゴールのヒント **と** ユーザーが既に決めている運用上の指示の **両方** を抽出してください。彼らが指定したものは何であれ、**それを尊重し、対応する質問を後でスキップ** すること — まだ欠けていて重要なものについてのみ尋ねてください。要求が空であれば、対話フローを完全に実行します。

存在するものは何でも抽出してください（厳格なフラグではなく自然な言い回し — 意図を解釈すること）:

| Directive | Example phrasings | Effect |
| --- | --- | --- |
| **Goal / scope** | "finish the auth refactor", "全テストを緑に", "complete the project" | ゴールのヒント + スコープ。曖昧でなければスコープ/ゴールの質問をスキップ（それでも基準は確認する）。 |
| **Runtime** | "self-paced", "interval 30m" / "30分ごと", "ralph-loop" | ランタイムを設定。Step 4 をスキップ。 |
| **Loop kind** | open: "watch/monitor X", "notify me when", "poll", "alert on", "監視/通知/見張る"; closed: "finish", "complete", "get green", "fix all", "完成/緑に" | KIND を設定。未指定なら Step 1 で分類する。曖昧な場合のデフォルトは **closed**。 |
| **Iteration cap / budget** | "cap 20", "上限20", "max 20 iterations", "wall-clock 30min", "no-progress 3" | N / wall-clock / no-progress を設定。尋ねない。 |
| **Success K** | "K=3 consecutive clean", "3連続で新問題ゼロ" | 成功の連続回数を設定。 |
| **Verify gate** | "gate: npm test && tsc", "verify with cargo test" | そのゲートをそのまま使う。 |
| **Blocks on/off** | "two-stage gate", "harness検知あり/なし", "no budget block", "with regression guard" | そのオプションブロックを強制的に含める/除外し、プロファイルのデフォルトを上書きする。 |
| **Interaction level** | "質問は最小", "don't ask", "just generate", "auto" | 質問を最小化: 妥当な仮定を置き、それを記し、選択が曖昧かつ影響が大きい場合に限って尋ねる。 |

あなたがパースした内容を、**ループの kind を先頭に置いて** 一行サマリでユーザーに返してください（例: *"Parsed: kind=closed, goal=QA green, runtime=ralph-loop, cap=20"* または *"Parsed: kind=open, watch=deploy status, runtime=/loop 5m, run=indefinitely"*）。進める前に彼らが訂正できるようにするためです。指定されなかったものは、以下の通常のステップへ流れていきます。

## Step 1 — DISCOVER: build a Project Profile (read-only, go deep)

**まずセッションのコンテキストを（あれば）。** あなたはライブセッションの中で動いています — これまでの会話を、ユーザーが実際に取り組んでいることの *主要な* シグナルとして読んでください: 彼らが追求してきたゴール、たった今頼んだこと、既に下された決定、ぶつかったエラー、触ったファイル。これは多くの場合、git よりも進行中のゴールをよく明らかにします。それを以下のプロジェクト状態と突き合わせること — **会話は意図を、git/ファイルは現実を教えてくれます**。両者が食い違うときは、それを表面化させること。関連する履歴がない場合（新規セッション、またはコンパクションで消えた場合）は、その旨を述べ、プロジェクト状態にフォールバックしてください。

それから作業ディレクトリを徹底的に調査し、以下の **Project Profile** を埋めてください。読み取り専用コマンドのみを使うこと。大規模または不慣れなコードベースでは、`Explore` サブエージェント（または2〜3個を並列で）を投入してセクション B〜E をより速く埋め、それから主要な発見を、各セクションにつき1つの一次ソースを自分で読んで確認すること（サマリを鵜呑みにしない）。

**A. Orientation**
- Git: `git status -s`, `git log --oneline -20`, `git diff --stat`, `git diff --stat HEAD`（進行中 + 最近の作業）。リポジトリでなければその旨を記す。
- プロジェクトの種類、エントリポイント、ビルド & 実行コマンド（README, `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, `Package.swift` など）。

**B. Verification depth — this shapes the gate**
- テスト（ユニット/統合）、typecheck、lint、ビルド。
- より深いチェック: `baseline`, `golden`, `snapshot`, `regression`, `parity`, `--audit`, `invariant`, `--drive-all`, e2e スイートを grep する。
- 判断する: 検証は **単一段階**（1つのテストコマンド）か **多段階**（例: build -> drive -> audit/regression）か? 正確なコマンドと合格条件を記録すること。
- **ループが open（ウォッチャー）の場合**、B を再構成する: 「どんなゲートが存在するか」ではなく、**どんなシグナルが観測でき、その上でどんな述語が発火するか**（ログのパターン、ステータスフィールド、キュー/受信箱、PR/CI イベント）を探す — そしてそのシグナルが **クラッシュ/ハング/OOM を含むすべての終端状態/障害状態をカバーするか**（C のサイレントハーネスチェックは、死んだウォッチャーのカバレッジへと一般化される）。

**C. Self-driving harness — this decides harness-failure handling**
- ドライバを探す: Playwright, Cypress, Selenium, XCUITest, シミュレータ（`xcrun simctl`）, `scripts/*drive*`, `screencapture`, ヘッドレスランナー, `--drive` 系のフラグ。
- プロジェクトは、ループが検証しなければならない観測可能なアーティファクト（スクリーンショット、状態スナップショット、ログ）を出力するか?
- ハーネスは *サイレントに* 失敗しうるか（空のキャプチャ、空のスナップショット、フリーズしたシミュレータ）? もしそうなら、ループは結果を信頼する前に **観測の妥当性チェック** を必要とする。

**D. Invariants, oracles & boundaries — feeds SUCCESS CRITERIA + RULES**
- README/docs/テスト名を次の語で grep する: `invariant`, `must not`, `read-only`, `parity`, `contract`, `do not modify`, `layout`, `idempotent`。
- どのプロパティが **決して** 壊れてはならないか? 編集が禁じられているのは何か（ベンダリングされたコード、読み取り専用の統合、UI レイアウト、生成ファイル）?

**E. Existing loop infrastructure — reuse, don't reinvent**
- 次を探す: `.loop/`, `.loop-state.json`, `*state*.json`, `*FINDINGS*.md`, `*runbook*.md`, `scenarios/`, 回帰ケースのディレクトリ。
- 存在すれば、それらを読み、最初からやり直すのではなく既存のループを **拡張** する（その状態ファイル、runbook、シナリオ形式を再利用する）。

**F. Operational facts**
- コミット規約（ログに conventional commits があるか? commitlint/husky? 署名ポリシー? 決してステージしてはならないファイル、例: `outputs/`, `dist/`, ビルド成果物）。
- 実行のコスト/時間（重いビルド? 長い CI?）-> 予算の判断材料になる。
- クラッシュ/flake の発生箇所。

それから **プロファイルをサマライズ** し、ユーザーに対して明示的に述べてください:
- **セッションが示すあなたの作業対象**（あれば）— 会話からわかる進行中のゴール、そしてそれが git diff と一致するか。
- **Loop kind** — **closed**（drive-to-done）か **open**（watch/react）か。2つのシグナルから分類する: (1) ゴールの動詞/時制 — 終端を示す動詞 → closed（"finish/complete/get green/fix all/完成/緑に"）、継続的/反復的 → open（"watch/monitor/notify me when/poll/alert on/triage incoming/監視/通知/見張る"）; (2) **決め手となるテスト**（これはユーザーへの確認の一文でもある）: *"永続的に真となりループを終わらせる SUCCESS CRITERION を書けるか? Yes → closed。唯一の『基準』が、あなたが反応する条件で、それが反復するなら → open。"* 沈黙/矛盾の場合は **closed をデフォルト** とし（上限付き、停止する）、その仮定を述べる — closed→open の誤分類は永遠に走り続け、より高くつく誤りである。
- **Maturity**（フラグではなくファイルから判断）: スペクトラム上のどこに位置するか — *greenfield*（空 / ブートストラップファイルのみ / マニフェストなし / git 履歴がほとんどない）→ *scaffolded but no gate*（コードは存在するが、テスト/lint/ビルドがない）→ *mature*（本物のゲートが既に存在する）?
- 本物の自動ゲートはあるか? 単一段階か多段階か?
- サイレントに失敗しうる自走式ハーネスはあるか?
- 拡張すべき既存のループインフラはあるか?
- ハードな不変条件 / 編集禁止の境界はあるか?

**「自動チェックなし」** という発見は、*まず kind を通して、それから maturity を通して* 読んでください:
- **kind=open（ウォッチャー）** → 「完了ゲートがない」のは **正しく、欠陥ではない**。4条件の「done が客観的か」テストや Ralph-Wiggum 警告を適用しては **いけない** — それらは closed ループの公理である。open ループの失敗モードは *見逃したイベント（カバレッジギャップ）、アラート疲れ（重複排除なし）、冪等でない二重アクション、サイレントな死* であり — 決して「終了しない」ではない。以下の2つの分岐は **kind=closed** のときにのみ適用される。
- **成熟したリポジトリで、なおゲートがない** → ループはおそらく誤ったツールである。はっきりそう言うこと（良いプロンプト1本のほうが通常は勝る）。
- **グリーンフィールド / 初期** → 「ゲートなし」は想定内であり、まだ何も構築されていない。ループを不適切だと呼んでは **いけない**。ループの *最初の仕事はそのゲートを作ること*（足場 + 最初の失敗する受け入れテスト）である。Step 3 のブートストラップガイダンスと Step 5 の Bootstrap ブロックを参照。

## Step 2 — Goal: propose candidates, confirm scope (AskUserQuestion)

プロファイルから（与えられていれば `$ARGUMENTS` も）、**具体的なゴール候補を2〜3個** 導き出してください。**「進行中の作業を仕上げる」** スコープについては、*セッションから導かれた* ゴール — 会話があなたが取り組んできたことを示すもの — を、git diff と突き合わせて確認したうえで筆頭に置くこと。それが通常もっとも鋭い候補です。

**候補をループに適した作業へ傾けること** — 反復的でマシンチェック可能なもの: CI / テスト失敗のトリアージ、依存関係のバンプ、lint-and-fix パス、flaky テストの再現、スイートを緑にすること、テストの整ったコードでの issue-to-PR。**「done」が判断を要するループに不向きなゴールから遠ざけること** — アーキテクチャの書き直し、認証/決済、本番デプロイ、漠然としたプロダクト作業。ユーザーのゴールがそれらの一つなら、はっきりそう言い、ループの代わりに人間が席に着いた単一のガイド付きプロンプトを推奨すること。

それから `AskUserQuestion` でユーザーに尋ねてください。まず **スコープ** を尋ねること — それがすべてを変えます:

- **A) Finish the in-flight work** — いま取り組まれていること / dirty な作業ツリーを仕上げる。
- **B) Reach the nearest milestone** — 次のまとまったチェックポイント。
- **C) Complete the project to the end** — 最後の到達点まで一気に駆動する。

候補を選択肢に織り込むこと。`$ARGUMENTS` がヒントを運んでいたなら、それを筆頭候補にすること。それから **厳格な SUCCESS CRITERIA を起草**（3〜5個の箇条書き、それぞれ客観的にチェック可能 — 関連する場合はプロファイル D から不変条件を引く）し、ユーザーと確認すること。

**グリーンフィールド / 初期プロジェクト**: コードからゴールを推し量れるものが何もないので、ゴールを *仕様* として扱い、ユーザーから集めること — 何を作るか、スタック/言語、そして *ゲートになる* 受け入れ基準。`SPEC.md` / README に意図があれば読むこと。ここでは SUCCESS CRITERIA はユーザーの受け入れ基準であり、何かから導かれたものではない。

**Open（ウォッチャー）ゴール**: 上記（スコープ A/B/C、SUCCESS CRITERIA）は **closed** の経路である。kind=open なら、成功基準を尋ねるのではなく — 代わりに確認すること: **WATCH TARGET**（観測されるシグナル）、**TRIGGER CONDITION**（反応すべき反復的な述語）、**REACTION**（通知のみ vs アクション）、**RUN MODE**（無期限実行 vs 最初のイベントで停止）。表面的なゴールが本当に曖昧なとき（"handle CI failures" = *この* スイートを緑にする[closed] vs *新しい* 失敗を監視してトリアージする[open]）、**両方** のフレーミングを提示し、決め手となるテストで曖昧さを解消すること。ウォッチャーのゴール適合性: 離散的で観測可能なシグナルを監視するのはループに適している。「監視して曖昧な出力に対して判断を下す」のはループに不向き（アラート疲れ、客観的な述語なし）— 代わりに人間が席に着くことを推奨すること。

*スコープの質問をスキップする* のは、Step 0 が既にスコープ/ゴールを曖昧さなく解決した場合。それでも起草した SUCCESS CRITERIA を素早く確認のため示すこと（インタラクションレベルが最小の場合を除く。その場合は仮定を述べて進める）。

## Step 3 — Gate + stop condition, sized to the project (AskUserQuestion / propose)

- **VERIFY gate**: プロファイル B から構築する。チェックは常に **速い -> 遅い** の順に並べ（typecheck/lint をユニットの前に、ユニットを統合の前に、統合を e2e の前に）、最初の赤で止める — 作業を不合格にできる最も安いチェックを最初に走らせる。この「バックプレッシャーの階段」が、受理された変更あたりのコストに対する主要なレバーである。
  - 単一段階 -> 1つのゲートコマンド + 合格条件。
  - 多段階 -> **二段階ゲート**: 各イテレーションの開始時に走らせる *pre-gate*（例: `build` + フルチェック）と、修正後に走らせる *post-gate*（フルチェックを再実行）。赤い pre-gate はベースラインが既に壊れていることを意味する（HALT）。以前は合格していたチェックを落とす post-gate は、修正が回帰を引き起こしたことを意味する（FREEZE、コミットしない）。
  - 例示テストが唯一のオラクルである場合、可能なら **プロパティ / メタモルフィックチェック** を優先すること（すべての入力に対して真である不変条件、または「入力を並べ替えても結果が変わってはならない」のような関係）— 自分で書いた例示テストはコードの盲点を共有する。
  - **UI / web** 作業では、「drive-and-capture」チェックを加える: 実際に機能を動かし、使用証拠としてアーティファクト（スクリーンショット / GIF）をキャプチャする — 合成的なインタラクションは、ユニットテストが見逃す配線/状態のバグを捕まえ、そのアーティファクトは PR 上の証拠を兼ねる。
  - **グリーンフィールド / 初期（まだゲートはないが、ゴールはそれを構築すること）:** 拒否しないこと — ループが *自分のゲートをブートストラップする* ようにする。イテレーション 0 でプロジェクト（リポジトリ、パッケージマネージャ、スタックのテストランナー）を足場として組み、受け入れ基準を FAILING なテストとしてエンコードする（赤であることを確認する）。そこから先はそのテストコマンドがゲートとなり、ループは赤 → 緑へと駆動する。Step 5 の **Bootstrap block** を加えること。
- **成熟したプロジェクトに自動チェックが存在しない場合**、はっきり警告し、客観的な手動チェックの定義を手伝い、それでも進めるか尋ねること。ゲートが **LLM-as-judge** でなければならない場合は、それを堅牢化すること: maker とは *異なるモデルファミリ* を使い（自己強化バイアスのため同一モデルの judge は自分のゴミを通してしまう）、粗い pass/fail のルーブリック（細かい1〜10スケールではなく）を使い、低信頼の判定は推測せず人間にエスカレートすること。さらに良いのは、judge を **決定論的なアサーション**（値が範囲内 / ファイルが存在 / スキーマが妥当）と AND ゲートとして組み合わせること — 両方が合格したときにのみ done とマークし、失敗したチェックのメッセージをリトライに送り込む。ルーブリックをリポジトリに接地させ（judge には採点前にコード/規約を読ませる、仕様だけでなく）、明示的な **アンチチート軸**（テストの弱体化、大量リネーム、依存関係の入れ替えにフラグを立てる）と **影響範囲の軸**（ゴールよりはるかに広い編集にペナルティを与える）を与えること。
- **STOP taxonomy**: 最低でも成功 + ハードなイテレーション上限 **N**（デフォルト **8**）。プロファイルに応じてラベル付きの停止理由を加える（Step 5 のマッピングを参照）。N と **予算**（イテレーション上限 / wall-clock / no-progress の連続回数）を確認すること。
  - N は *収穫逓減* から見積もること: 到達可能な利得の大半はラウンド 1〜2 に集まる（≈50% その後 ≈25%）ので、〜5〜6 がしばしば適切。天井を超えると、ループは検証済みのコードを再び触り回帰する（振動）。品質が頭打ちになったら、1つの検証手段のイテレーションを増やすのではなく、より多くの *異なる種類* の検証手段（テスト + lint + 自己レビュー + プロパティ）を加える — 「深く、ではなく広く」。

**kind=open の場合、このセクション全体が変わる**（上記すべては closed の経路である）:
- VERIFY ゲートを **TRIGGER CONDITION** に置き換える — *観測されたシグナル* に対する客観的な述語（行われた作業に対する pass/fail ではない）。精度が重要: 誤発火はユーザーにアラートを無視するよう仕込んでしまう。
- STOP taxonomy を **RUN MODE** に置き換える: *run-indefinitely*（定常状態のウォッチャー）または *stop-on-event*（一度発火したら終了）。成功-or-上限はない。
- **重複排除ポリシー**（エッジトリガー / クールダウンウィンドウ）を確認し、ウォッチャーが **アクションする** 場合は、同じイベントへの再発火が二重アクションにならないよう **冪等性キー** を確認すること。
- 指標は **カバレッジ + 精度**（オオカミ少年にならずに本物のイベントを捕まえたか）であって、受理された変更あたりのコストではない。

*Step 0 を尊重する*: 要求が既にゲート、上限、予算、成功 K を与えていたり、ブロックの on/off を強制していたりするなら、それらの値を使い、再度尋ねないこと。Step 0 からのブロック on/off 指示は、Step 5 のプロファイルデフォルトを上書きする。

## Step 4 — Choose the loop runtime (AskUserQuestion)

- **Built-in `/loop` self-paced** — インターバルを省略し、done まで反復する。ゴール完遂に最適。（推奨デフォルト。）
- **Built-in `/loop <interval>`** — 例: `/loop 30m ...`; cadence ベース。インターバルを尋ねる。
- **ralph-loop plugin `/ralph-loop`** — 組み込みの停止機構（`--max-iterations N`, `--completion-promise '<TAG>'`）。

*この質問をスキップする* のは、Step 0 が既にランタイム（およびインターバルが与えられていればそれ）を指名している場合。

**Independent completion check**（`/goal` パターン、**closed ループのみ**）: 「ゲートが合格する」は客観的であり、それについては自己採点で構わない。しかし「*ゴール* が満たされた」は、ゲートに完全には還元できないとき、maker に決めさせるべきではない — 別個のチェッカー（サブエージェント、理想的には異なるモデルで、仕様 + diff を見るが maker の推論は見ないもの）に、ループが完了トークンを出力する前に完了を確認させること。

完了トークン（closed のみ）: 組み込み `/loop` には `FINAL`; ralph-loop には `<promise>DONE</promise>`。

**kind=open の場合**: `/loop <interval>`（cadence ポーリング）または self-paced を使う。**完了トークンと `/goal` チェックは外す** — ウォッチャーには完了がない。open ループが出力してよい唯一のトークンは、*stop-on-event* モードでの `TRIGGERED` センチネルである。ループ本体への1つのヒント（loop-forge が発行できる起動行ではない）: ライブストリームの監視には **Monitor** ツールを使い、wall-clock スケジュールには **cron routine** を使う — どちらもループ内のツール呼び出しである。

## Step 5 — ASSEMBLE: fill the template, include blocks the profile triggers

**ループの kind に合った CORE テンプレート** を選び — **CLOSED CORE**（drive-to-done）または **OPEN CORE**（watch/react）— それから DISCOVER でトリガーが発火した各 OPTIONAL ブロックを加える（kind 適用性の列を尊重すること）。当てはまらないブロックは外す — 1つの `npm test` しかないプロジェクトに二段階ゲートを積んで出荷しないこと。すべての `<...>` プレースホルダを置換すること。

**Output language**: 生成するループプロンプト — およびチャットに向けたサマリ — は、**ユーザーの作業言語**（この会話 / 彼らの要求の言語）でレンダリングすること。*彼らの* 言語をデフォルトとし、決して英語をデフォルトにしないこと。マシン上意味を持つリテラルは変更しないままにすること: シェル / ゲートコマンド、ファイルパス、JSON キー、完了トークン（`FINAL` または `<promise>DONE</promise>`）、そして `ITERATING`。以下の構造的キーワードと `stop_reason` 識別子は安定したラベルとして残してよいが、すべての見出しの説明、指示、散文の行は翻訳すること。以下の英語テンプレートは、ユーザーの言語でレンダリングするための足場であって、逐語的にコピーするテキストではない。

**Profile signal -> block to include:**

| Profile signal (from Step 1) | Add this block |
| --- | --- |
| Multi-stage verify (build + audit/regression) | **Two-stage gate**（pre-gate / post-gate、回帰時は FREEZE-no-commit）; 停止理由 `poisoned-baseline`, `regression` |
| Self-driving harness emitting artifacts | **Observation-validity check**; 停止理由 `unrecoverable-harness`, および `pinata`（クラッシュ） |
| Baseline / golden / `scenarios/` present | **Regression-guard step**: 修正ごとに、根本原因に紐づく最小の回帰ケースを1つ追加する |
| Any autonomous (self-paced) loop | **Budget block** + 停止理由 `no-progress`, `oscillation`, `failure`; **No-progress circuit breaker** |
| Hard invariants / off-limits boundaries (profile D) | SUCCESS CRITERIA + RULES にエンコードする; 停止理由 `scope-boundary` |
| Existing loop infra (profile E) | STATE を既存のファイル + runbook に向ける; シナリオ形式を再利用する |
| Repeats weekly / will run again (profile = recurring) | **Cross-run learnings** ファイルで、ループが実行ごとに賢くなるようにする |
| Unattended / scheduled / overnight run | **Escalation handoff** + **Scheduled-loop safety**（冪等性、外部スケジューラ、段階的な自動承認、意図のデニーリスト、トークン/コスト上限） |
| Many discrete pass/fail criteria | markdown のチェックリストの代わりに **JSON done-ledger** |
| Greenfield / early project (no gate yet) | **Bootstrap block** — イテレーション 0 で足場を組み、最初の失敗する受け入れテストを書き、それからループが赤 → 緑を駆動する |
| Open loop that ACTS (not notify-only) | **Scheduled-loop safety**（冪等性 / デニーリスト / 自動承認）— アクションするウォッチャーはレビューされていない攻撃面である |
| Open loop, run-indefinitely | **Dedup/cursor block** + **Escalation handoff** を on にする（死にゆくウォッチャーは消え去るのではなく引き継がねばならない） |

**Kind applicability**（どのブロックがどの CORE に属するか）:

| Block | CLOSED | OPEN |
| --- | --- | --- |
| Two-stage gate · Regression-guard · No-progress circuit breaker · JSON done-ledger · Bootstrap · Independent completion check | ✅ | ❌（Bootstrap は kind=open のとき **抑制** される） |
| Budget · Cross-run learnings · Escalation handoff · Scheduled-loop safety | ✅ | ✅ |
| Observation-validity check | ✅ | ↳ OPEN core の Liveness/Coverage に畳み込まれる |
| **Dedup/cursor** | ❌ | ✅（open のみ） |
### CLOSED CORE template (drive-to-done; use when kind=closed)

```
# LOOP: <short goal name>

GOAL: <one sentence, objective, checkable>. <runbook path if one exists>

SUCCESS CRITERIA (strict, no soft passes):
- <verifiable criterion 1>
- <criterion 2>
- <criterion 3 — include any hard invariant from profile D>

VERIFY — the gate (run these; never self-grade):
- <verify command 1, e.g. npm run typecheck>   # fastest first
- <verify command 2, e.g. npm test>            # slower last
PASS = <exact pass condition, e.g. all tests green, 0 type errors, exit 0>
- Run the gate fastest -> slowest and STOP at the first red (don't run the slow suite when
  typecheck is already failing). Cheapest signal that can fail the work runs first.

STATE FILE: .loop/state.md   (or existing state file from profile E)
- Read it before starting. This is a resume, not a restart.
- Each iteration, append: what you did / what passed or failed / the single next step.

EACH ITERATION:
1. RE-READ the loop contract (GOAL + SUCCESS CRITERIA + RULES) AND state, then run VERIFY to
   see the current failures.
2. PLAN the single highest-impact next step (just one).
3. EXECUTE the smallest change that advances that step.
4. VERIFY by running the gate; record the result in state.
5. DECIDE: are ALL success criteria met?
   - Yes -> print "<completion token>" and stop.
   - No  -> print "ITERATING" and continue, fixing the weakest criterion first.

STOP WHEN: VERIFY passes every criterion, OR <N> iterations are reached.
ON STOP: summarize what changed, what still fails, and roughly the accept rate.

RULES:
- Never call it done until the gate actually passes. No self-grading.
- maker != checker: on risky changes, re-verify with fresh eyes / a sub-agent.
- Surgical changes only: every diff line must trace back to GOAL. <off-limits from profile D>
- Search before assuming: grep the codebase before claiming a thing is missing or
  reimplementing it — "it's not there" is only true after you've looked.
- No fake done: no placeholders, stubs, or TODOs reported as complete; never delete, skip,
  or weaken a check to make the gate go green.
- Report compactly: a PASS is one line; a FAIL gives {expected / actual / what to fix}.
  Don't re-print an unchanged prior failure — it just poisons the context.
- Re-verify the diff, not the world: iteration 1 checks everything; later iterations re-check
  only the just-changed surface, not the whole output (cheaper, and stops re-litigating
  already-validated content).
- Retry by failure class: rate-limit -> back off; validation fail -> rewrite from the
  feedback (no blind retry); transient 5xx -> retry once or twice then move on; tool
  unavailable -> pause and surface it (don't burn retries).
- Shrink the unit on repeat failure: if the same subtask fails twice, don't retry it as-is
  and don't give up — re-scope to the smallest failing fragment (one function / line / test)
  and attempt that; escalate only after the fragment also fails. (retry -> decompose -> escalate)
- Do not ask questions mid-loop. Make a sensible assumption, note it in state, continue.
```

### OPEN CORE template (watch/react; use when kind=open — no FINAL, runs on cadence or event)

```
# WATCH: <short watch name>

WATCH TARGET: <signal observed — deploy status / app.log / PR #123 comments / the queue>. <runbook if any>
INTENT: keep watching and react each time the trigger fires. This loop has NO "done" —
running until stopped is correct, not a defect.

TRIGGER CONDITION (objective predicate over the observed signal — REPLACES a success gate;
you read reality, not grade your own work):
- FIRE when: <predicate, e.g. a line matching /ERROR|FATAL/ appears; status == "failed"; a new
  unread item; a new comment by someone other than me>
- A recurring condition to REACT to, not a criterion that becomes permanently true. Precision
  matters: a false fire trains the user to ignore alerts.

CURSOR FILE: .loop/cursor.json   (last-seen marker, NOT a done/failed/next ledger)
- Read before each tick. Holds last-seen <id|timestamp|status> + a digest of the last fire
  (for dedup). This is how you compute "what is NEW since the last tick".

EACH TICK (one interval, or one event):
1. OBSERVE: read the current signal; load the cursor.
2. EVALUATE: is the trigger true for something NEW (beyond the cursor)?
   - No  -> do nothing; advance the cursor if needed; wait for the next tick. (Silence is normal.)
   - Yes -> go to 3.
3. DEDUP: already fired (cursor digest / cooldown window)? If yes -> skip. Edge-trigger, not
   level-trigger: do not re-fire while the same condition stays true.
4. REACT (idempotent):
   - NOTIFY: ONE message to <channel: PushNotification / .loop/alerts.md / a GitHub issue /
     chat> with {what fired, the evidence, where, timestamp}.
   - ACT (only if this watcher acts, e.g. auto-restart / file a ticket): stamp with an
     idempotency key = <stable key over the event id> so re-firing cannot duplicate the effect.
5. ADVANCE the cursor (last-seen marker + this fire's digest) and continue.

RUN MODE: <run-indefinitely>   # steady-state watcher; never prints a completion token
  # OR <stop-on-event>: the first time the trigger fires, NOTIFY then print "TRIGGERED" and exit.
There is NO FINAL and NO "all criteria met -> stop" — those are closed-loop notions.

RUNTIME: /loop <interval> for cadence polling. For live-stream watching use the Monitor tool;
for wall-clock schedules use a cron routine — those are in-loop tool calls, not launch lines.

LIVENESS / COVERAGE (a dead watcher looks identical to "all quiet"):
- The trigger must cover EVERY terminal/failure state incl crash / hang / OOM. Ask: "if the
  thing I watch died right now, would this loop emit anything?" If not, widen the predicate.
- Emit a slow heartbeat ("still watching, last tick OK at <time>") so alive vs dead is visible.

STOP WHEN (a watcher's stops — NOT success-or-cap):
- never              : run-indefinitely; stops only when user / scheduler stops it.
- event-fired        : stop-on-event mode handled the fire.            [stop-on-event only]
- watch-target-gone  : the thing watched no longer exists -> notify + exit.
- budget             : optional token/cost/wall-clock cap -> notify + exit (not a goal stop).

RULES:
- React to reality, don't grade your own work — correctness = coverage + precision.
- maker != checker: if the watcher ACTS, verify the action before its side effect — don't let
  the actor wave through its own act.
- Surgical changes only: react only to what the trigger matched; don't "fix things while
  you're here".
- Search before assuming: confirm the signal is real (read/grep the source) before firing —
  "nothing happened" is only true after you've looked.
- No fake done: never fabricate or suppress an observation to stay quiet, and never weaken the
  trigger to silence it — a fire must reflect a real event.
- Edge-trigger, not level-trigger: one notification per NEW occurrence; suppress until the
  state CHANGES or the cooldown elapses.
- Idempotent actions: any side effect must be safe to re-run on the same event (no double
  file / restart / post).
- Report compactly: a fire is one line {trigger, evidence, where, when}; silence prints nothing.
- Do not ask questions mid-loop. Make a sensible assumption, note it in the cursor, continue.
```

### OPTIONAL blocks (include per the table above)

**Two-stage gate** (closed only) — replace the CLOSED CORE `VERIFY` block and fold these into EACH ITERATION:
```
VERIFY — two-stage gate (never self-grade):
- pre-gate  (start of iteration): <build> && <full check>
- post-gate (after the fix):      <full check>
PASS = <full check green + baseline/regression audit shows 0 regression>
- pre-gate RED  -> HALT  (stop_reason=poisoned-baseline; the baseline is already broken)
- post-gate drops a previously-passing check -> FREEZE, do NOT commit (stop_reason=regression)
```

**Observation-validity check** — insert into EACH ITERATION right after driving the harness:
```
- After driving the harness, validate the observation BEFORE trusting it:
  blank/baseline-identical screenshot, empty snapshot, or frozen run
  -> HALT (stop_reason=unrecoverable-harness). A crash -> HALT (stop_reason=pinata).
```

**Regression-guard step** — insert into EACH ITERATION after the fix, before the post-gate:
```
- Add ONE minimal regression case (<scenarios path>/<name>) that asserts the violated
  invariant, tied to the root-cause fix. One fix + one guard per commit.
```

**Budget block** — add under STATE FILE:
```
BUDGET (write into state): iteration cap <N> / wall-clock <T> / no-progress streak <P> /
token+cost cap <C> (soft-pause + notify at 85%, hard stop at 100%).
```

**No-progress circuit breaker** — add to EACH ITERATION (mechanistic, complements the
no-progress stop reason):
```
- Hash {tool name + args} for each action this iteration and keep a short window. The same
  action repeated (3rd identical call, or >85% similar plan/action across iterations) means
  stuck -> stop_reason=no-progress. Don't keep paying for a spin.
```

**Cross-run learnings** — for loops that will run again; add a learnings file + steps:
```
LEARNINGS FILE: .loop/learnings.md  (re-read at the START of every run, before the contract)
- On any recurring failure, write ONE durable rule (e.g. "v1/users is deprecated, use v2").
- Prefer category-level prevention over a single regression case: a rule that kills the
  whole class of bug, folded into lint/AGENTS.md where it can be enforced.
```

**Escalation handoff** — for unattended/scheduled runs; replaces silent death on a dead-end:
```
ON DEAD-END (failure / budget / unrecoverable-harness): do NOT die silently. Write a
context-rich handoff (what was tried, last error, where it stopped, run_id) to <inbox:
a file / GitHub issue / channel>. A run that found nothing actionable archives itself
quietly. Treat "escalate to human with full context" as a success path, not a failure.
```

**Scheduled-loop safety** — for cron / interval / overnight runs:
```
- Idempotency: stamp each side-effecting apply with an idempotency key; on resume, a node
  re-runs from its start, so duplicate effects must be impossible.
- Durable schedule: drive recurring runs from an EXTERNAL scheduler (OS cron / CI / Actions
  with a per-loop concurrency group, cancel-in-progress=false) — in-process timers die on
  restart and don't auto-recover.
- Auto-approve boundary (tiered): safe reads/search auto-run; in-repo file writes auto-run
  (reviewable via git); shell / external calls / out-of-repo writes / subagent spawns are
  gated. Default trust boundary = this git repo only.
- Intent deny-list (judge real impact, not surface text): never force-push, mass-delete,
  exfiltrate secrets, disable logging, install keys/cronjobs, push to main, or deploy to
  prod without explicit human sign-off. Anything the loop chose on its own is unauthorized.
- Security tax (unattended = an unreviewed attack surface): put security checks IN the gate
  (secret scan, dependency audit, SAST) so insecure code can't auto-merge; require a human
  approval gate before anything irreversible (merge to main, deploy, dependency changes).
- Hygiene: don't log credentials (sanitize loop logs); audit any skill/connector source
  before the loop uses it (prompt-injection vector); re-audit the loop's permissions on a
  cadence rather than letting scope creep accumulate.
```

**JSON done-ledger** — replace the markdown success checklist when criteria are many/discrete:
```
DONE LEDGER: .loop/done.json  = [{ "criterion": "...", "status": "pass|fail",
"verified_by": "<gate output / command>" }]
- A model rewrites JSON less casually than a markdown [x]; status may only go to "pass" with
  a real verified_by. The loop is done only when every status is "pass".
```

**Dedup/cursor block** (OPEN only) — the watcher's failure-mode defense; fold into the OPEN core:
```
- Edge-trigger suppression: keep a digest of the last fire in .loop/cursor.json; the same
  condition staying true must NOT re-fire — only a NEW occurrence (or after the cooldown) fires.
- Last-seen cursor: persist last id/timestamp/status so each tick computes "what is new".
- Idempotency key (if the watcher acts): a stable key over the event id; re-handling the same
  event must be a no-op (no double ticket / restart / post).
```

**Bootstrap block** — for greenfield/early projects (**closed only — suppressed when
kind=open**: a watcher has no acceptance tests to fail); prepend as ITERATION 0 (runs once):
```
ITERATION 0 — bootstrap the gate (run once, before the normal loop):
- Scaffold the project: init the repo, the package manager / project file, and the stack's
  standard test runner. Keep it minimal — only what the SUCCESS CRITERIA require.
- Encode each SUCCESS CRITERION as a FAILING acceptance test; run them and confirm RED
  (a gate that can't fail yet is not a gate).
- Commit the scaffold + red tests. From here, <test command> is the VERIFY gate and the
  normal loop drives red -> green.
```

**Extended STOP taxonomy** (closed only) — replace the CLOSED CORE `STOP WHEN` line; label every halt:
```
STOP WHEN (label each halt with stop_reason in the log):
- success              : <K consecutive clean iterations, e.g. K=3>
- no-progress          : <P> iterations new-nothing, or repeated tool-call/plan (circuit breaker)
- oscillation          : same problem-fix pair repeated 3x
- failure              : one problem fails to fix after 3 tries
- budget               : iteration / wall-clock / token+cost cap reached
- escalate             : dead-end handed off to a human with full context  [unattended only]
- regression           : post-gate dropped a previously-passing check   [two-stage only]
- poisoned-baseline    : pre-gate already red                            [two-stage only]
- unrecoverable-harness: blank/empty/frozen observation                  [harness only]
- pinata               : crash                                           [harness only]
- scope-boundary       : would touch an off-limits area / exceeds turn cap [invariants only]
```

`<completion token>` = `FINAL` for built-in `/loop`, or `<promise>DONE</promise>` for
ralph-loop. Use the exact `<N>`/`<K>`/`<P>`/`<T>` the user confirmed.

## Step 6 — OUTPUT (show + save)

0. 組み立てたプロンプトと state ファイルが、**ユーザーの作業言語**で書かれていることを確認する
   （Step 5 を参照）。機械的に意味を持つリテラルだけは、そのまま残す。
1. `.loop/` が存在しなければ作成する（または profile E の既存 loop ディレクトリを再利用する）。
2. 組み立てたプロンプトを `.loop/<slug>.md` に保存する — slug はゴールから取った短い説明的な識別子にする
   （例: `.loop/sources-harvest.md`、`.loop/qa-green.md`）。`loop-prompt.md` をデフォルトにするのは、
   プロジェクトに唯一の loop しかない場合だけにする。**loop ファイルが既に存在する場合は、上書きしてしまわない
   よう別の slug を使う**（1 つのリポジトリは複数の loop を持てる）。
3. state ファイルが無ければ初期化する。**Closed** → `.loop/<slug>-state.md`（またはプロジェクトの
   既存 state ファイル）:
   ```
   # Loop state — <short goal name>

   ## Budget
   iteration cap <N> / wall-clock <T> / no-progress <P>   (omit if no budget block)

   ## Done
   (nothing yet)

   ## Failed / blocked
   (nothing yet)

   ## Next step
   <first concrete step toward the goal>
   ```
   **Open** → 代わりに `.loop/<slug>.cursor.json` を初期化する（進捗台帳ではなく、最後に見たマーカー）:
   ```
   { "last_seen": null, "last_fired_digest": null, "note": "<watch target>" }
   ```
4. **貼り付けてすぐ実行できる起動行を先頭に置く** — これはユーザーが実際に実行するものなので、
   最初に、ユーザーの作業言語で、**ファイル参照の形式**で書く（`/loop` に保存ファイルを指し示させ、
   loop が反復ごとに自身の契約を読み直すようにする — プロンプト全文を貼り付けるよりはるかに親切だ）。
   state/cursor ファイルも併記する。テンプレート:
   - self-paced (closed): `/loop <saved file> の手順に従って <short goal> を回して。state は <state file>。`
     （英語: `/loop follow <saved file> to <short goal>; state in <state file>.`）
   - interval / open: `/loop <interval> <saved file> ... (cursor は <cursor file>)`。
   - ralph-loop: `/ralph-loop <saved file> の手順に従って ... --max-iterations <N> --completion-promise '<promise>DONE</promise>'`。
   次に、**起動行の下に**、透明性と編集のために、組み立てたプロンプト全文を出力する。
5. 機能する順序とコストの注意点で締めくくる。**種別に合わせること**:
   - **closed**: *手動で 1 回実行して証明する -> それを loop 化する -> スケジュールする*。**受理された変更
     1 件あたりのコスト**に注意する — 出力の半分以上を捨てているなら、再実行する前にゲートを直すこと。
   - **open**: *実際のイベント 1 件でトリガーが発火することを証明する -> dedup でそれを包む -> スケジュール／
     永続化する*。**カバレッジと偽陽性率**に注意する — 狼少年のように騒ぐ watcher はミュートされ、黙りこむ
     watcher は無いよりも悪い。

ここで止まる。loop の実行を始めてはいけない — プロンプトを生成すること自体が仕事のすべてだ。
