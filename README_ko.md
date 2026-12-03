# 안전 다운로드 가드 스킬 (safe-download-guard skill, Windows / Linux)

[English](README.md) | [繁體中文](README_zh-TW.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Español](README_es.md) | [Français](README_fr.md)

> 영어판이 기준이며, 이 파일은 한국어 번역입니다.

AI 에이전트(또는 사람)가 GitHub, Hugging Face의 가짜 프로젝트 뒤에 숨은 악성코드를 설치하지 않도록 막아 주는 짧은 스킬 두 개입니다. 사용 중인 OS의 폴더를 에이전트의 스킬 폴더에 복사하세요.

- [`windows/`](windows/SKILL.md): Windows 10·11 PC용 (PowerShell로 해시와 서명 확인, Windows Sandbox).
- [`linux/`](linux/SKILL.md): Linux 머신과 클라우드 환경용 (sha256 / GPG 확인, 사용자 수준 설치).

각 폴더에는 `SKILL.md`(규칙)와 `reference.md`(배경과 예시, 필요할 때만 읽음)가 있습니다. 스킬 본문은 영어만 제공하고, README는 여러 언어로 제공합니다.

이 파일들에는 스스로 네트워크에 접속하는 프로그램도, 내장 계정도 없습니다.

폴더 전체(`SKILL.md`와 `reference.md` 모두)를 복사하세요.

라이선스: [MIT](LICENSE). 이 스킬은 경험 법칙 기반의 보조 수단이며 있는 그대로 제공됩니다. 에이전트가 흔한 함정을 피하도록 돕지만 모든 악성코드를 막을 수는 없고, 백신이나 샌드박스를 대체하지 않습니다.
