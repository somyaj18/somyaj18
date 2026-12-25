# Hi, I'm Somya Jain 👋

### AI/ML Engineer @ Yoeki Soft Private Limited · Noida, India

I build practical AI products — RAG document chat, LLM applications, voice AI, and data dashboards — with Python, FastAPI, LangChain and FAISS.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)

## About me

- **AI/ML Engineer, Yoeki Soft Private Limited** (Jul 2025–present) — ML-based log analysis and compliance automation for GRC (ISO 27001 / PCI / SOC 2), browser-extension threat detection, and real-time AI voice calling agents.
- **Data Scientist Associate, BlackCoffer** — Travel AI chatbot with GPT-4o, LangChain and GCP; dashboards and Selenium automation.
- **Data Analyst Intern, MENTORTCA** — Power BI, SQL and Excel analysis, including Uber trip analysis and HR dashboards.
- **Education:** B.Tech in Computer Science & Engineering (AI & ML), TMU, 2025.

## Featured Work — Real-Time AI Voice Platform (Yoeki Soft)

At Yoeki Soft, I'm building a real-time AI voice calling platform that holds live phone conversations end to end. The speech layer runs on **open-source STT/TTS models** — no third-party speech APIs for this platform — with **model fine-tuning** to improve recognition and voice quality for our use cases. Telephony is handled through **Asterisk**, **Redis** manages session and conversation state, and audio flows through a **real-time streaming pipeline**, with **LLM serving/inference powered by vLLM**, so the agent can listen, reason and respond within the flow of a natural call.

```mermaid
flowchart LR
    Caller([Caller]) --> Asterisk[Asterisk<br/>telephony]
    Asterisk --> STT[STT<br/>open-source, fine-tuned]
    STT --> LLM[LLM / agent logic<br/>vLLM inference]
    LLM --> TTS[TTS<br/>open-source]
    TTS --> Caller
    LLM <--> Redis[(Redis<br/>session state)]
```

**Skills:** Voice AI · Asterisk · Redis · model fine-tuning · real-time streaming · vLLM inference

> Code is company IP on a private office repository, so not public here — happy to discuss architecture and design decisions in interviews.

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [Knowledge-AI](https://github.com/somyaj18/Knowledge-AI) ([live demo](https://knowledge-ai-ruby.vercel.app)) | Full-stack RAG SaaS to chat with PDF, DOCX and TXT documents | FastAPI, Next.js, LangChain, Groq Llama 3, FAISS, JWT |
| [Call-Agent](https://github.com/somyaj18/Call-Agent) | Real-time AI voice calling agent | Python, FastAPI, WebSockets, Twilio |
| [DMKES](https://github.com/somyaj18/DMKES) | Document matching and keyword analysis against a master document | Python, Pandas, NumPy, Groq API, NLP |

## Skills

- **AI / ML:** RAG, LLM applications, LangChain, embeddings, FAISS, prompt engineering, NLP, voice AI (STT/TTS), model fine-tuning
- **Voice & real-time:** Asterisk telephony, Redis session/state management, real-time streaming pipelines, vLLM inference
- **Backend & web:** Python, FastAPI, REST APIs, JWT authentication, Next.js, TypeScript
- **Data:** SQL, Power BI, Excel, Pandas, NumPy, Selenium web scraping
- **Cloud & tools:** GCP, Git, GitHub, Vercel

## Freelance services

Available for freelance work in:

- RAG chatbots over your documents (PDF / DOCX / websites)
- Voice AI agents and LLM-powered automation
- Power BI / SQL dashboards and data analysis
- Python automation and web scraping

Find me on [Fiverr](https://www.fiverr.com/somyajain_ml) and [Upwork](https://www.upwork.com/freelancers/~01eb6355d49b1b3db9).

## Contact

- LinkedIn: [Somya Jain](https://www.linkedin.com/in/somya-jain-142630250/)
- GitHub: [@somyaj18](https://github.com/somyaj18)
