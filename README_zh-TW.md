# 安全下載守門員技能（safe-download-guard skill，Windows / Linux）

[English](README.md) | 繁體中文 | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Español](README_es.md) | [Français](README_fr.md)

> 以英文版為準，本檔為繁體中文翻譯。

兩份簡短的技能，避免 AI 助手（或人）被 GitHub、Hugging Face 上的假專案騙去安裝木馬。把對應系統的資料夾複製到你的助手技能資料夾即可。

- [`windows/`](windows/SKILL.md)：給 Windows 10 與 11 電腦（PowerShell 比對雜湊與簽章、Windows Sandbox）。
- [`linux/`](linux/SKILL.md)：給 Linux 機器與雲端環境（sha256、GPG 校驗，使用者層級安裝）。

每個資料夾有 `SKILL.md`（規則）和 `reference.md`（背景與判斷範例，需要時才讀）。技能本體只有英文，說明文件（README）提供多種語言。

本專案的檔案不含會自己連網的程式，也沒有內建帳號。

請複製整個資料夾（需同時包含 `SKILL.md` 與 `reference.md`）。

授權：[MIT](LICENSE)。這些技能是經驗法則式的輔助，依現狀提供：能幫助 Agent 避開常見陷阱，但無法攔下所有惡意程式，也不能取代防毒軟體或沙盒。
