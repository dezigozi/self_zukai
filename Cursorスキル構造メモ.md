# Cursor スキル構造メモ
作成日: 2026-03-24

---

## スキルが使われる仕組み

```
ユーザーが指示する
「この文字起こしを図解して」
        │
        ▼
Cursorが description を読んで
どのスキルを使うか判断する
        │
        ▼
該当する SKILL.md を読む
        │
        ▼
SKILL.md の指示に従って
references/ を読みに行く
        │
        ▼
実行
```

---

## スキルには2つの置き場がある（幹と枝）

```
幹（どのプロジェクトを開いていても使える・常時）
━━━━━━━━━━━━━━━━━━━━━━━━━━━
~/.cursor/skills-cursor/
├── create-skill/SKILL.md        ← スキル作成
├── create-rule/SKILL.md         ← ルール作成
└── update-cursor-settings/      ← 設定変更
    SKILL.md

枝（そのプロジェクトを開いたときだけ使える）
━━━━━━━━━━━━━━━━━━━━━━━━━━━
personal-visual-explainers/
└── .claude/skills/
    ├── meeting-diagram/          ← 会議図解スキル ★自分用
    │   ├── SKILL.md             （ルーター：入力タイプ判別）
    │   └── references/
    │       ├── input-transcription.md  ← 文字起こし専用
    │       ├── html-structure.md       ← HTMLテンプレート
    │       ├── exemplar.md             ← 成功パターン
    │       └── architecture.md        ← 設計メモ
    │
    ├── creating-skills/          ← スキル作成スキル
    └── creating-visual-explainers/  ← 汎用図解スキル
```

---

## 幹→枝→葉の連結は今のCursorではできない

```
やりたかったこと（理想）
━━━━━━━━━━━━━━━━━━━━
幹（~/.cursor/）
  └─→ 枝（プロジェクトのreferences/）
        └─→ 葉（具体的な処理）

どのプロジェクトを開いていなくても動く！

壁
━━━━━━━━━━━━━━━━━━━━
幹のSKILL.mdから枝を読もうとすると
パスをハードコードする必要がある
  → プロジェクトが変わったら使えなくなる
  → 「どこでも動く」という目的が崩れる

現実的な落とし所
━━━━━━━━━━━━━━━━━━━━
幹（~/.cursor/）     ← 汎用ワークフローだけ書く
枝（.claude/skills/） ← プロジェクト固有のルールを上書き
```

---

## 実際の使い方

```
① Cursorで personal-visual-explainers を開く
        │
        ▼
② チャットに文字起こしテキストを貼り付ける
        │
        ▼
③「この文字起こしを図解して」と指示する
        │
        ▼
④ meeting-diagram スキルが自動で起動する
        │
        ▼
⑤ HTMLダッシュボードが生成される
```

---

## 新しい入力タイプを追加したいときは

```
① references/input-{タイプ}.md を新規作成

例：売上データを図解したい
→ references/input-data.md を作成

② SKILL.md のテーブルに1行追加するだけ

| 売上・KPIデータ | 数値・表形式 | references/input-data.md |
```
