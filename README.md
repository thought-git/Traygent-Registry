# Traygent Component Registry（Traygent 官方与社区组件库）

> Official & community `.tgcomp` component registry for **[Traygent](https://github.com/thought-git/Traygent)** — hosting AI agent adapters (`agent-adapter`) and UI language packs (`locale-pack`).

**Registry Index URL（在线组件源地址）**：
```text
https://raw.githubusercontent.com/thought-git/Traygent-Registry/main/registry.json
```
Traygent v1.0.1+ connects to this registry automatically when checking for component updates. You can also override the source via `TRAYGENT_REGISTRY_URL`.

---

## Available Components / 已收录组件

### Agent Adapters (`agent-adapter`)
| ID | Name | Version | Trust Tier | Package |
| :--- | :--- | :--- | :--- | :--- |
| `antigravity` | Antigravity | `1.0.1` | Official | `packages/antigravity-1.0.1.tgcomp` |
| `codex` | Codex | `1.0.1` | Official | `packages/codex-1.0.1.tgcomp` |
| `deepseek_harness` | DeepSeek Harness | `1.0.1` | Official | `packages/deepseek_harness-1.0.1.tgcomp` |

### Language Packs (`locale-pack`)

> **AI-Assisted Translation Notice / 翻译说明**
>
> 以下扩展语言包均由 **AI 辅助生成**，仅供日常使用参考，可能存在个别术语不精准或表达生硬之处。如您发现翻译错误或有更地道的润色建议，欢迎直接修改 `sources/locale-pack/<lang>/strings.json` 并提交 Pull Request！
>
> *The language packs below were generated with AI assistance for reference. Some terms or phrasings may be imprecise — if you spot any issues or have more natural translations, please edit `sources/locale-pack/<lang>/strings.json` and open a Pull Request!*

| Locale ID | Language | Version | Source (Editable) | Package |
| :--- | :--- | :--- | :--- | :--- |
| `zh-TW` | 繁體中文 (Traditional Chinese) | `1.0.1` | `sources/locale-pack/zh-TW/` | `packages/zh-TW-1.0.1.tgcomp` |
| `ja-JP` | 日本語 (Japanese) | `1.0.1` | `sources/locale-pack/ja-JP/` | `packages/ja-JP-1.0.1.tgcomp` |
| `ko-KR` | 한국어 (Korean) | `1.0.1` | `sources/locale-pack/ko-KR/` | `packages/ko-KR-1.0.1.tgcomp` |
| `de-DE` | Deutsch (German) | `1.0.1` | `sources/locale-pack/de-DE/` | `packages/de-DE-1.0.1.tgcomp` |
| `es-ES` | Español (Spanish) | `1.0.1` | `sources/locale-pack/es-ES/` | `packages/es-ES-1.0.1.tgcomp` |
| `fr-FR` | Français (French) | `1.0.1` | `sources/locale-pack/fr-FR/` | `packages/fr-FR-1.0.1.tgcomp` |
| `it-IT` | Italiano (Italian) | `1.0.1` | `sources/locale-pack/it-IT/` | `packages/it-IT-1.0.1.tgcomp` |
| `pt-BR` | Português (Brasil) | `1.0.1` | `sources/locale-pack/pt-BR/` | `packages/pt-BR-1.0.1.tgcomp` |
| `ru-RU` | Русский (Russian) | `1.0.1` | `sources/locale-pack/ru-RU/` | `packages/ru-RU-1.0.1.tgcomp` |

*(Built-in languages bundled inside Traygent core: `zh-CN` 简体中文 and `en-US` English.)*

---

## How to Submit a Component or Translation / 如何上传组件或修正翻译

See the complete specification in [Traygent Component SDK](https://github.com/thought-git/Traygent/blob/main/docs/COMPONENT_SDK.md).

### 1. Submitting / Fixing a Language Pack (`locale-pack`)
1. Fork this repository and create/edit `sources/locale-pack/<lang-code>/manifest.json` & `strings.json` (set `trust_tier: "community"` for new community packs).
2. Validate & pack locally using `dock-ctl.exe` from your Traygent installation folder:
   ```powershell
   dock-ctl.exe component validate .\sources\locale-pack\<lang-code>
   dock-ctl.exe component pack .\sources\locale-pack\<lang-code> --out .\packages\<lang-code>-<version>.tgcomp
   ```
3. Regenerate `registry.json`:
   ```powershell
   dock-ctl.exe component build-registry `
     --dir .\packages `
     --base-url https://raw.githubusercontent.com/thought-git/Traygent-Registry/main/packages `
     --out .\registry.json
   ```
4. Open a Pull Request!

### 2. Submitting a New AI Agent Adapter (`agent-adapter`)
1. Follow [COMPONENT_SDK.md](https://github.com/thought-git/Traygent/blob/main/docs/COMPONENT_SDK.md) to build your adapter (`manifest.json`, `assets/icon.png`, `payload/`), ensuring **Fail-Open** safety and Protocol v1 compatibility.
2. Validate & pack into `packages/<id>-<version>.tgcomp` and regenerate `registry.json` (or include source + build instructions in your PR for security review).
3. Open a Pull Request describing the target host agent, tested host version, and verification steps.

## Security Note / 安全说明
- `locale-pack` packages are pure static JSON with zero executable code.
- `agent-adapter` packages contain executable adapters/plugins and are reviewed before merging into this registry. All packages are SHA-256 verified by `dock-ctl` before installation.

## License
[MIT](LICENSE)
