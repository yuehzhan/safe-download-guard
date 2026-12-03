# 安全下载守门员技能（safe-download-guard skill，Windows / Linux）

[English](README.md) | [繁體中文](README_zh-TW.md) | 简体中文 | [日本語](README_ja.md) | [한국어](README_ko.md) | [Español](README_es.md) | [Français](README_fr.md)

> 以英文版为准，本文件为简体中文翻译。

两份简短的技能，避免 AI 助手（或人）被 GitHub、Hugging Face 上的假项目骗去安装木马。把对应系统的文件夹复制到你的助手技能文件夹即可。

- [`windows/`](windows/SKILL.md)：给 Windows 10 与 11 电脑（PowerShell 比对哈希与签名、Windows Sandbox）。
- [`linux/`](linux/SKILL.md)：给 Linux 机器与云端环境（sha256、GPG 校验，用户级安装）。

每个文件夹有 `SKILL.md`（规则）和 `reference.md`（背景与判断示例，需要时才读）。技能本体只有英文，说明文件（README）提供多种语言。

本项目的文件不含会自己联网的程序，也没有内置账号。

请复制整个文件夹（需同时包含 `SKILL.md` 与 `reference.md`）。

许可：[MIT](LICENSE)。这些技能是经验法则式的辅助，按现状提供：能帮助 Agent 避开常见陷阱，但无法拦下所有恶意程序，也不能取代杀毒软件或沙盒。
