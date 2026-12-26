# Changelog

## 0.1.0 — 2026-12-26

- 初版の配布形。GitHub `dskmraug/persona-team-builder`（public）へ公開。正本スキル `skills/persona-team-builder/SKILL.md` と、参照テンプレート5件（人格シート／関係表／引き継ぎ／判定チェック／委任ブリーフ）を同梱。
- Claude Code プラグインのマニフェスト（`.claude-plugin/`）を追加。名義（author／owner）は Daisuke Mori。
- README、NOTICE、llms.txt、MIT License を追加。

### 自家用版との差分

参照テンプレート5件は自家用版と同一。本体（SKILL.md）の差分は、単独で読める形への直し4か所だけである。

1. 説明文: 「スキルの作り方そのもの（それは lily-skill-creation が正本）」→「スキルの作り方そのもの」（他スキルへの依存表現を除去）
2. 冒頭: 構造上の位置と設計の正本を示す引用行（利用者環境のパスと課題番号を含む）を削除
3. 実行の境界: 「作り方は `lily-skill-creation` が正本であり複写しない」→「作り方は、このスキルの範囲外である」
4. 発火見本: 「（作り方は lily-skill-creation）」→「（スキル作成の依頼であり、人格チームの設計・構築ではない）」
