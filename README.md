## Safee Ahmed Bangash

Software engineer working across **applied AI** and **backend systems**: real-time voice agents, video understanding, multi-agent LLM systems, and the data pipelines and infrastructure underneath them.

I mostly write Python, TypeScript and Go, and I care about systems that hold up in production: streaming, queues, retries, observability and clear design docs.

<p>
  <a href="https://www.linkedin.com/in/safee-a-bangash/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:safee.bangash@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

### Currently

- Building **InfraNex**, a multi-tenant IIoT platform in Go for infrastructure operators (towers, data halls, factories), built on our own fork of Mainflux.
- Running a real-time **government-ad monitoring** system that watches live Pakistani news channels, then detects, classifies and reports sponsored ads.
- Research on **pedestrian crossing-intent prediction**: extending a multi-context fusion transformer with a CLIP semantic stream.

### Selected work

**Production systems** <sub>(private)</sub>

| System | Notes |
|---|---|
| **Voice agents** | Bidirectional speech-to-speech callbots over WebSockets on AWS Bedrock Nova Sonic. A hold-to-talk stack (React, React Native, AWS Lambda) streaming audio in ~500 ms chunks. Self-hosted Whisper on EC2 with batching and cost benchmarks. |
| **AdSafeVision** | Video brand-safety platform: NSFW detection, logo recognition, OCR, transcription and IAB categorisation feeding a single risk score. FastAPI and Gemini backend. |
| **GEO Scorer** | Scores pages for Generative Engine Optimization, i.e. how likely they are to surface in AI answers. Next.js on Vercel, FastAPI on Railway. |
| **Multi-agent system** | LangGraph coordinator delegating to mining and trading agents over A2A and MCP, with per-service SQLite memory, an idempotent action ledger and restart recovery. |

**Open source**

| Project | Description | Stack |
|---|---|---|
| [CMFT](https://github.com/SAFEE-B/CMFT_Pedestrian_Intent_prediction) | CLIP-augmented multi-context fusion transformer for pedestrian intent prediction on JAAD. | PyTorch, CLIP |
| [EchoVerse](https://github.com/SAFEE-B/echoVerse) | Phone video to walkable 6DoF VR using 3D Gaussian Splatting plus a collision mesh. | 3DGS, COLMAP, CUDA |
| [LeadsAssistAI](https://github.com/SAFEE-B/LeadsAssistAI) | Natural-language queries become distributed Google Maps scraping jobs (Bull/Redis queue). | Node, Python, Redis |
| [conversational-ai-system](https://github.com/SAFEE-B/conversational-ai-system) | CPU-only RAG assistant with tool calling on a quantized local LLM. | llama.cpp, RAG |
| [OS-Traffic-Simulation](https://github.com/SAFEE-B/OS-Traffic-Simulation) | Two-intersection traffic simulation using fork, pthreads, semaphores and pipes. | C++ |
| [Play/App Store Scraper](https://github.com/SAFEE-B/Play-Store-App-Store_All_Apps_Scraper) | Enumerates every app listed in a country on Google Play and the Apple App Store. | Node.js |

### Stack

- **Languages:** Python, TypeScript, Go, C++, C#
- **AI / ML:** PyTorch, CLIP, LLMs (Gemini, Qwen, Groq), RAG, LangGraph, MCP / A2A, Whisper, AWS Bedrock, OpenCV
- **Backend:** FastAPI, Node.js / Express, Fastify, Redis / Bull, WebSockets
- **Frontend:** React, Next.js, React Native, Tailwind
- **Infra & data:** AWS (Lambda, EC2, Bedrock), Docker, MongoDB, MySQL, SQLite, Vercel, Linux
