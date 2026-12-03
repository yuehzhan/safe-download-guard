# Safe Download Guard (Windows / Linux)

English | [繁體中文](README_zh-TW.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Español](README_es.md) | [Français](README_fr.md)

Two short agent skills that stop an AI agent (or a person) from installing malware hidden behind fake GitHub / Hugging Face projects. Copy the folder for your system into your agent's skills folder.

- [`windows/`](windows/SKILL.md): for Windows 10 and 11 PCs (PowerShell hash and signature checks, Windows Sandbox).
- [`linux/`](linux/SKILL.md): for Linux machines and cloud boxes (sha256 / GPG checks, user-level installs).

Copy the whole folder (it must contain both `SKILL.md` and `reference.md`). Each folder has a `SKILL.md` (the rules) and a `reference.md` (background and worked examples, read only when needed). The skills are written in English only; the README is available in 7 languages. The English README is authoritative.

The files contain no programs that call the network on their own and no built-in accounts.

License: [MIT](LICENSE). These skills are a rule-of-thumb aid provided as is: they help an agent avoid common traps but cannot catch every kind of malware, and they do not replace antivirus software or a sandbox.
