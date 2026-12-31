# persona-team-builder

サブエージェントや担当AIに人格を与えて役割分担させるチームを、設計から構築まで進めるためのスキルです。

- 正本スキル: `skills/persona-team-builder/SKILL.md`（エージェント非依存）
- Claude Code: このフォルダはプラグインとして読み込めます（`.claude-plugin/plugin.json`）
- Codex: スキルフォルダを `~/.codex/skills/` へ置く形で使えます
- Muse: カスタムスキル置き場へスキルフォルダを置く形で使えます
- Antigravity CLI: スキルフォルダを `~/.gemini/config/skills/` へ置く形で使えます
- LLM向け索引: `llms.txt`
- 版: 0.1.4
- 公開先: https://github.com/dskmraug/persona-team-builder （名義: Daisuke Mori）

## できること

人格を持つ担当チームについて、次の組み立て成果物を実際に作るところまでを案内します。

- 向く場面／向かない場面の判定（人格を付けない、という結論も含みます）
- 人格シート（1人1枚の定型。人格シートのテンプレート同梱）
- 関係表（人格同士の関係を、ペアごとに双方向で定義する）
- 窓口と振り分け（統括役1人への集約と、専門役への振り分け表）
- 部屋分けと引き継ぎの定型（代替わりしても口調と未完了が保たれる形）
- 委任ブリーフの型（最初の成果物／完了条件／検証方法／触らない範囲）
- 費用の関門（必要な人格だけ呼ぶ、報告は要点とリンクだけ、並行数と反復の上限、変化なしの見守りは沈黙）
- 証拠を優先する検証役の置き方（人格の自己申告だけでは完了にしない）

## できないこと

- エージェントの実行基盤や自動生成ツールではありません。人格を付けた担当を実際に動かす仕組みは、利用側の環境が持ちます
- スキルの作り方そのもの（分類、説明文の最適化、発火検証、登録、配布）は扱いません
- 単発の作業、正確さ最優先で人格がノイズになる場面には向きません（スキル本体が最初に判定します）

## 入れ方

スキルフォルダへ置く形が基本です。本体だけでなく、`skills/persona-team-builder/references/` フォルダまで読み取れる置き方・許可で入れてください（参照ファイルへアクセスできない置き方だと、途中で止まります）。

```bash
# 例: Claude Code のユーザースキル置き場へ
cp -r skills/persona-team-builder ~/.claude/skills/

# 例: Codex のユーザースキル置き場へ
cp -r skills/persona-team-builder ~/.codex/skills/

# 例: Muse のカスタムスキル置き場へ（置き場のパスは環境により異なります）
cp -r skills/persona-team-builder ~/workspace/custom-skills/

# 例: Antigravity CLI の全体用スキル置き場へ
cp -r skills/persona-team-builder ~/.gemini/config/skills/
```

Claude Code のプラグインとして試す場合:

```bash
claude --plugin-dir ./persona-team-builder
```

## 使い方

人格チームを作りたい、組み直したい、という依頼でスキルが発火します。進み方は次の7段です。

1. 判定 ― 向く／向かないを通し、向かなければ人格なし（役割だけの分担）を返します
2. 窓口を1人決める ― 統括役と、利用者への報告先の固定
3. 人格シートを書く ― 必要最小限から。標準の出発点は「統括役＋専門役1人＋検証役」の3枠
4. 関係を対で書く ― 役割表との一番の違いです。省略しません
5. 部屋分けと引き継ぎ ― 話題ごとに部屋を分け、引き継ぎは定型で渡します
6. 費用の関門を先に置く ― 後付けにしません
7. 検証役を置き、小さく試す ― 効果が見えたときだけ広げます

## 構成

```
.claude-plugin/   Claude Code プラグインのマニフェスト
skills/           正本スキル（SKILL.md + references/ テンプレート5件）
README.md         このファイル
CHANGELOG.md      版の履歴（自家用版との差分もここに記録）
NOTICE            帰属と変更の明示
llms.txt          LLM向け索引
LICENSE           MIT License
```

## サポート

Issue は歓迎します。不具合や分かりにくい点があれば、修正・更新で対応します（対応時期はお約束しません）。

## ライセンス

MIT License（`LICENSE` を参照）。
