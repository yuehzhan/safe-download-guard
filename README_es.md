# Guardián de descargas seguras (skill safe-download-guard, Windows / Linux)

[English](README.md) | [繁體中文](README_zh-TW.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Español](README_es.md) | [Français](README_fr.md)

> La versión en inglés es la oficial; este archivo es una traducción al español.

Dos habilidades breves que evitan que un agente de IA (o una persona) instale malware escondido tras proyectos falsos de GitHub o Hugging Face. Copia la carpeta de tu sistema a la carpeta de habilidades de tu agente.

- [`windows/`](windows/SKILL.md): para PC con Windows 10 y 11 (comprobación de hash y firma con PowerShell, Windows Sandbox).
- [`linux/`](linux/SKILL.md): para máquinas Linux y entornos en la nube (comprobaciones sha256 / GPG, instalación a nivel de usuario).

Cada carpeta tiene un `SKILL.md` (las reglas) y un `reference.md` (contexto y ejemplos; se lee solo cuando hace falta). Las habilidades están solo en inglés; el README está disponible en varios idiomas.

Los archivos no contienen programas que se conecten a la red por sí solos ni cuentas integradas.
