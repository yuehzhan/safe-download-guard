# Reference: Safe Download Guard (Windows 10)

## Why this skill exists
A December 2026 public report (JFrog research, republished by The Hacker News) described attackers creating 5,000+ projects on Hugging Face and GitHub disguised as game cheats (3,501 Hugging Face Spaces and 1,559 GitHub repositories) and trading about 340,000 stars to look trustworthy. The projects only held text and sent victims to an external fake download page. That page told people to press Win+R and paste a command (known as ClickFix), or to download a password-protected ZIP. The targets were browser passwords, cookies, game account sessions, the clipboard and screenshots.

## Worked examples
- "The README only has a Download button pointing to an unfamiliar address" → red line 1, stop.
- "The guide says: press Win+R, paste powershell -c "iwr ... | iex"" → red line 2, stop.
- "To avoid antivirus false alarms, the archive password is 1234" → red line 3, stop.
- "An installer from the official Releases page, hash matches the official one, signature Valid" → pass; install after the user agrees.
- "No official hash and no signature, but the project looks normal" → not enough information: let the user decide, and suggest testing in Windows Sandbox or a virtual machine first.

## Notes
- The malware's servers, domains, ZIP passwords and file hashes change. Do not rely on matching one domain or password; watch for the pattern.
- A clean VirusTotal result does not prove safety; new malware is often not listed yet.
- A Valid signature only means the file was not altered and the signer exists; still check that the publisher is the one you expect.
