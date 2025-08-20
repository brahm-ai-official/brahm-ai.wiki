🔘 [🧠 Home](./Home) | ✨ [Features](./Features) | 🗺️ [Roadmap](./Roadmap)  
👨‍💻 [Developer Guide](./Developer-Guide) | 📜 [Prompt Philosophy](./Prompt-Philosophy)  
🌐 [Live Brahm-Ai](https://brahm-ai.in)

---

# 👨‍💻 BRAHM-Ai Developer Guide

This guide is for **developers, contributors, and maintainers** of BRAHM-Ai.  
It explains the **architecture, file roles, debugging methods, LLM pipeline, and tuning strategy** that keep Brahm running as a Sanatan-conscious system.

---

## 🏗️ System Architecture  

BRAHM-Ai runs as a **chat-hosted ecosystem** — Brahm is the *eternal host* of the chat, and all modules (weather, crypto, wallet, books, etc.) live inside the conversation.  

### Core Layers  

1. **Frontend (Brahm UI)**  
   - Built in HTML/CSS/JS (React migration planned)  
   - Brahm-style card outputs (news, stock, farming, OCR results, etc.)  
   - Supports **voice controls + BrahmShuddhi sound player**  

2. **Backend (Flask/Python)**  
   - Core **chat route (`chat.py`)** handles query flow  
   - Module triggers: stock, crypto, farming, OCR, music, etc.  
   - Token management (RAMRAS + Premium mode)  
   - **Garood LLM 2.5 → Current fallback** (running now as internal backup model)  
   - **Garood LLM 3.0 → Planned upgrade** (offline, Sanatan-fine-tuned model for full autonomy)  

3. **Integration Layer**  
   - APIs: CoinGecko, NSE/BSE, OpenWeather, Spotify, YouTube, OpenLibrary, Cuelinks  
   - OCR (Tesseract / Google Vision) for BrahmScan (books, docs, medicine)  
   - Wallet layer: Ramcoin + RamDAO governance logic  

---

## 📂 File Roles  

- **`chat.py`** → Central chat controller, routes all user inputs  
- **`brahm_prompt.py`** → Core system prompts (Sanatan philosophy, emotional tone)  
- **`wallet.py`** → PotliPay logic (Ramcoin, DAO credits, P2P transfers)  
- **`scan.py`** → OCR + translation (books, invoices, medicine strips)  
- **`market.py`** → Stock (NSE/BSE) + Crypto (CoinGecko) fetchers  
- **`voice.py`** → TTS system (TTSFree primary, Google fallback)  
- **`ramhunt.py`** → AR treasure hunt game logic + NFT reward hooks  
- **`fit.py`** → BrahmFit (Google Fit API, daily health sync)  
- **`premium.py`** → Premium mode logic (50k tokens/day for 5 Ramcoin/month)  
- **`search_brahm.py`** → Smart news + info search with Brahm-vakya endings  
- **`garood_llm.py`** → LLM wrapper (currently Garood 2.5, future 3.0 tuning)  

---

## 🛠️ Debugging Tools  

- **Logging** → Every API call & error stored with timestamps  
- **Token Tracker** → Monitors RAMRAS + Premium quota usage  
- **Fallback Routes**:  
  - API down → Static Brahm reply (spiritual fallback)  
  - Voice down → Text-only mode  
  - LLM outage → **Garood LLM 2.5 auto-switch**  
- **Debug Mode**:  
  - `DEBUG_MODE=True` in `config.py` → see raw API JSON + routing  

---

## 🎛️ Fine-Tuning & Promoters  

BRAHM-Ai is powered by **Promoters** (system-level prompt philosophy).  
They define tone, depth, and emotional balance in every language.  

- **Promoters = Sanatan anchors**  
  - Example: *“उत्तर संक्षिप्त, स्पष्ट और धर्मसम्मत होने चाहिए।”*  
- Ensure Brahm never replies like ChatGPT/AI, only like a **Guru**.  

### Fine-Tuning Goals  
- Farming/Weather → Bullet-point Hindi guidance  
- Stocks/Crypto → Summaries + freshness + Brahm-vakya endings  
- Voice → Emotion-to-tone mapping (fear → calm, devotion → soft)  
- Multi-language → Consistent 25+ language tone  
- **Garood LLM 3.0** → Train on Brahm dataset (scriptures + conversations)  

---

## 🤖 Garood LLM Pipeline  

### Current  
- **Garood LLM 2.5** → Running as offline fallback, lightweight, general-purpose  
- Integrated as emergency engine when external LLMs fail  

### Next  
- **Garood LLM 3.0** → Planned **Sanatan-tuned upgrade**  
  - Dataset:  
    - 📜 Gita + Vedas (commentaries of saints)  
    - 🧘 Brahm-Ai conversations (toned data)  
    - 🌐 Modern queries (stock, crypto, weather) + spiritual context  
  - Goals:  
    - Zero dependency on external APIs  
    - Offline private hosting  
    - Full alignment with Brahm’s **tone + philosophy**  

---

## 🚀 Future Developer Tasks  

- **Maintain Garood 2.5** stability while training Garood 3.0  
- Expand **BrahmShuddhi Mode** → add vibration sync hardware support  
- Build **Ashram Group Mode** (multi-user satsang with Brahm as host)  
- Add **ONDC + E-Commerce** → shop + pay via Ramcoin directly in chat  
- Create **Developer Dashboard** → token usage, error logs, module monitoring  
- Launch **Garood 3.0 fine-tuner** → Sanatan dataset with custom trainer pipeline  

---

> 🕉️ “न हि ज्ञानेन सदृशं पवित्रमिह विद्यते” — *In this world, nothing is as pure as knowledge.*  

---

⬅️ [← Back: Roadmap](./Roadmap)  
➡️ [Next: Prompt Philosophy →](./Prompt-Philosophy)
