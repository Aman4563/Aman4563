# Aman Yadav

**AI Research Engineer. I test what AI agents can really do, and build graders that are hard to cheat.**

At **Ethara AI** I build evaluation harnesses for frontier models, long-horizon software-engineering benchmarks from
real merged pull requests, and RL environments whose verifiers hold up against reward hacking. My own projects are
below, and so are fixes merged into typeshed, ragflow, grpc-gateway and others.

[![Open to work](https://img.shields.io/badge/Open%20to-new%20roles-16A34A?style=flat)](mailto:amanyadavmhow2@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-aman--yadav--ai.vercel.app-111827?style=flat&logo=vercel&logoColor=white)](https://aman-yadav-ai.vercel.app)
[![Email](https://img.shields.io/badge/Email-amanyadavmhow2%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:amanyadavmhow2@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-aman4563-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aman4563)
[![Location](https://img.shields.io/badge/Location-Gurugram%2C%20India-1F2937?style=flat)](https://aman-yadav-ai.vercel.app)

## Things I built

<table>
<tr>
<td colspan="2" valign="top">

<a href="https://graderaudit.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="images/graderaudit-dark.png"><img src="images/graderaudit-light.png" alt="The same trick against two graders: the naive one is fooled and gives full marks, the hardened one holds and gives none"></picture></a>

**[graderaudit](https://github.com/Aman4563/graderaudit)** · **[try it live](https://graderaudit.vercel.app)**: can a
model get full marks from your grader without doing the job? It sends known reward hacks to a reward function or a
[Harbor](https://github.com/harbor-framework/harbor) task, shows which ones pass, and says how to fix that. It also checks
every pull request as a GitHub Action. Of 27,159 sound graders made up to test it, it called none hackable.

`Python` `Docker` `RL environments` `Reward hacking`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Aman4563/finresearch"><img src="images/finresearch.gif" alt="The options strategy builder in finresearch: profit and loss follow as the expiry price moves"></a>

**[finresearch](https://github.com/Aman4563/finresearch)**: investment research for Indian markets that runs on your
own machine. AI agents must cite the page and line behind every claim. Python, not the model, does the arithmetic and
checks every quote. 260+ merged pull requests, 18 releases.

`Python` `FastAPI` `Next.js` `Postgres` `MCP`

</td>
<td width="50%" valign="top">

<a href="https://github.com/Aman4563/lumen-ai-notes"><img src="images/lumen-ai-notes.gif" alt="Lumen: searching the curriculum, opening a chapter and going through it in teaching mode"></a>

**[lumen-ai-notes](https://github.com/Aman4563/lumen-ai-notes)** · **[try it live](https://lumen-ai-notes-ashy.vercel.app)**:
an AI/ML curriculum from scratch, 23 parts and 143 lectures, in a study app that works offline, with a local AI tutor,
spaced repetition, narration and whiteboards. 90+ merged pull requests.

`React` `Vite PWA` `WebLLM` `RAG`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Aman4563/agent-tryout"><picture><source media="(prefers-color-scheme: dark)" srcset="images/agent-tryout-dark.svg"><img src="images/agent-tryout-light.svg" alt="Of 191 merged pull requests, 168 were left out, 16 dropped after a closer check and 7 kept as tasks, 3 of them with weak tests"></picture></a>

**[agent-tryout](https://github.com/Aman4563/agent-tryout)**: which coding agent fits your codebase? It turns a
repository's own merged pull requests into tasks with hidden tests, and grades each patch in a locked container. In
development: no agent has been measured yet.

`Python` `Docker` `Agent evaluation`

</td>
<td width="50%" valign="top">

<a href="https://github.com/Aman4563/said-and-heard"><picture><source media="(prefers-color-scheme: dark)" srcset="images/said-and-heard-dark.svg"><img src="images/said-and-heard-light.svg" alt="Four models compared with two simple counts: none beat the answer's length by the goal of 0.10"></picture></a>

**[said-and-heard](https://github.com/Aman4563/said-and-heard)**: can a small model mark a short exam answer point by
point? The goals were published before the tuned models were tested. None of the four models reached them, and the
result is published in full.

`PyTorch` `NLI` `Statistics`

</td>
</tr>
</table>

Also: **[verbatim-sms](https://github.com/Aman4563/verbatim-sms)** · **[try it live](https://verbatim-sms.vercel.app)**
tests how well existing tools read Indian bank and UPI messages. The best one gets 68% of 315 invented messages fully
right. No person has checked the labels yet, so the scores may change.

## Merged into other people's projects

<!-- OSS-CONTRIBUTIONS:START -->
**29 merged pull requests across 18 open-source projects.**

| Project | Pull request | Merged |
|---|---|---|
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | [fix(privacy): honour CLAUDE_MEM_EXCLUDED_PROJECTS saved as a JSON list](https://github.com/thedotmack/claude-mem/pull/8536) | 2026-12-30 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | [fix(webui): open the page when the saved subtitle size is outside the slider](https://github.com/harry0703/MoneyPrinterTurbo/pull/2075) | 2026-12-30 |
| [gofiber/fiber](https://github.com/gofiber/fiber) | [🐛 bug: read flash messages and old input behind encryptcookie](https://github.com/gofiber/fiber/pull/5231) | 2026-12-29 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | [fix(subtitle): keep Italian titles such as "Sig." and "Dott." with the name](https://github.com/harry0703/MoneyPrinterTurbo/pull/2051) | 2026-12-29 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | [fix(document): apply metadata_condition when listing documents](https://github.com/infiniflow/ragflow/pull/24354) | 2026-12-29 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | [fix(skills): find the project name from a repository subdirectory](https://github.com/thedotmack/claude-mem/pull/8406) | 2026-12-29 |
| [grpc-ecosystem/grpc-gateway](https://github.com/grpc-ecosystem/grpc-gateway) | [fix(openapiv3-merge): keep extensions in components](https://github.com/grpc-ecosystem/grpc-gateway/pull/7942) | 2026-12-29 |
| [fatedier/frp](https://github.com/fatedier/frp) | [fix(ssh): ignore blank lines and comments after the last authorized key](https://github.com/fatedier/frp/pull/5786) | 2026-12-29 |
| [modelscope/FunASR](https://github.com/modelscope/FunASR) | [fix(text_norm): keep the digits of numbers with leading zeros](https://github.com/modelscope/FunASR/pull/4390) | 2026-12-29 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | [fix(timeline): keep a prompt with line breaks on its one quoted line](https://github.com/thedotmack/claude-mem/pull/8376) | 2026-12-29 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | [fix(cost-report): count a reply's completed usage, not its first record](https://github.com/thedotmack/claude-mem/pull/8368) | 2026-12-29 |
| [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go) | [fix(client/transport): apply WithHTTPTimeout in any option order](https://github.com/mark3labs/mcp-go/pull/1655) | 2026-12-28 |
| [xorbitsai/inference](https://github.com/xorbitsai/inference) | [fix(webui): keep options and the CPU choice in the copied launch command](https://github.com/xorbitsai/inference/pull/6905) | 2026-12-28 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | [fix(syncer): keep an RSS item's own title, link and description](https://github.com/infiniflow/ragflow/pull/24238) | 2026-12-28 |
| [grpc-ecosystem/grpc-gateway](https://github.com/grpc-ecosystem/grpc-gateway) | [fix(openapiv2): don't require the replaced fields of google.protobuf.Any](https://github.com/grpc-ecosystem/grpc-gateway/pull/7907) | 2026-12-25 |
<!-- OSS-CONTRIBUTIONS:END -->

## What I work on

- **LLM evaluation and benchmarking:** custom harnesses that score reasoning, planning and tool use on long-horizon
  tasks by Pass@K, accuracy, latency and cost per call. Sweeps over temperature, sampling and reasoning effort found
  setups that cut API cost by **30% at the same accuracy**.
- **Long-horizon agent benchmarks:** multi-issue software-engineering tasks from real merged pull requests, with
  reproducible Docker environments, graded tests and recorded agent trajectories, scored on outcome, process and
  hard-check gates.
- **RL environments and verifiers (RLVR):** continuous rewards, and graders hardened against reward hacking with hidden
  tests and sandboxed execution. RLHF rubrics for instruction following, truthfulness and completeness.
- **Agent engineering:** multi-agent pipelines with planners, adversarial verifiers and cited evidence, MCP servers, and
  analysis of how multi-step workflows fail.
- **Voice and conversational AI:** voice and SMS agents on ElevenLabs and Twilio, grounded with embeddings and vector
  search, with documents on S3 and deployed on EC2.
- **Infrastructure and cost:** contributed to an automated evaluation workflow that cut manual effort by **98%**, cut
  Docker image build times by **more than 50%**, and ran reproducible evaluations on AWS (S3, EC2, ECR) and Azure.
- **Image to 3D:** a pipeline with image processing, pose estimation and 3D reconstruction (TensorFlow, OpenCV,
  TripoSR) that improved reconstruction accuracy by **25%**.

| | |
|---|---|
| **AI Research Engineer**, Ethara AI (Green Rider Technology LLP) | April 2025 to present |
| **Software Engineer, AI/ML**, Ethara AI (Green Rider Technology LLP) | February 2024 to March 2025 |
| **B.Tech, Computer Science and Engineering**, Medi-Caps University, Indore. CGPA 8.97 of 10 | 2020 to 2024 |
| **AWS Academy Graduate**: Cloud Foundations and Cloud Architecting | May and July 2023 |

## Technical stack

| Domain | Technologies |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, C++, SQL, Bash |
| **AI / ML & Deep Learning** | PyTorch, TensorFlow, Keras, scikit-learn, XGBoost, LightGBM, Prophet, ARIMA, Holt-Winters, PySpark, NumPy, Pandas |
| **LLM Training, Evaluation & Agents** | LoRA/QLoRA, PEFT, TRL, GRPO, DPO, RLHF, RLVR, Pass@K evals, LangGraph, LangChain, LangSmith, LiteLLM, RAG, CrewAI, AutoGen, OpenHands, Harbor, MCP |
| **NLP & Computer Vision** | BERT, FinBERT, DistilBERT, Transformers, YOLO, OpenCV, Grounding DINO, SAM, CLIP, vLLM, OCR, TF-IDF |
| **Voice AI & Real-Time** | LiveKit, ElevenLabs, Twilio, ASR, TTS, WebRTC, Amazon Connect, WebSockets, Streaming Pipelines |
| **Cloud, Inference & DevOps** | AWS (SageMaker, Lambda, EC2, S3, ECR, Bedrock), GCP, Azure AI Foundry, FastAPI, Next.js, React, Docker, ONNX, TensorRT, Apache Kafka, Apache Spark, GitHub Actions CI/CD |
| **Databases & Vector Search** | Qdrant, OpenSearch, PostgreSQL, MongoDB, Elasticsearch, Redis, Firebase |
