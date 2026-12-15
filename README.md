### Hi, I'm Sunny (孙炜烁)

Enterprise AI Delivery Consultant / Forward Deployed Engineer focused on **private LLM deployment, deterministic-vs-AI boundary design, and pre-launch risk acceptance**.

> Core principle: **Draw a hard line between what belongs to AI and what must stay deterministic** — because an LLM doing arithmetic, permission checks, or unverified compliance logic gives you an output that looks right until the first real audit fails.

---

### Open-Source Projects — AI Delivery Guardrail Duo

| Project | Role in AI Delivery | Highlights | Links |
|---|---|---|---|
| **[`rag-gate`](https://github.com/Sun-rise-dev/rag-gate)** | **Pre-launch RAG / Agent Acceptance Gate** | Zero-LLM deterministic L1 redlines (cross-role RBAC isolation, full-payload CN+Global PII redaction, normalized dosage/currency grounding, unknown refusal) + optional L2 semantic judge with `PrivacyEgressGuard` + three-state `GO / NO-GO / PENDING_REVIEW` CLI & zero-CDN interactive HTML sign-off report | [Repo](https://github.com/Sun-rise-dev/rag-gate) · [Live Interactive Demo](https://sun-rise-dev.github.io/rag-gate/) · [中文文档](https://github.com/Sun-rise-dev/rag-gate/blob/main/README_CN.md) |
| **[`skill-guard`](https://github.com/Sun-rise-dev/skill-guard)** | **Pre-install Agent Skill Security Auditor** | Zero-dependency static security scanner & permission manifest generator for AI Agent Skills (`SKILL.md`), Cursor Rules, and MCP configurations — catching plaintext secret leaks and covert exfiltration before installation | [Repo](https://github.com/Sun-rise-dev/skill-guard) |

---

### Focus Areas

- **Private AI Stack & Deployment**: Linux / WSL2, CUDA & Container Passthrough, vLLM / Ollama, LiteLLM Routing, Dify, RAGFlow, Supabase
- **Delivery Standards**: Multi-role RBAC verification, zero-hardware local PII masking, golden-set quantitative acceptance, source-document conflict attribution, business-pipeline monitoring
- **Portfolio & Case Studies**: [sun-rise-dev.github.io/sunny-portfolio](https://sun-rise-dev.github.io/sunny-portfolio/)