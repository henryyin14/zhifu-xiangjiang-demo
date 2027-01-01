# 智賦香江｜香港長者反詐 AI 助手（Public Demo & Full Frontend）

**Team CLYM** · Hong Kong AI Agents Challenge · Open Track – Student Group · **`OC-SS-1095`**

## 評委 30 秒快速試用 / 30-Second Quick Start for Judges

- **線上免登入體驗（Optional #1 / Live Demo）**：https://zhifu-xiangjiang-clym.streamlit.app
  - 直接打開即可測試 6 個香港虛構短訊示例、自定義輸入、本機脫敏護盾、3 個離線取證工具與 5 步 Agent 軌跡。
- **完整正式版前端（Full Frontend Edition）**：[`design/apple-prototype/`](design/apple-prototype/)
  - 支援本機 PDF／DOCX／TXT 文件防騙掃描、8 節香港防騙指南、更多互動動效與開關、以及**深色模式 / Dark Mode**。
  - 一行啟動：`python3 -X utf8 -B design/apple-prototype/app/serve.py`

This repository is the clean, minimal public runtime mirror shared for competition evaluation. It contains both runnable frontends backed by the same local privacy shield and offline verification modules (no `.env`, secrets, internal drafts, or personal data).

## Two Editions Included

### 1. Mainline Streamlit Edition (Root `app.py` — Live Online)
Deployed directly at **https://zhifu-xiangjiang-clym.streamlit.app**:
- **6 Hong Kong Fictitious Scenarios + Custom Text Input** (up to 2,000 characters).
- **Local Privacy Shield** (`privacy.py`): algorithm-checked HKID (Mod-11), bank card (Luhn), OTP, FPS ID, phone, and email redaction before analysis, while preserving 10 Hong Kong public hotlines (`18222`, `2921 2222`, `3853 7333`, `2824 6111`, etc.).
- **3 Real Offline Verification Tools** (`tools/`):
  - `url_check`: passive URL/domain inspection (brand impersonation, shorteners, Punycode/homographs, SSRF/IP, malformed links) — **never opens or fetches user links**.
  - `search_scam_db`: Traditional/Simplified/Cantonese normalized matching against 6 traceable Hong Kong official alerts (`HK-SCAM-0001`–`HK-SCAM-0006` from ADCC & HKMA).
  - `lookup_official`: strict exact/subdomain lookup against 10 HTTP-200-verified Hong Kong official domains (`data/official_sources.csv`). Unmatched never equals "safe".
- **Hong Kong Elder-Focused UX**: OFCA SSRS `#` sender prefix check (`#HKPost`, `#HKeToll`, registered bank prefixes), Suspicious Clues Magnifier, contextual Cantonese defensive reply coach (*「唔知點覆？」*), offline official verification cards, checklist actions, large-font toggle, and downloadable PII-free family card (`.txt`).
- **5-Step Agent Trace Expander** (*「🔧 技術透視」*): auditable pipeline status, redaction counts, latency, and strict 9-field safety contract validation.

### 2. Full High-Fidelity Frontend Edition ([`design/apple-prototype/`](design/apple-prototype/))
Built for local execution (`127.0.0.1` loopback with strict CSP and same-origin checks — intentionally kept local-only rather than hosted on a public web server):
- **Richer Features**:
  - Local **PDF / DOCX / TXT / MD / CSV / JSON document scam scanning** (`app/document_scan.py`) with 1,800-char chunking and **honest partial-scan warning** when a PDF exceeds 40 pages or 20,000 characters.
  - **8-section Hong Kong Anti-Scam Guide** with hover/focus table of contents (desktop) and drawer navigation (mobile).
  - **3-level font size selector**, original **「香江明珠」** inline SVG brand mark, and downloadable PII-free **Family Guardian Card**.
- **Enhanced Animations** (with an in-page **「動效」** toggle, powered by inline Motion 12.23.26 MIT): smooth page-transition snapshots, sliding nav underline, tactile ripples, bounce/spring feedback on font-size & theme switches, animated upload checkmark drawing, and icon micro-interactions.
- **Dark Mode**: full dark theme toggle persisted locally.
- Third-party open-source attributions: [`design/apple-prototype/docs/第三方许可.txt`](design/apple-prototype/docs/第三方许可.txt).

## Honest Disclosure & Safety Boundaries

- **Demo / Mock Summarization Mode (`MODEL_PROVIDER=mock`)**: No paid cloud LLM API key is enabled in this public repository or online demo. Risk summarization runs deterministic local rules **combined with real execution of all 3 offline tools** above. The UI always displays *「演示模式，以下為模擬結果」*.
- **No Cloud TTS Dependency**: Optional `edge-tts` is intentionally omitted from the root runtime so zero user-triggered requests go to external speech services; clicking audio playback gracefully falls back to the short Cantonese text reminder.
- **Please Use Fictitious Text Only**: Do not paste real SMS messages, ID numbers, phone numbers, or banking credentials. No inputs are persisted or logged.
- **Never Claims "100% Safe"**: Absence of matches or risk signals is explicitly presented as *"暫未發現明顯風險"* rather than absolute safety.

## Run Locally

### Mainline Streamlit Edition
```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m streamlit run app.py --server.address=127.0.0.1
```

### Full High-Fidelity Frontend Edition (`design/apple-prototype/`)
```sh
# Optional: install pypdf for local PDF text extraction (DOCX/TXT work with stdlib only)
# python3 -m pip install -r design/apple-prototype/app/requirements-document.txt
python3 -X utf8 -B design/apple-prototype/app/serve.py
```
On Windows, you can also double-click `design/apple-prototype/启动智赋香江.cmd`. Run its 21-case local black-box test suite with:
```sh
cd design/apple-prototype && python3 -X utf8 -B tests/test_local_stack.py
```
