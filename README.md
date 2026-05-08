# Privacy-Preserving AI Assistant
### Chat with your private documents — nothing leaves your laptop.

Upload medical reports, contracts, or financial files and ask questions.
Our hybrid AI system gives you smart answers without sending your 
data to any cloud server.

---

## Setup quickly

### Requirements
- Python 3.9 or above
- 8 GB RAM recommended
- Internet connection (only for first-time model download)

---

### Step 1 — Install Ollama (runs AI locally on your laptop)

**Windows / Mac:**
Download from 👉 https://ollama.com/download

**Linux:**
```bash
curl -fsSL https://ollama.ai/install.sh | sh
```

---

### Step 2 — Download the AI model

Open terminal and run:
```bash
ollama pull qwen2:0.5b
```
*(~400 MB download, only needed once)*

---

### Step 3 — Run the app

```bash
git clone https://github.com/yourname/SecureDocAI.git
cd SecureDocAI
pip install -r requirements.txt
streamlit run src/app.py
```

Then open your browser at **http://localhost:8501** 🎉

---

## 🚀 How to use it

1. Upload any PDF or text document using the sidebar
2. Type your question in the chat box
3. Choose your mode:
   - **Local Only** — fully offline, maximum privacy
   - **Hybrid** — better answers, still private
4. Compare answers across both modes

---

## 🔑 API Keys (needed for Hybrid mode only)

Create a `.env` file in the project folder:

```
GROQ_API_KEY=your_free_key_here
```

Get a free Groq key at 👉 https://console.groq.com
*(Free tier is more than enough)*

---

## ❓ Common Issues

**App not opening?**
Make sure Ollama is running in the background before starting the app.
```bash
ollama serve
```

**Model not found error?**
Run `ollama pull qwen2:0.5b` again.

**Slow responses?**
Normal for first query — model loads into memory. 
Subsequent queries will be faster.

---

## 📁 Try it with sample documents

We've included sample documents in the `sample_docs/` folder:
- 📄 Sample patient discharge summary
- 📄 Sample employment contract  
- 📄 Sample financial report

Upload any of these to test the app immediately.

---

## 🛡️ Privacy guarantee

- Your documents are **never uploaded** anywhere
- The Hybrid mode only sends an **abstract version** of your query to the cloud — never the document content
- All document processing happens on your machine

---

*Built as part of Mini Project — Walchand College of Engineering, Sangli*
```

---

**Step 3: Add sample docs folder**

```bash
mkdir sample_docs
# paste your 3 generated fake documents here
git add .
git commit -m "clean public release with setup guide"
git push
```

