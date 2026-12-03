# 安全ダウンロード・ガード スキル（safe-download-guard skill, Windows / Linux）

[English](README.md) | [繁體中文](README_zh-TW.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Español](README_es.md) | [Français](README_fr.md)

> 英語版が正本です。このファイルは日本語訳です。

AI エージェント（や人）が、GitHub や Hugging Face の偽プロジェクトに隠れたマルウェアをインストールしてしまうのを防ぐ、短いスキルが 2 つ入っています。お使いの OS のフォルダをエージェントのスキルフォルダにコピーしてください。

- [`windows/`](windows/SKILL.md): Windows 10・11 PC 向け（PowerShell でのハッシュと署名の確認、Windows Sandbox）。
- [`linux/`](linux/SKILL.md): Linux マシンやクラウド環境向け（sha256 / GPG の確認、ユーザー権限でのインストール）。

各フォルダには `SKILL.md`（ルール）と `reference.md`（背景と具体例。必要なときだけ読む）があります。スキル本体は英語のみで、README は複数言語で提供しています。

これらのファイルには、自分でネットワークに接続するプログラムも、組み込みアカウントもありません。

フォルダ全体（`SKILL.md` と `reference.md` の両方）をコピーしてください。

ライセンス：[MIT](LICENSE)。これらのスキルは経験則に基づく補助で、現状有姿で提供されます。エージェントが一般的な罠を避ける助けにはなりますが、すべてのマルウェアを防げるわけではなく、ウイルス対策ソフトやサンドボックスの代わりにもなりません。
