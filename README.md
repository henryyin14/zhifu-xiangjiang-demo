# 智賦香江｜香港長者反詐 AI 助手（Online Demo Mirror）

**Team CLYM** · Hong Kong AI Agents Challenge · Open Track – Student Group · **`OC-SS-1095`**

This repository is the clean, minimal **public runtime mirror** for Optional Supporting Material #1 (*Agent workflow link*), deployed on Streamlit Community Cloud. It contains only the runnable Streamlit app and local offline verification modules (no `.env`, secrets, internal drafts, or personal data).

## Interactive Features You Can Test

1. **6 Hong Kong Fictitious Scenarios + Custom Text Input** (expand *「想試用虛構示例？（可選）」* or paste your own fictitious message up to 2,000 characters).
2. **Local Privacy Shield** (`privacy.py`): algorithm-checked HKID (Mod-11), bank card (Luhn), OTP, FPS ID, phone, and email redaction before analysis, while preserving 10 Hong Kong public hotlines (e.g., `18222`, `2921 2222`, `3853 7333`, `2824 6111`).
3. **3 Real Offline Verification Tools** (`tools/`):
   - `url_check`: passive URL/domain inspection (brand impersonation, shorteners, Punycode/homographs, SSRF/IP, malformed links) — **never opens or fetches user links**.
   - `search_scam_db`: Traditional/Simplified/Cantonese normalized matching against 6 traceable Hong Kong official alerts (`HK-SCAM-0001`–`HK-SCAM-0006` from ADCC & HKMA).
   - `lookup_official`: strict exact/subdomain lookup against 10 HTTP-200-verified Hong Kong official domains (`data/official_sources.csv`). Unmatched never equals "safe".
4. **Hong Kong Elder-Focused UX**:
   - OFCA SMS Sender Registration Scheme (`#`) prefix check (`#HKPost`, `#HKeToll`, registered bank prefixes).
   - Suspicious Clues Magnifier, contextual Cantonese defensive reply coach (*「唔知點覆？」*), offline official verification cards, checklist actions, large-font toggle, and downloadable PII-free family card (`.txt`).
5. **5-Step Agent Trace Expander** (*「🔧 技術透視」*): auditable pipeline status, redaction counts, latency, and strict 9-field safety contract validation.

## Honest Disclosure & Safety Boundaries

- **Demo / Mock Summarization Mode (`MODEL_PROVIDER=mock`)**: No paid cloud LLM API key is enabled in this public demo. Risk summarization runs deterministic local rules **combined with real execution of all 3 offline tools** above. The interface always displays *「演示模式，以下為模擬結果」*.
- **No Cloud TTS Dependency**: Optional `edge-tts` is intentionally omitted here so zero user-triggered requests go to external speech services; clicking audio playback gracefully falls back to the short Cantonese text reminder.
- **Please Use Fictitious Text Only**: Do not paste real SMS messages, ID numbers, phone numbers, or banking credentials. No inputs are persisted or logged.
- **Never Claims "100% Safe"**: Absence of matches or risk signals is explicitly presented as *"暫未發現明顯風險"* rather than absolute safety.

## Run Locally

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m streamlit run app.py --server.address=127.0.0.1
```
