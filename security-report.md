# BotLegger 0.25.0 security report

**All 10 checks passed.** 25 known exceptions were reviewed and kept (6 low risk, 19 no risk); they are listed at the end.

Built from commit `c608853e5c96` on 2026-11-28. Every check ran on the release's own commit and files, and the release is not published unless all of them pass.

## Checks

| Check | Tool | Result |
|-------|------|--------|
| Leaked credentials anywhere in the git history | gitleaks 8.30.1 | Passed |
| Dependency licences, sources, and bans | cargo-deny 0.20.2 | Passed |
| Known vulnerabilities in Rust dependencies | cargo-audit 0.22.2 | Passed |
| Known vulnerabilities in Dart and account-service dependencies | osv-scanner 2.7.0 | Passed |
| Static analysis of our own code and workflows | semgrep 1.181.0 | Passed |
| GitHub Actions workflow audit | zizmor 1.31.1 | Passed |
| Bundled program versions match everywhere they are pinned | pins | Passed |
| Model stream parser fuzzing | fuzz | Passed |
| Signatures, notarization, and binary hardening of the release files | verify_artifacts.py | Passed |
| Anti-virus engines' verdict on every release file | VirusTotal | Passed |

## Release files

| File | SHA-256 | Signature | Hardening | VirusTotal |
|------|---------|-----------|-----------|------------|
| `BotLegger_0.25.0_linux_x86_64.tar.gz` | `9440e20373979c85a26c124bdac4374f86e7fb75398ebebb5d2f65708d1e7980` | unsigned archive; verify the SHA-256 in sha256.sum | botlegger: PIE, NX, full RELRO; 11 bundled libraries and helpers also checked | [0 of 62 engines flag it](https://www.virustotal.com/gui/file/9440e20373979c85a26c124bdac4374f86e7fb75398ebebb5d2f65708d1e7980) |
| `BotLegger_0.25.0_universal.dmg` | `1462139cb723b3d9652c3b2c10af1dd160ff57fcc0107cb86e4b1a615d6f0797` | Developer ID (team 5S6TA8TSAC), notarized by Apple, ticket stapled, hardened runtime | PIE, stack canary | [0 of 60 engines flag it](https://www.virustotal.com/gui/file/1462139cb723b3d9652c3b2c10af1dd160ff57fcc0107cb86e4b1a615d6f0797) |
| `BotLegger_0.25.0_windows_x86_64.zip` | `486429b50fd21e068ea3a90addb8bee17a9281473eddbae58e92602a6416718f` | unsigned (SmartScreen warns on first launch) | botlegger.exe: ASLR, high-entropy ASLR, DEP; 15 bundled libraries and helpers also checked | [0 of 66 engines flag it](https://www.virustotal.com/gui/file/486429b50fd21e068ea3a90addb8bee17a9281473eddbae58e92602a6416718f) |
| `BotLegger_0.25.0_windows_x86_64_setup.exe` | `f5c28f4d06273949db76a4cb6e54990b5623fa37b1a37a7e089dd72666a11c9d` | unsigned (SmartScreen warns on first launch) | BotLegger_0.25.0_windows_x86_64_setup.exe: ASLR, DEP | [0 of 66 engines flag it](https://www.virustotal.com/gui/file/f5c28f4d06273949db76a4cb6e54990b5623fa37b1a37a7e089dd72666a11c9d) |
| `bot-linux-x86_64.tar.gz` | `7f4f6c88eecc5e2b2830734f2d7b494b5d0f660f5814125323895d3ed2a9939d` | unsigned archive; verify the SHA-256 in sha256.sum | bot: PIE, NX, full RELRO, stack canary | [0 of 61 engines flag it](https://www.virustotal.com/gui/file/7f4f6c88eecc5e2b2830734f2d7b494b5d0f660f5814125323895d3ed2a9939d) |
| `bot-tui-aarch64-apple-darwin.tar.xz` | `dab09d41e0107ea52b722ce4ead27d4480a419a4750e1c65fa21c80ed005c5d9` | Developer ID (team 5S6TA8TSAC), hardened runtime | PIE, stack canary | [0 of 61 engines flag it](https://www.virustotal.com/gui/file/dab09d41e0107ea52b722ce4ead27d4480a419a4750e1c65fa21c80ed005c5d9) |
| `bot-tui-x86_64-apple-darwin.tar.xz` | `4fa2a252b34ade37e81b4494741b165f0c27e119fb09409223a9ce1dab47f49c` | Developer ID (team 5S6TA8TSAC), hardened runtime | PIE, stack canary | [0 of 61 engines flag it](https://www.virustotal.com/gui/file/4fa2a252b34ade37e81b4494741b165f0c27e119fb09409223a9ce1dab47f49c) |
| `bot-tui-x86_64-pc-windows-msvc.zip` | `1a85f4190779b879508bdd710a2e247bad2f836bfc5051a8ad148031f9f224f2` | unsigned (SmartScreen warns on first launch) | botlegger.exe: ASLR, high-entropy ASLR, DEP | [0 of 65 engines flag it](https://www.virustotal.com/gui/file/1a85f4190779b879508bdd710a2e247bad2f836bfc5051a8ad148031f9f224f2) |
| `bot-tui-x86_64-unknown-linux-gnu.tar.xz` | `e6b3ae95b6385a74fd41455a3a773eb513db8c04a0ecec6c15715a4f72c08c1c` | unsigned archive; verify the SHA-256 in sha256.sum | botlegger: PIE, NX, full RELRO, stack canary | [0 of 57 engines flag it](https://www.virustotal.com/gui/file/e6b3ae95b6385a74fd41455a3a773eb513db8c04a0ecec6c15715a4f72c08c1c) |
| `ggml-base.bin` | `60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe` | data file, not a program; the apps accept only this SHA-256 | not applicable | [0 of 61 engines flag it](https://www.virustotal.com/gui/file/60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe) |

## Command-line installer scripts

Text scripts that download the command-line archives above and check their SHA-256. They are made from the previous release's scripts, and the release tooling refuses any change other than the version, download address, and checksum lines.

| File | SHA-256 |
|------|---------|
| `bot-tui-installer.ps1` | `ec729cf7b3e08bb8bf06d9cc5a43b6896daf4fbd6d4a2af8edbb86fbfb537142` |
| `bot-tui-installer.sh` | `08528dda6d9962a1a47b7227d9588b81095d8f177f1d737703bac7c9ba43de06` |

## Known exceptions

Scanners flag patterns, and some of what they flag is harmless, such as made-up credentials that tests use to check secrets are hidden. 25 known exceptions were reviewed and kept (6 low risk, 19 no risk). Each is looked at again by its review date, and nothing above medium risk is ever accepted: anything riskier is fixed. Components are described rather than named, so this list is not a map of what to attack.

| Kind | Risk | Count | Why it is kept | Review by |
|------|------|-------|----------------|-----------|
| Build workflow | low | 1 | A build step runs a programming toolchain's official installer, downloaded over an encrypted connection, and only when the toolchain is missing. The risk rests on that vendor's own download site; changing it would break the release build. | 2027-11-07 |
| Build workflow | low | 1 | A build step writes fixed values and the build machine's own install paths into the build environment; no outside input reaches it. | 2027-11-07 |
| Build workflow | low | 1 | Build commands are inserted from the release tool's own configuration in the repository, never from outside input such as issue or pull request text. | 2027-11-07 |
| Build workflow | low | 1 | The build machine image is chosen and pinned by the release tool's own plan in the repository; the workflow only passes that choice along. | 2027-11-07 |
| Third-party code | low | 1 | A widely used third-party library whose maintainers stopped maintaining it. It has no known vulnerability; we are planning its replacement and review this again within three months. | 2027-02-16 |
| Third-party licence | low | 1 | A third-party library under a licence outside our default list. We use it unmodified and ship its notice, which is all that licence asks; replacing it would break a feature. | 2027-11-07 |
| Test data | none | 13 | Made-up credentials in automated tests that check secrets are hidden or refused; none ever worked anywhere. | 2027-11-07 |
| Build workflow | none | 1 | A value inserted into a build command comes from a fixed list written in the same workflow, so no outside input can reach it. | 2027-11-07 |
| Build workflow | none | 1 | The build passes its own credentials to build steps the way the build service documents; the rule flags every such use, safe or not. | 2027-11-07 |
| Generated data | none | 1 | Checksums of generated files that look like secrets by their shape only. | 2027-11-07 |
| Old history only | none | 1 | An example value from a third-party library's documentation, present only in old history; it never worked and is no longer in the code. | 2027-11-07 |
| Test data | none | 1 | A service's published documentation example, used in a test to check our request signing matches theirs; it never worked anywhere. | 2027-11-07 |
| Test data | none | 1 | Made-up credential accepted only by a fake service the tests start on the test machine; it never worked anywhere. | 2027-11-07 |

## Verify this report

`security-report.md.sig` is the release key's Ed25519 signature over this file's exact bytes, the key every installed app trusts for its updates. With OpenSSL 3:

```bash
printf '%s' 'EaXGTEjOxvn525qWsmalE7PbGimGX58ZgfWU6khnn4k=' | base64 -d > key.raw
{ printf '\x30\x2a\x30\x05\x06\x03\x2b\x65\x70\x03\x21\x00'; cat key.raw; } > key.der
base64 -d security-report.md.sig > security-report.md.sigbin
openssl pkeyutl -verify -pubin -keyform DER -inkey key.der -rawin -in security-report.md -sigfile security-report.md.sigbin
```

Every release's report is attached to that release at <https://github.com/wyvernsystems/botlegger-releases/releases>.
