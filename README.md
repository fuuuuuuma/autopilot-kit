# オートパイロット・キット（autopilot-kit）

**AI に「ゴールまで自走」させるための、日本語ファースト・キット。**
ラフな依頼を“検証できる `/goal` 契約”に整え、いまのプロジェクトに合った“`/loop` プロンプト一式”まで組み上げる――その 2 つの道具を 1 つにまとめました。

> 🎁 これは配布用のギフト版です。土台は 2 つの優れた MIT オープンソース（[goal-setter](https://github.com/gotalab/goal-setter-skill) / [makeloop](https://github.com/usedhonda/makeloop)）。本キットはそれらを日本語ファーストに再構成・改名した派生版で、原典への謝辞とライセンス全文は [CREDITS.md](CREDITS.md) に明記しています。

---

## 収録ツール

### 1. `goal-compass`（スキル）— ゴールを整える
ラフな依頼を、「**何ができたら完了か / 何で確かめるか / 何を壊してはいけないか / どこで止まるか**」を備えた短い `/goal` に整形します。手順を細かく固定するのではなく、“結果と証拠”を固定するのが肝。長時間・反復する自律タスクの前に、まずゴールの輪郭を決めるための道具です。

- 起動: 「〜を `/goal` にして」「ゴールを整えて」のように頼むと自動で立ち上がります（Codex / Claude Code 対応）。
- 補助: `skills/goal-compass/scripts/validate_goal_length.py` で `/goal` の長さがランタイム上限に収まるか検証できます。
- 例と仕様: [docs/goal-compass-examples.ja.md](docs/goal-compass-examples.ja.md) / [docs/goal-compass-runtime.ja.md](docs/goal-compass-runtime.ja.md)

### 2. `/loop-forge`（コマンド）— ループを組む
いまのプロジェクトを読み込み、**検証ゲート・状態（cursor）・停止条件**を備えた、貼ってすぐ回せる `/loop` プロンプト一式を生成します。ループ工学のベストプラクティス（自己採点しない本物のゲート、再開できる状態、無限ループを防ぐ停止条件）に沿って、プロジェクトの成熟度に合わせた“ちょうどいい”ループを出力します。

- 使い方: `/loop-forge <ゴールのヒント（任意）>`
- 出力言語: 会話の言語（日本語ならそのまま日本語の `/loop` プロンプトが出ます）
- 設計メモ: [reference/loop-engineering-notes.md](reference/loop-engineering-notes.md) ／ 雛形: [templates/loop-prompt.tmpl.md](templates/loop-prompt.tmpl.md)

---

## インストール（Claude Code）

ローカルのこのフォルダをそのまま登録できます:

```
/plugin marketplace add /path/to/autopilot-kit
/plugin install autopilot-kit@autopilot-kit
```

GitHub などに公開した場合は、`add` にそのリポジトリ URL を渡してください。

## 使い方の流れ

1. **ゴールを整える** — 「○○を実現する `/goal` にして」と頼む → `goal-compass` が完了条件つきの `/goal` を起草。
2. **ループを組む** — `/loop-forge` を実行 → そのゴールに向かう `/loop` プロンプト一式を生成。
3. **回す** — 生成された `/loop`（または `/goal`）をそのまま実行して、AI に自走させる。

> 併せて、用途別の `/loop` プロンプト 100 選やテンプレは「**/loop プロンプト集**」LP も参照してください。

---

## ライセンス / クレジット

- 本キット: MIT（[LICENSE](LICENSE)）— © 2026 河村風真 (fuuuuuuma)
- 土台にした原典（MIT）への謝辞とライセンス全文: [CREDITS.md](CREDITS.md)

自由に使って、改変して、配ってかまいません。原典の著作権表示（CREDITS.md）だけ一緒に残してくださいね。
