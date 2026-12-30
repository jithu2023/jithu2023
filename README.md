### Hi, I'm Jithumon 👋

Backend engineer intern at **FundsIndia** (mutual fund and stock investing platform), finishing a **BCA (Hons) in 2027** with a **9.5 CGPA**. I like problems where being *correct* matters more than looking correct: money movement, regulated flows, and AI agents that have to be measured before they ship.

Open to full-time **Software Engineer / Backend / AI Engineer** roles from **June 2027**: Chennai, Bengaluru, remote, or the UAE.

**Flagship projects**

| Project | What it proves | Stack |
|---|---|---|
| [payments-ledger](https://github.com/jithu2023/payments-ledger) | Double-entry ledger with idempotent transfers, deadlock-free row locking, a transactional outbox and self-reconciliation. CI runs 19 tests against real Postgres, then a load test: **20,000 transfers at ~1,200 req/s, 0 errors, every balance reconciled**. Locking order measured: naive approach = about 1,500 deadlocks in 1,600 transfers, ordered locking = 0 | Java 21, Spring Boot 3, PostgreSQL, GitHub Actions |
| [lsmkv](https://github.com/jithu2023/lsmkv) | LSM-tree key-value store written from scratch in Go: write-ahead log, SSTables with bloom filters, leveled compaction, Redis protocol. A test **SIGKILLs the writer 8 times mid-write/flush/compaction and verifies all 13,237 acknowledged writes survive**. 373k writes/s; bloom filters make missing-key lookups 12x faster | Go, race-detector tests, GitHub Actions |
| [mcp-langgraph-agent-evals](https://github.com/jithu2023/mcp-langgraph-agent-evals) | MCP tool server + LangGraph agent for investor support, with a golden dataset that **gates every push**: tool-selection accuracy 1.00, retrieval hit@1 0.95, zero account-data leaks. v2 lifted reworded-question accuracy 41% → 64% and correct declines 33% → 83% | Python, LangGraph, MCP, pytest |
| [h2o-mojo-churn-scoring](https://github.com/jithu2023/h2o-mojo-churn-scoring) | AutoML model taken to production: MOJO served from Spring Boot with a CI parity test proving Java predictions match training scores to 1e-16 | H2O-3, Java 21, Docker, Kubernetes |
| [CreatorsJoy RAG](https://github.com/jithu2023/creatorjoy-rag-challenge) · [live](https://creatorjoy-rag-challenge.vercel.app) | Built solo in ~20 hours for a YC-backed startup's screening (cleared in the top 1%). Eval set on 10 transcripts took retrieval failures from 40% to 0% | FastAPI, Next.js 15, ChromaDB, Groq |

**More:** [PolicyCentral](https://github.com/jithu2023/PolicyCentral) (RAG insurance recommender) · [AI Spend Audit](https://github.com/jithu2023/ai-spend-audit) (Next.js + Supabase, 19 Vitest tests) · [Resumind](https://github.com/jithu2023/ai-resume-analyzer) (client-side ATS analyzer)

**At FundsIndia**
- Owned the investor email/mobile change platform end to end via MF Central: dual-OTP verification, encrypted and signed submissions with retries, masked audit logs, Re-KYC triggers
- Eligibility engine routing Individual, NRI, Corporate, Minor and Joint investors to CAMS or KFintech
- Closed 2 IDOR vulnerabilities and removed plaintext OTPs from logs; ~80% faster responses with Redis caching
- Ship to AWS EKS with Docker, Kubernetes and Bitbucket Pipelines

**Tech:** Java · Spring Boot · Python · FastAPI · Node.js · TypeScript · PostgreSQL · MSSQL · MySQL · MongoDB · Redis · AWS · Docker · Kubernetes · LangGraph · LangChain · MCP · RAG

**DSA:** 5x CampusLeet challenge winner · [LeetCode](https://leetcode.com/u/Jithu_924/)

📫 [LinkedIn](https://www.linkedin.com/in/jithumonjacob) · jithujacob924@gmail.com
