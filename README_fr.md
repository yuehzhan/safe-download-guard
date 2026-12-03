# Gardien de téléchargement sécurisé (skill safe-download-guard, Windows / Linux)

[English](README.md) | [繁體中文](README_zh-TW.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Español](README_es.md) | [Français](README_fr.md)

> La version anglaise fait foi ; ce fichier est une traduction française.

Deux courtes compétences qui empêchent un agent IA (ou une personne) d'installer un logiciel malveillant caché derrière de faux projets GitHub ou Hugging Face. Copiez le dossier de votre système dans le dossier de compétences de votre agent.

- [`windows/`](windows/SKILL.md) : pour les PC Windows 10 et 11 (vérification du hachage et de la signature avec PowerShell, Windows Sandbox).
- [`linux/`](linux/SKILL.md) : pour les machines Linux et les environnements cloud (vérifications sha256 / GPG, installation au niveau utilisateur).

Chaque dossier contient un `SKILL.md` (les règles) et un `reference.md` (contexte et exemples, à lire seulement au besoin). Les compétences sont rédigées en anglais uniquement ; le README existe en plusieurs langues.

Ces fichiers ne contiennent aucun programme qui se connecte seul au réseau, ni compte intégré.
