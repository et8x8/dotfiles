# 共有スキルのテンプレート

- このディレクトリの `SKILL.md` が、Codex・Claude Code・Antigravity に配布する共有スキル本文の正本です。
- 共有本文はここで編集し、配布先の `home/dot_codex/skills`、`home/dot_claude/skills`、`home/dot_agents/skills` には薄い `SKILL.md.tmpl` から参照させます。CLI固有のメタデータやテンプレート引数だけを配布先に置きます。
- 変更後は `chezmoi --source "$PWD" cat <対象>` で各配布先をレンダリングし、共有本文との一致と `git diff --check` を確認します。
- 外部スキルは `home/.chezmoiexternal.toml` で管理するため、ここに複製しません。

## スキル一覧

手動はスラッシュコマンドで呼び出せるスキル、自動はエージェントが文脈によって呼び出せるスキルです。

| スキル名 | 概要 | 手動 | 自動 |
| --- | --- | :---: | :---: |
| `ask-in-browser` | エージェント標準の質問ツールが使えない場合に、複数の質問を1問ずつブラウザに表示して回答または保留を受け取る | ✓ | ✓ |
| `create-voicevox-song-musicxml` | 楽譜PDFからVOICEVOX Song向けMusicXMLを作成する | ✓ |  |
| `gh-publish-pr` | 承認済みの変更をコミット・pushし、GitHub pull requestを作成または更新する | ✓ |  |
| `grill-spec` | 質問を通じて要件定義と基本設計を固め、`REQUIREMENTS.md` と `SPECIFICATION.md` に文書化する。それらに基づく実装も行い、画面は `DESIGN.md` に従って実装する | ✓ |  |
| `multi-source-research` | Web・複数文書・データベースを調査し、結果を統合する |  | ✓ |
| `naming-conventions` | 人間が読む文章におけるプロジェクト固有名詞の書き方を適用する |  | ✓ |
| `prefer-cli-generators` | ファイルを生成・追加・削除するコマンドがあれば、手書きせずにそのコマンドを使う。コマンドがなければ最新の値を確認してから書く |  | ✓ |
| `optimize-skill` | スキルの文章を、機能を保ったまま削除・修正・加筆して最適化する | ✓ | ✓ |
| `review-ssot` | プロジェクト直下の `ssot/`（`design`・`order`・`proof`）をレビューし、矛盾や仕様不足・誤字脱字を指摘する | ✓ | ✓ |
| `write-user-docs` | 対象読者を決め、前提知識を仮定せずに順に読めて、手順書なら冒頭から実行して作業を完了できるユーザー向け文書を作る | ✓ | ✓ |
