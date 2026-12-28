# Aman Yadav

**AI Research Engineer: LLM Evaluation & Benchmarking, Long-Horizon Agent Benchmarks, RL Environments & Verifiers (RLVR), Agentic AI, Conversational & Voice AI**

[![Portfolio](https://img.shields.io/badge/Portfolio-aman--yadav--ai.vercel.app-111827?style=flat&logo=vercel&logoColor=white)](https://aman-yadav-ai.vercel.app)
[![Email](https://img.shields.io/badge/Email-amanyadavmhow2%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:amanyadavmhow2@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-aman4563-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aman4563)
[![Location](https://img.shields.io/badge/Location-Gurugram%2C%20India-1F2937?style=flat)](#)
[![Open to work](https://img.shields.io/badge/Open%20to-new%20roles-16A34A?style=flat)](mailto:amanyadavmhow2@gmail.com)

AI Research Engineer at **Ethara AI** building evaluation harnesses for frontier models,
long-horizon software-engineering benchmarks from real merged pull requests, and RL environments whose
verifiers hold up against reward hacking. I also ship local-first agentic AI products end to end with
MCP, Python and TypeScript.

---

### Core Focus

- **LLM Evaluation & Benchmarking:** custom harnesses that score reasoning, planning and tool use on
  long-horizon tasks by Pass@K, accuracy, latency and cost per call. Configuration sweeps over temperature,
  sampling and reasoning effort found setups that cut API cost by **30% at the same accuracy**.
- **Long-Horizon Agent Benchmarks:** multi-issue software-engineering tasks built from real merged PRs, with
  reproducible Docker environments, graded tests and recorded agent trajectories, scored on outcome, process
  and hard-check gates.
- **RL Environments & Verifiers (RLVR):** continuous rewards and graders hardened against reward hacking with
  hidden tests and sandboxed execution; RLHF rubrics for instruction following, truthfulness and completeness.
- **Agentic AI Engineering:** multi-agent pipelines with planners, adversarial verifiers and cited evidence;
  agent skills, hooks, subagents and MCP servers; failure-mode analysis of multi-step agent workflows.
- **Conversational & Voice AI:** voice and SMS agents on ElevenLabs and Twilio, grounded with embeddings,
  vector search and retrieval.
- **Evaluation Infrastructure & Cost:** automated an LLM-evaluation workflow that cut manual effort by **98%**,
  cut Docker image build times by **more than 50%**, and ran reproducible runs on AWS (S3, EC2, ECR) and Azure.

---

### Open-Source Portfolio

#### Agentic AI Applications

| Repository | Description | Highlights | Stack |
|---|---|---|---|
| **[finresearch](https://github.com/Aman4563/finresearch)** | Local-first investment research for Indian markets. Multi-agent reports on IPOs, stocks, mutual funds and bonds must cite the exact page and line behind every claim; Python, not the model, does the arithmetic and checks every quote before publishing. Live NSE/BSE/AMFI data, portfolio P&L, XIRR and capital-gains tax. | 255 merged PRs, 18 releases, CI | Python 3.12, FastAPI, Next.js, LLM agents, MCP |
| **[lumen-ai-notes](https://github.com/Aman4563/lumen-ai-notes)** · [live demo](https://lumen-ai-notes-ashy.vercel.app) | From-scratch AI/ML curriculum (23 parts, 143 lectures) plus an iPhone-first offline study app: grounded local AI tutor, FSRS spaced repetition, narration, annotations and whiteboards. | 81 merged PRs, works offline, CI | React 19, Vite PWA, Ollama, WebLLM, RAG |
| **[chatbot](https://github.com/Aman4563/chatbot)** | Multi-modal chatbot with streaming replies (SSE) that reads images, PDF, Word, CSV and JSON files, with a vision model for captioning and object detection. | Streaming UI, document analysis | FastAPI, React, TypeScript, Redux Toolkit |

#### Industry & Research Work

| Project | Description | Stack |
|---|---|---|
| **LLM Evaluation & Benchmarking Framework** | End-to-end framework for evaluating frontier LLMs on multi-step reasoning: automated Pass@K, accuracy and latency metrics, per-call cost tracking and comparison dashboards with configurable model parameters. | Python, Pass@K |
| **Long-Horizon SWE Benchmarks** | Multi-issue tasks mined from real merged pull requests with reproducible environments, graded tests and recorded agent trajectories, scored on outcome, process and hard-check gates. | Python, Docker, Harbor, OpenHands |
| **RLVR Environments & Verifiers** | RL environments with continuous rewards and graders hardened against reward hacking (hidden tests, sandboxed execution). | Python, Docker, Verifiers, RLVR |
| **Conversational Voice AI Agent** | Voice-enabled assistant: ElevenLabs text-to-speech, Twilio telephony and SMS, embeddings with vector search for context-aware retrieval; documents on S3, deployed on EC2. | Python, ElevenLabs, Twilio, Vector Search, AWS |
| **Image to 3D Model Generation** | Automated pipeline that turns 2D images into 3D models with image processing, pose estimation and 3D reconstruction; improved reconstruction accuracy by 25%. | TensorFlow, OpenCV, TripoSR |

---

### Technical Stack

| Domain | Technologies |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, C++, SQL, Bash |
| **AI / ML & Deep Learning** | PyTorch, TensorFlow, Keras, scikit-learn, XGBoost, LightGBM, Prophet, ARIMA, Holt-Winters, PySpark, NumPy, Pandas |
| **LLM Training, Evaluation & Agents** | LoRA/QLoRA, PEFT, TRL, GRPO, DPO, RLHF, RLVR, Pass@K evals, LangGraph, LangChain, LangSmith, LiteLLM, RAG, CrewAI, AutoGen, OpenHands, Harbor, MCP |
| **NLP & Computer Vision** | BERT, FinBERT, DistilBERT, Transformers, YOLO, OpenCV, Grounding DINO, SAM, CLIP, vLLM, OCR, TF-IDF |
| **Voice AI & Real-Time** | LiveKit, ElevenLabs, Twilio, ASR, TTS, WebRTC, Amazon Connect, WebSockets, Streaming Pipelines |
| **Cloud, Inference & DevOps** | AWS (SageMaker, Lambda, EC2, S3, ECR, Bedrock), GCP, Azure AI Foundry, FastAPI, Next.js, React, Docker, ONNX, TensorRT, Apache Kafka, Apache Spark, GitHub Actions CI/CD |
| **Databases & Vector Search** | Qdrant, OpenSearch, PostgreSQL, MongoDB, Elasticsearch, Redis, Firebase |

---

### Open-Source Contributions

<!-- OSS-CONTRIBUTIONS:START -->
**17 merged pull requests across 12 open-source projects.**

| Project | Pull request | Merged |
|---|---|---|
| [xorbitsai/inference](https://github.com/xorbitsai/inference) | [fix(webui): keep options and the CPU choice in the copied launch command](https://github.com/xorbitsai/inference/pull/6905) | 2026-12-28 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | [fix(syncer): keep an RSS item's own title, link and description](https://github.com/infiniflow/ragflow/pull/24238) | 2026-12-28 |
| [grpc-ecosystem/grpc-gateway](https://github.com/grpc-ecosystem/grpc-gateway) | [fix(openapiv2): don't require the replaced fields of google.protobuf.Any](https://github.com/grpc-ecosystem/grpc-gateway/pull/7907) | 2026-12-25 |
| [msoedov/agentic_security](https://github.com/msoedov/agentic_security) | [fix(fuzzer): report a budget stop instead of passing a partial scan](https://github.com/msoedov/agentic_security/pull/567) | 2026-12-24 |
| [PyCQA/flake8-bugbear](https://github.com/PyCQA/flake8-bugbear) | [B020: apply a lambda's parameters to its body only](https://github.com/PyCQA/flake8-bugbear/pull/765) | 2026-12-23 |
| [honojs/middleware](https://github.com/honojs/middleware) | [fix(swagger-editor): load the requested version of swagger-editor-dist](https://github.com/honojs/middleware/pull/2354) | 2026-12-23 |
| [grpc-ecosystem/grpc-gateway](https://github.com/grpc-ecosystem/grpc-gateway) | [fix(openapiv3-merge): reject paths that differ only in parameter names](https://github.com/grpc-ecosystem/grpc-gateway/pull/7890) | 2026-12-23 |
| [eslint-stylistic/eslint-stylistic](https://github.com/eslint-stylistic/eslint-stylistic) | [fix(type-annotation-spacing): keep parentheses and comments after the colon](https://github.com/eslint-stylistic/eslint-stylistic/pull/1388) | 2026-12-23 |
| [python-poetry/tomlkit](https://github.com/python-poetry/tomlkit) | [Start a value appended after a trailing array comment on a new line](https://github.com/python-poetry/tomlkit/pull/755) | 2026-12-22 |
| [PyCQA/flake8-bugbear](https://github.com/PyCQA/flake8-bugbear) | [B020: ignore names a comprehension binds in its later for clauses](https://github.com/PyCQA/flake8-bugbear/pull/751) | 2026-12-22 |
| [python/typeshed](https://github.com/python/typeshed) | [[zipapp] Return None from get_interpreter when there is no shebang](https://github.com/python/typeshed/pull/17301) | 2026-12-22 |
| [getkin/kin-openapi](https://github.com/getkin/kin-openapi) | [openapi3filter: decode cookie arrays and objects with the default explode](https://github.com/getkin/kin-openapi/pull/1522) | 2026-12-22 |
| [chunkhound/chunkhound](https://github.com/chunkhound/chunkhound) | [fix(mcp): read stdio requests larger than 64 KiB on Unix](https://github.com/chunkhound/chunkhound/pull/711) | 2026-12-22 |
| [honojs/middleware](https://github.com/honojs/middleware) | [fix(swagger-editor): render array, string and object options as valid JavaScript](https://github.com/honojs/middleware/pull/2355) | 2026-12-22 |
| [ekzhu/datasketch](https://github.com/ekzhu/datasketch) | [Keep LSH Forest keys hidden until index() runs](https://github.com/ekzhu/datasketch/pull/452) | 2026-12-21 |
<!-- OSS-CONTRIBUTIONS:END -->

---

### Experience

**Ethara AI** (Green Rider Technology LLP), Feb 2024 to present

- **AI Research Engineer** (Apr 2025 to present): evaluation pipelines and harnesses for frontier models,
  long-horizon SWE benchmarks from merged PRs, RLVR environments and verifiers, Pass@K and cost-performance
  analysis, and turning recent research papers into evaluation-harness designs.
- **Software Engineer, AI/ML** (Feb 2024 to Mar 2025): reproducible Python evaluation frameworks on AWS,
  failure-mode analysis of agentic workflows, ElevenLabs and Twilio voice/SMS agents, Odoo backend services,
  and prompt strategies (few-shot, chain-of-thought, RAG) that improved accuracy and cut token usage.

### Education & Certifications

- **B.Tech, Computer Science & Engineering**, Medi-Caps University, Indore (2020 to 2024), CGPA 8.97/10
- **AWS Academy Graduate**: Cloud Foundations (May 2023) and Cloud Architecting (Jul 2023)
