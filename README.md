# 📄 Transcript Summarizer (n8n Workflow)

An **n8n workflow** that automatically processes meeting transcripts uploaded to Google Drive, summarizes them with an LLM (via OpenRouter), and appends or updates the results in a Google Sheet.

---

## 🚀 Features
- Watches a **Google Drive folder** for new transcript files  
- Decodes text from uploaded files (UTF-8/UTF-16 safe)  
- Cleans the transcript:
  - Normalizes newlines  
  - Replaces `[inaudible]` → `unclear audio`  
  - Redacts **emails** and **phone numbers**  
- Splits transcript into **chunks ≤ 4000 characters**  
- Summarizes each chunk with an **LLM (`gpt-3.5-turbo` via OpenRouter)**  
  - Outputs JSON with:
    - `summary` → exactly 3 sentences  
    - `pain_points[]`  
    - `feature_requests[]`  
- Merges all chunk results:
  - Concatenates summaries  
  - Deduplicates pain points & feature requests  
- Formats results for Google Sheets with:
  - `CallID` (provided or auto-generated)  
  - Multi-line summary  
  - Bulleted lists for pain points & feature requests  
- **Upserts** results into Google Sheets (idempotent via `CallID`)

---

## 🛠️ Workflow Overview
1. **Trigger:** Google Drive → Watches a folder for new transcripts  
2. **Download File:** Fetches the uploaded file  
3. **Decode Binary:** Converts raw binary → text (`rawText`)  
4. **Load Transcript:** Prepares workflow variable  
5. **Preprocessing:** Cleans/redacts sensitive info  
6. **Chunk Transcript:** Splits into model-friendly chunks  
7. **Summarize Chunks:** LLM summarizes per chunk → JSON contract  
8. **Merge Summaries:** Dedupes and combines results  
9. **Format for Sheet:** Prepares final output fields  
10. **Google Sheets:** Append or update row (`CallID` as key)

---

## 📥 Importing into n8n
1. Download [`transcript-summarizer.workflow.json`](./Transcript%20Summarizer.json)  
2. In n8n:  
   - Go to **Workflows → Import from File**  
   - Select the JSON file  
3. Reconnect credentials for:
   - Google Drive  
   - Google Sheets  
   - OpenRouter (or your preferred LLM provider)  
4. Update configuration:
   - **Drive folder** to watch (Transcript folder ID)  
   - **Google Sheet URL** and **Sheet Name/GID**  
   - **Model name** (default: `openai/gpt-3.5-turbo`)

---

## ⚙️ Configuration Notes
- **Chunking:** Max 4000 characters per chunk  
- **CallID:** Taken from `callName` input; falls back to `call_<timestamp>`  
- **Redaction:**  
  - `email@example.com` → `[REDACTED_EMAIL]`  
  - `+1 (555) 123-4567` → `[REDACTED_PHONE]`  
- **Sheet Operation:** `appendOrUpdate` (avoids duplicates)  
- **Output Columns:**  
  - `CallID`  
  - `Summary` (each sentence on a new line)  
  - `PainPoints` (bulleted list)  
  - `FeatureRequests` (bulleted list)  

---

## 📊 Example Output (Google Sheets)

| CallID        | Summary                         | PainPoints              | FeatureRequests             |
|---------------|---------------------------------|-------------------------|-----------------------------|
| call_16944521 | Sentence 1. Sentence 2. Sentence 3. | • Difficult onboarding  | • Dark mode support         |
|               |                                 | • Poor integrations     | • Export to PDF             |

---

## 🔒 Security & Credentials
- No API keys are stored in the JSON file  
- You must reconnect:
  - Google Drive OAuth  
  - Google Sheets OAuth  
  - OpenRouter API key  

---

## 📜 License
MIT License — feel free to use, adapt, and share.

---

## 🙌 Credits
- Built with [n8n](https://n8n.io)  
- Summarization powered by [OpenRouter](https://openrouter.ai)  
