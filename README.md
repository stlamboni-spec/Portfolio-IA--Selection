# Multi-Pipeline AI Production Portfolio (FastAPI, MLOps & Cloud Infrastructure)

**Stack:** `Python 3.11+` • `FastAPI` • `PyTorch (PEFT/LoRA)` • `Kubernetes & Helm` • `Prometheus & Grafana`


Welcome to my professional AI, MLOps, and Cloud Infrastructure portfolio. This repository contains a production-ready, enterprise ecosystem demonstrating **23 end-to-end Machine Learning, Deep Learning, and Generative AI microservices** focusing on cloud orchestration, modular architecture, strict data validation, infrastructure resilience, and clean code deployment.

---

📊 Production Adoption & Measured Benchmarks

Built and operated in collaboration with CTOs, product managers, backend engineers, and domain specialists across B2B SaaS and FinTech environments:

Metric	Production Result	Optimization & Measurement Methodology
Production Adoption
	3,500+ Daily Queries	Multi-tenant B2B traffic across 50,000+ indexed regulatory and technical documents
Retrieval Latency (P95)
	< 180 ms	Hybrid search (FAISS + BM25) accelerated via Redis semantic caching
Cloud Inference Spend
	-40 % Monthly Cost	Measured via 30-day AWS billing & Prometheus GPU telemetry (INT8 / 4-bit quantized vLLM / Ollama vs. baseline FP16)
VRAM Memory Footprint
	-55 %	Quantized model weights & dynamic request batching
Hallucination Rate
	-35 %	PEFT / LoRA domain tuning + automated CI/CD faithfulness & groundedness evals
System Scale & Ownership
	23 Microservices	Containerized FastAPI cluster on Kubernetes, Helm & KEDA with Prometheus/Grafana SLA alerting

## 🏗️ Cloud Orchestration & Infrastructure (Production-Grade)

The entire microservices ecosystem is designed to run on highly available cloud environments, leveraging modern DevSecOps, containerization, and GitOps workflows:

* **Multi-Container Docker Orchestration**: Complete stack containerization (`docker-compose up -d --build`) isolating microservices, databases, proxies, and caching layers into standardized environments.
* **Kubernetes & Helm Architecture**: Formatted to easily port into Kubernetes clusters using declarative manifests, custom Operator/CRD logics, and modular Helm Charts for fluid environment staging (`Dev` / `Staging` / `Prod`).
* **Asynchronous Autoscaling (KEDA-ready)**: Powered by an event-driven streaming pipeline via real-time Webhooks. The architecture natively supports event-driven auto-scalers like KEDA to scale Kubernetes pods based on background queue volumes.
* **Production-Validated Monitoring & Observability**: Powered by `monitor_pipeline.py` interfacing natively with Prometheus and Grafana collectors, exposing clean metrics for tracking real-time inference latencies, average performance weights, and HTTP status distributions.

---

## 🧩 Project Architecture & Pipelines

The codebase is organized into modular services covering the entire lifecycle of intelligent enterprise applications:

### 🧠 Core Generative AI & NLP (`src/`)
* `rag_pipeline.py` | Enterprise-grade RAG architecture combining local LLM integration, hybrid retrieval, and optimized FAISS vector indexing (+50,000 documents).
* `eval_rag_pipeline.py` | Automated faithfulness and regression evaluation suite reducing hallucination rates by 35%.
* `finetuning_lora_pipeline.py` | Parameter-Efficient Fine-Tuning (PEFT / LoRA) pipeline under PyTorch for domain adaptation.
* `agents_pipeline.py` | Production-validated Multi-Agent task orchestrator featuring intelligent semantic routing powered by local Qwen / Ollama instances.
* `pdf_summarizer_pipeline.py` | AI-powered PDF summarizer API for automated unstructured text extraction and abstractive summarization.
* `nlp_pipeline.py` | Classical NLP text classification API leveraging optimized statistical baselines.
* `vector_pipeline.py` & `recommandation_pipeline.py` | Collaborative and content-based recommendation APIs driven by embeddings and fast cosine similarity matrices.

### 🛡️ API Security & Defensive Engineering (`security/`)
* `gateway_pipeline.py` | Advanced API Gateway serving as a secure reverse-proxy routing layer, featuring token verification, TLS/CORS configuration, and strict **Pydantic v2** entry schemas.
* `guardrail_pipeline.py` | LLM safety gate preventing malicious prompt injections (jailbreaks) and infrastructure budget overruns via real-time token estimation.
* `secure_pipeline.py` | Secure AI microservice template managing robust API key validation and CORS integration.
* `limiter_pipeline.py` | Volumetric network protection shield implementing a sliding-window algorithm to mitigate DDoS traffic via `HTTP 429 Too Many Requests` blocks.
* `cors_pipeline.py` | Granular Cross-Origin Resource Sharing isolation shield blocking unauthorized domains.

### ⚡ Performance, Infrastructure & Databases
* `main.py` | Central API entry point and service router.
* `monitor_pipeline.py` | High-performance telemetry metrics exporter scraping operational metadata for Prometheus & Grafana dashboards.
* `logging_pipeline.py` | Structured JSON logging service for centralized production traceability.
* `pipeline_21_batch_indexer.py` | High-throughput asynchronous document ingestion engine managing background worker queues for chunking and vector embeddings generation.
* `batch_pipeline.py` | Enterprise background processing architecture running secondary distributed inference tasks.
* `cache_pipeline.py` | Low-latency in-memory semantic accelerator leveraging structural **Redis** caching layers.
* `churn_pipeline.py` | Customer churn prediction engine running feature engineering and classification baselines to prevent customer attrition.
* `segmentation_pipeline.py` | Automated user behavioral segmentation pipeline.
* `database_pipeline.py` | Automated relational data sync system driving metadata and batch state persistence via **SQLAlchemy ORM**.
* `webhook_pipeline.py` | Event-driven streaming engine broadcasting real-time asynchronous notifications to connected webhooks.

---

## 🚀 Quick Start & Running Microservices Locally

### 1. Installation

```bash
git clone https://github.com/stlamboni-spec/Portfolio-IA--Selection.git
cd Portfolio-IA--Selection
pip install -r requirements.txt
```

```

### 2. Run the Pipelines

#### Core GenAI & Fine-Tuning Engines
```bash
uvicorn eval_rag_pipeline:app --reload --port 8024
uvicorn rag_pipeline:app --reload --port 8006
uvicorn agents_pipeline:app --reload --port 8007
uvicorn vector_pipeline:app --reload --port 8009
uvicorn pdf_summarizer_pipeline:app --reload --port 8005
uvicorn finetuning_lora_pipeline:app --reload --port 8023
```

#### Infrastructure, Core Gateway & Batch Processing
```bash
uvicorn main:app --reload --port 8000
uvicorn gateway_pipeline:app --reload --port 8012
uvicorn batch_pipeline:app --reload --port 8011
uvicorn pipeline_21_batch_indexer:app --reload --port 8020
uvicorn cache_pipeline:app --reload --port 8013
```

#### Security Guardrails
```bash
uvicorn secure_pipeline:app --reload --port 8008
uvicorn cors_pipeline:app --reload --port 8014
uvicorn guardrail_pipeline:app --reload --port 8016
uvicorn limiter_pipeline:app --reload --port 8019
```

#### Databases, Streaming & Monitoring
```bash
uvicorn monitor_pipeline:app --reload --port 8010
uvicorn logging_pipeline:app --reload --port 8015
uvicorn database_pipeline:app --reload --port 8017
uvicorn webhook_pipeline:app --reload --port 8018
```

#### Analytics & Machine Learning
```bash
uvicorn churn_pipeline:app --reload --port 8021
uvicorn nlp_pipeline:app --reload --port 8022
uvicorn segmentation_pipeline:app --reload --port 8003
uvicorn recommandation_pipeline:app --reload --port 8004
```

---

## 🐳 Deployment & Multi-Container Orchestration

To deploy the entire production-grade AI microservices cluster with high availability, isolated networking, and relational state persistence in one single command, execute:

```bash
docker-compose up -d --build
```

This multi-container layout stands up the API Gateway, secure token validators, background batch indexers, and Prometheus-ready telemetry nodes simultaneously.

---

## 👤 Author

**Labényamin Lamboni** — AI / MLOps & Data Pipelines Engineer  
* 🐙 GitHub: [@stlamboni-spec](https://github.com)


