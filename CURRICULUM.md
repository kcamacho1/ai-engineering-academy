# Applied AI Engineering: 36-week curriculum
**Personal learning plan for Key | December 2026 | 324 planned study hours**

## Program outcome

Build and evaluate secure AI applications, from data preparation and classical ML to deep learning, LLMs, retrieval, agents, deployment and robotics. This is an applied engineering curriculum, not a replacement for an accredited degree or ML research program. It assumes your existing Python, SQL, web development, Git, Linux, networking and Security+ foundation. Use your WGU mathematics work as reinforcement rather than duplicating it.

**Schedule:** 36 instructional weeks (nine four-week phases), 9 hours/week. Reserve extra weeks for college exams, certification-specific preparation and project revisions. A full calendar nine months may include additional buffer weeks.

### Weekly teaching routine
- Monday (1h): Complete first assigned reading/video and write three concept notes.
- Tuesday (1h): Reproduce the training example without copying blindly.
- Wednesday (1h): Solve the week's conceptual or quantitative exercises.
- Thursday (1h): Build the week's lab and write automated checks.
- Saturday (3h): Implement the project milestone, debug and commit.
- Sunday (2h): Evaluate results, answer the checkpoint question, document limitations and plan next week.

### Completion standard
Each week: submit a runnable notebook or module, at least one test/check, a brief explanation and results, and a Git commit. Each phase: score at least 80/100 on the rubric below and meet the phase's acceptance tests. If you miss the gate, repeat the weakest lab before proceeding. Targets below are learning targets, not guaranteed model results. Record misses and diagnose rather than manipulating results.

### Required setup and data policy
Use Python virtual environments, VS Code, Git/GitHub, Jupyter, pandas, NumPy, scikit-learn, pytest and later PyTorch, Ollama, Qdrant and Docker. Start CPU-first on your MacBook or spare laptop. Free Kaggle/Colab quotas are optional and not guaranteed. Use a small local model compatible with available RAM and current licensing. Never upload employer records, patient information, credentials, service manuals without authorization, or private network data. Use synthetic data and public, licensed resources. Medical projects are educational demonstrations, not clinical decision support.

Recommended repository layout for each project:
```
README.md
src/
tests/
notebooks/
data/README.md
docs/architecture.md
docs/evaluation.md
docs/security.md
requirements.txt (or pyproject.toml + lock file)
.env.example
.gitignore
```
Keep secrets and raw nonpublic datasets out of Git. Pin dependencies and store only reproducible, licensed example data. Track experiments, seeds, test splits and versions.

## Phase 1 — Mathematics and data engineering (Weeks 1–4)
**Objective:** Represent data mathematically, prepare a trustworthy dataset and communicate its limitations.

**Free training:** [3Blue1Brown linear algebra](https://www.manning.com/livevideo/3blue1brown-essence-of-linear-algebra), [Essence of calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM), [Kaggle Learn](https://www.kaggle.com/Learn) (Pandas exercises), [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) (numerical data and datasets).

| Week | Instruction and objectives | Lab and project milestone | Mastery check |
|---|---|---|---|
| 1 — Vectors and matrices | 3Blue1Brown: vectors, linear combinations, matrix transformations. Compute dimensions, dot products and norms. | Implement dot product manually, then NumPy; compare with matrix multiplication. Design synthetic device-event schema (device ID, model category, timestamp, age, maintenance interval, temperature, battery condition, outcome). | Explain why matrix dimensions must align; verify three hand calculations with NumPy. |
| 2 — Probability and statistics | Google MLCC numerical data/dataset modules. Mean, median, spread, distributions, conditional probability, correlation vs causation. | Generate a seeded synthetic dataset; plot distributions, missingness and a correlation matrix. Compute P(failure given low battery) with counts and explain confounding. | Correctly interpret conditional probability and explain why correlation does not establish cause. |
| 3 — Calculus and optimization | 3Blue1Brown calculus opening series and Google MLCC linear regression introduction. Derivatives, partial derivatives, gradients and learning rates. | Derive squared-error gradient for one parameter. Implement gradient descent in NumPy, graph loss vs iteration. Add data validation and feature scaling. | Gradient agrees with finite-difference check within reasonable tolerance; explain divergence at high learning rate. |
| 4 — Data wrangling | Kaggle Pandas: filtering, grouping, missing values, joins and types. Review reproducibility. | Clean synthetic device data, remove duplicate events, handle missingness, produce summary tables and data dictionary. | Tests reject invalid timestamps/ranges, deterministic generation, no unexplained dropped records. |

### Project 1 — MedTech Data Explorer
**Problem:** Help a fictional biomedical team understand maintenance patterns, not predict patient outcomes.
**Inputs:** 1,000+ generated records, with documented variable assumptions, random seed and missing/duplicate examples.
**Build sequence:** schema → generator → validation/cleaning → exploratory notebooks → simple Streamlit or FastAPI dashboard.
**Requirements:** show record count, category, maintenance trends, missingness, correlation chart and known limitations. Provide CSV export only for the synthetic sample.
**Deliverables:** dataset generator, data dictionary, cleaned dataset pipeline, dashboard screenshot, tests and README.
**Acceptance:** repeat generation with same seed; pass all schema tests; explain three observations and one confounder. No claim about real device failure rates.
**Portfolio link:** foundation for your MedTech Risk Dashboard.

## Phase 2 — Classical machine learning (Weeks 5–8)
**Objective:** Train, compare and evaluate supervised models with defensible testing.

**Free training:** [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) (linear regression, logistic regression, classification, overfitting, datasets, categorical features), [Kaggle Intro to ML](https://www.kaggle.com/learn/intro-to-machine-learning), [Google MLCC exercises](https://developers.google.com/machine-learning/crash-course/exercises).

| Week | Instruction and objectives | Lab and project milestone | Mastery check |
|---|---|---|---|
| 5 — Baselines and regression | Google linear regression; Kaggle model basics, decision trees and validation. Understand features, targets, MAE and RMSE. | Predict synthetic maintenance workload from historical features; compare a mean baseline and regression model. Start a separate binary future-event dataset. | Calculate MAE by hand; distinguish regression from classification, avoid future information. |
| 6 — Classification | Google logistic regression/classification: decision thresholds, confusion matrix, precision, recall, F1 and ROC/AUC. | Train logistic regression; compare majority baseline; plot PR curve and examine class imbalance. Split by device or time to prevent leakage. | Explain false positive/negative tradeoff and why accuracy can mislead. |
| 7 — Trees and tuning | Kaggle validation, underfitting/overfitting, random forests. Build preprocessing with a sklearn Pipeline, cross-validation and limited parameter search. | Compare logistic regression, decision tree and random forest on validation folds; investigate feature importance cautiously. | Reproduce cross-validation; identify a leakage variable and remove it; leave test set untouched. |
| 8 — Evaluation and delivery | Google overfitting and fairness modules; review metrics and error analysis. | Freeze the best validation choice, run held-out test once, document uncertainty and feature drift. Expose score and educational limitations in a dashboard. | Report baseline, precision, recall, F1 and test split definition; show three error cases. |

### Project 2 — MedTech Risk Dashboard: ML edition
**Problem:** Rank fictional equipment for maintenance review using simulated future event labels.
**Architecture:** synthetic history → leakage-safe feature pipeline → baseline/models → calibrated or clearly labeled uncalibrated scores → read-only dashboard.
**Requirements:** two model families, grouped/time split, fixed seed, comparison report, threshold controls and limitations.
**Acceptance:** reproducible metrics; no training on held-out groups; model compared against baseline; disclose if it fails to beat baseline. Report precision/recall rather than asserting a universal target.
**Deliverables:** trained pipeline artifact (trusted local use only), evaluation notebook, model card, dashboard and tests. Never use this to prioritize actual patient equipment without institutional validation.
**Career checkpoint:** Junior ML/AI project candidate; optional AWS AI Practitioner prep after Phase 2 or 4.

## Phase 3 — Deep learning (Weeks 9–12)
**Objective:** Implement a training loop, understand backpropagation and evaluate image models.

**Free training:** [PyTorch Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html), [fast.ai Practical Deep Learning](https://course.fast.ai/) (getting started, neural net foundations, transfer learning), [fast.ai free book](https://course.fast.ai/Resources/book).

| Week | Instruction and objectives | Lab and project milestone | Mastery check |
|---|---|---|---|
| 9 — Tensors and neural nets | PyTorch Quickstart, Tensors, Datasets/DataLoaders; activation functions and dense layers. | Train a tiny MLP on FashionMNIST or a small tabular dataset; implement batch handling; write input/output shape tests. | Explain tensor shape, batch dimension and forward pass. |
| 10 — Loss, gradients, training | PyTorch Build Model, Autograd, Optimization; fast.ai foundations. | Implement training/evaluation loops; log loss; compare learning rates and optimizers; save weights. | Explain gradient accumulation, train/eval mode and why held-out loss matters. |
| 11 — Computer vision | fast.ai image classification and transfer learning; augmentation, CNN intuition, precision/recall. | Gather your own photos of resistors, capacitors and diodes (or use a licensed dataset); split by physical item/session; compare small CNN and pretrained features. | Prevent near-duplicate leakage; show confusion matrix and misclassified examples. |
| 12 — Inference and evaluation | PyTorch Save & Load Model; inference, batching and limitations. | Create image upload demo, preprocessing pipeline, class scores and abstain threshold tuned on validation. Measure CPU inference time. | Test valid/invalid image types, size limits and low confidence; document accuracy by class and speed. |

### Project 3 — Electronic Component Vision Classifier
**Problem:** Identify common components from photos for an educational electronics bench.
**Data:** your own labeled images across lighting/backgrounds, preferably 30+ distinct items or sessions per class where feasible; if not, disclose sample limitations. Keep a public benchmark fallback.
**Build:** dataset loader → baseline → small CNN/transfer-learning model → error analysis → demo.
**Acceptance:** report macro F1, per-class recall, confusion matrix, held-out split design, median latency; abstain on low-confidence/unsupported photos; never infer electrical ratings from appearance alone.
**Deliverables:** training script, model card, license notes, inference demo, tests and sample images.

## Phase 4 — Large language models (Weeks 13–16)
**Objective:** Understand transformers, run local inference and evaluate model adaptation.

**Free training:** [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) (transformers, using models, tokenizers and fine-tuning; later advanced chapters), [Hugging Face Learn](https://huggingface.co/learn).

| Week | Instruction and objectives | Lab and project milestone | Mastery check |
|---|---|---|---|
| 13 — Transformers and tokens | LLM course Chapter 1 and model usage: attention, autoregression, context windows, tokenization. | Tokenize sample synthetic advisory text; compare token counts; calculate an illustrative attention-weighted sum; run a small pretrained model. | Describe next-token prediction vs search; distinguish context length from model memory. |
| 14 — Local model inference | LLM course model usage/tokenizers; compare chat templates, temperature, sampling and quantization concepts. | Run two feasible local model configurations via Ollama; benchmark fixed prompts, time to first token, tokens/s and peak memory if available. | Explain accuracy/latency/memory tradeoffs; log hardware and settings. |
| 15 — Structured output and evaluation | LLM course fine-tuning fundamentals; prompt design, JSON schemas, dataset/label quality. | Build structured cybersecurity advisory summarizer using synthetic records. Validate output against a schema, retry safely and create 30 labeled examples. | Compare two prompt variants against the same benchmark; detect unsupported claims and invalid JSON. |
| 16 — Adaptation and comparison | LLM course advanced fine-tuning chapters; LoRA/QLoRA concepts, PEFT, training vs inference. | Optional small LoRA run on a free GPU or tiny local model; otherwise reproduce a tiny supervised experiment and plan a LoRA setup. Compare prompt-only baseline on held-out examples. | Explain trainable adapters vs full fine-tuning; report quality/compute and avoid claiming training if not run. |

### Project 4 — Local Security Assistant v2
**Problem:** Summarize synthetic advisories and classify security topics offline.
**Build:** local model wrapper → structured advisory classifier → output validator → evaluation harness → frontend/API.
**Acceptance:** 30+ held-out test examples; report schema-valid rate, factual correctness and latency; target 95% valid JSON through validation/retry, or document gap. Agent has no arbitrary command execution or network access.
**Deliverables:** benchmark CSV/JSON, prompt templates, local run guide, model license notes, tests, demo. Optional adapter checkpoint only if actually trained.
**Credential gate:** NVIDIA NCA-GENL after this phase plus exam blueprint review and NVIDIA-specific practice.

## Phase 5 — Retrieval-augmented generation (Weeks 17–20)
**Objective:** Build grounded document QA with measurable retrieval and answer quality.

**Free training:** [Qdrant Get Started tutorials](https://qdrant.tech/documentation/tutorials-get-started/) (Semantic Search 101 Local, Hybrid Search), [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) (embeddings and model usage).

| Week | Instruction and objectives | Lab and project milestone | Mastery check |
|---|---|---|---|
| 17 — Ingestion and embeddings | Qdrant local semantic search: chunking, metadata, embeddings, cosine similarity. | Ingest 10+ public/authorized documents or authored fictional service notes; preserve document/page/section metadata. Compare chunk sizes. | Explain why embeddings are not exact text matches; verify stable chunk IDs. |
| 18 — Retrieval | Qdrant hybrid search: dense vs keyword retrieval and result fusion. | Build semantic index locally; compare keyword, dense, and hybrid retrieval on 25 labeled queries. | Calculate Recall@k manually for a sample query; report test retrieval results. |
| 19 — Grounded generation | LLM course model usage; context assembly, citations, no-answer policy. | Feed top passages to local model, require source IDs and validate that cited text was retrieved. Add out-of-scope queries. | Correctly refuse unanswered questions; inspect unsupported answers and citation mismatch. |
| 20 — Evaluation and UX | Review Qdrant retrieval tutorials; build evaluation harness for retrieval and generation separately. | Test 30–50 questions including unanswerable and adversarial document content; run two configurations, add source viewer and ingestion error handling. | Report Recall@5, answer-supported fraction, refusal rate for unanswerable questions, latency. |

### Project 5 — Service Manual Knowledge Assistant
**Problem:** Locate supporting passages in authorized/public or synthetic equipment reference material.
**Architecture:** parser → chunks + metadata → local vector store → retrieval → local LLM → source validation → UI.
**Requirements:** document-level metadata, citation viewer, retrieval comparison, refuse missing evidence, read-only answers, no live clinical instructions or device-control tools.
**Acceptance:** ≥30 benchmark questions; target Recall@5 ≥0.80 and ≥0.80 supported answers as aspirational targets; disclose measured outcomes; verify cited source IDs exist and no secrets are indexed.
**Deliverables:** ingestion CLI, index rebuild instructions, labeled test set, evaluation report, architecture diagram and demo. Reuse retrieval components in Vulnerability Triage.

## Phase 6 — AI agents and automation (Weeks 21–24)
**Objective:** Implement constrained tools, MCP integration, stateful workflows and reliable human approval.

**Free training:** [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/en/unit0/introduction), [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction), [LangChain Academy Introduction to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph). Focus on first modules, tools, state, memory and human control; choose one framework.

| Week | Instruction and objectives | Lab and project milestone | Mastery check |
|---|---|---|---|
| 21 — Tools and workflows | HF Agents Unit 1: tool definitions, observations, agent loops; structured outputs. | Implement three read-only Python tools for synthetic workflow inventory, duration lookup and rule-based feasibility check; enforce argument schemas. | Distinguish deterministic workflow from agent; reject invalid tool args. |
| 22 — MCP | HF MCP onboarding and fundamentals, first server/client exercises. | Build local MCP server exposing only mock business workflow data; integrate with approved local client and test permission boundaries. | Explain client/server, tool/resource distinctions and risks of untrusted tool outputs. |
| 23 — State and human oversight | LangGraph Modules 1–3 (graph, state, memory/human review concepts); cap loops and retries. | Develop graph: intake → analyze → generate options → policy review → draft report; use approval gate for any external action (simulated only). | Tests show unsafe/unapproved action cannot run; workflow terminates within a step budget. |
| 24 — Reliability and final assignment | HF Agents use cases/final assignment or LangGraph assistant module; evaluate agent behavior. | Add transparent recommendations, assumptions, estimated time savings using user-provided figures, deterministic calculation and error recovery. Benchmark 20 scenarios. | Report task success, tool validity, approval bypass attempts blocked and observed failures. |

### Project 6 — Small Business AI Automation Consultant
**Problem:** Analyze a small company's mock workflow and recommend practical automations, aligning with your business plan.
**Inputs:** fictional process descriptions, volume, minutes/task, bottlenecks and business constraints.
**Architecture:** intake form → read-only MCP tools → bounded agent graph → deterministic impact calculator → review → proposal.
**Requirements:** business-friendly output, explain feasibility and assumptions, never connect to live customer systems by default, no money transfer or external writes. Mock actions and separate plan/execute modes.
**Acceptance:** 20+ scenarios with expected outputs; blocked unapproved actions in every policy test; arithmetic unit tests; evaluate missing information and invalid inputs.
**Deliverables:** working UI, tool server, state diagram, approval tests, evaluation report; sample proposal with no unsupported ROI guarantees.
**Credential gate:** HF Agents Unit 1 certificate; attempt Microsoft Applied Skills after completing Foundry-specific training if desired.

## Phase 7 — MLOps and AI infrastructure (Weeks 25–28)
**Objective:** Package, deploy, monitor and maintain an AI service locally with a defensible operations workflow.

**Free training:** [Made With ML MLOps](https://madewithml.com/courses/mlops/) (design, data, training, tracking, testing, serving, CI/CD and monitoring). Use official Docker/CI practice documentation and whichever local runtime you already use. Cloud-specific exam labs are optional, not required for the phase.

| Week | Instruction and objectives | Lab and project milestone | Mastery check |
|---|---|---|---|
| 25 — APIs and testing | Made With ML design/testing/serving sections. Define contracts, health/readiness, versioning and test fixtures. | Wrap Project 2 or 4 in FastAPI; validate requests; add unit and integration tests, health endpoint and structured errors. | Run tests without network and ensure bad inputs return safe errors. |
| 26 — Containers and CI | Made With ML production/CI-CD material; learn Dockerfiles, image layers, build reproducibility and secrets. | Dockerize application and optional vector DB using local compose. Add GitHub Actions for lint/test/build; pin dependencies and avoid embedding secrets. | Fresh clone runs using documented steps; CI catches deliberate test failure. |
| 27 — Experiment tracking and performance | Made With ML tracking, training and monitoring. Learn artifact versioning, throughput, p50/p95 latency and drift indicators. | Log experiment IDs, metrics and config with MLflow or a simple local tracker; simulate workload, measure CPU memory/time; add structured redacted logs. | Compare runs with identical test sets; explain p95 and alert threshold selection. |
| 28 — Deployment and recovery | Made With ML deployment/monitoring sections; safe rollout, model version and rollback strategy. | Release a local container, add health check and monitor, test invalid model artifact and rollback to prior tagged release; write incident runbook. | Demonstrate rollback, no credentials in logs, and a documented recovery procedure. |

### Project 7 — AI Service Production Kit
**Problem:** Turn an existing AI prototype into a reproducible, testable service.
**Scope:** one API + model, optional RAG store, local containers, CI, tracking, performance report, deployment and rollback.
**Acceptance:** clean setup documented and tested; automated unit/integration suite; healthy endpoint; benchmark with at least 30 requests and p50/p95 latency; rollback demonstration; no secret leakage.
**Deliverables:** Dockerfile, compose configuration, CI, versioned releases, model card, monitoring/runbook, architecture diagram.
**Credential gate:** Azure AI-103 or AWS MLA-C02 after extended vendor-specific practice; CKAD requires additional Kubernetes training.

## Phase 8 — AI cybersecurity (Weeks 29–32)
**Objective:** Threat-model, test and harden AI systems with authorization, measurable controls and audit evidence.

**Free training:** [MITRE ATLAS](https://atlas.mitre.org/), [NIST AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook/), [OWASP GenAI Security Project](https://genai.owasp.org/) (review LLM risks and mitigation guidance). These references are open educational material, not certifications. Test exclusively on local systems you own or are authorized to evaluate.

| Week | Instruction and objectives | Lab and project milestone | Mastery check |
|---|---|---|---|
| 29 — Threat models | MITRE ATLAS and OWASP GenAI risks; data flow, trust boundaries, threat actors, misuse cases. | Diagram Projects 5/6; enumerate assets, risk scenarios and controls; map 8+ risks to a threat taxonomy. | Distinguish ordinary app security from AI-specific attack surfaces. |
| 30 — Defensive evaluation | OWASP prompt injection and sensitive information risk; test instructions embedded in benign mock documents; security boundaries and secret minimization. | Write safe local test fixtures using synthetic canary values and harmless forbidden operations; compare pre/post controls. | No synthetic canary leakage under test; untrusted documents cannot change tool permissions. |
| 31 — Agent permissions and governance | NIST Playbook Govern, Map, Measure, Manage; privilege, provenance, logging, human review and data integrity. | Add tool allowlist, schema validation, separate approval, step limits, budget limits and redacted audit logging; write risk register. | Automated denial tests for unauthorized tools and missing approval; log only necessary fields. |
| 32 — Audit and hardening | Revisit ATLAS/OWASP/NIST; design repeatable assessment, severity, remediation and residual risk. | Run 30+ defensive regression cases; classify failures, patch, rerun, record results and produce executive/technical reports. | All critical authorization tests pass; document remaining failures and residual risk without claiming universal protection. |

### Project 8 — Secure AI Evaluation Framework
**Problem:** Help developers identify unsafe behaviors in their own AI applications.
**Architecture:** local test fixtures → evaluation runner → policy checks → evidence → risk register → dashboard/report.
**Requirements:** test unauthorized actions, bogus source citations, synthetic data leakage, untrusted document instructions, invalid tool parameters and loop termination. No real secrets, unauthorized systems or broadly deployable offensive tooling.
**Acceptance:** at least 30 deterministic or repeatable fixtures; baseline vs hardened results; critical boundary tests must pass; explain stochastic behavior and limits of tests.
**Deliverables:** harness, risk register, mitigation matrix, reproducible test evidence, threat model, executive summary.
**Credential gate:** CompTIA SecAI+ after Phase 8 and exam-specific review; ISACA AAISM later if you earn full active CISSP/CISM.

## Phase 9 — Edge AI and robotics (Weeks 33–36)
**Objective:** Integrate local perception and controlled actions into a safe demonstration using your Petoi robot or a simulator.

**Free training:** [Hugging Face Robotics Course](https://huggingface.co/learn/robotics-course/en/unit0/1) (classical robotics, datasets, robot learning concepts), [Hugging Face Learn](https://huggingface.co/learn) (computer vision course). Use your specific Petoi model's documented command interface; simulator-first is mandatory.

| Week | Instruction and objectives | Lab and project milestone | Mastery check |
|---|---|---|---|
| 33 — Robotics foundations | Robotics course onboarding, sensors, actions, state and feedback; distinguish control loop from LLM. | Implement simulated robot interface with state, stop and discrete approved actions; create a state machine; test disconnect behavior. | Show every invalid command is rejected and stop safely overrides other actions. |
| 34 — Edge perception | HF robotics/computer vision material; inference tradeoffs, image preprocessing, latency. | Run a small detector/classifier on sample images or webcam in a safe static scene; measure CPU latency, confidence and false positives. | Describe perception failure cases and trigger safe no-action behavior when uncertain. |
| 35 — Planning and integration | HF robotics course robot learning concepts; high-level planning vs low-level safe control. | Local model produces structured action suggestions; deterministic validator enforces allowlist and movement limits; add human confirmation and simulation. | Test malformed output, out-of-range actions, duplicate messages and disconnection. |
| 36 — Hardware demo and evaluation | Review robotics safety, integration and evaluation. If hardware is compatible, connect per vendor documentation and start with supervised low-risk commands; otherwise retain simulator. | Demonstrate stop, one vetted action and rollback to neutral/rest state in clear controlled space. Run 20 simulation tests, then a few supervised hardware checks if safe. | Stop/timeout tests pass; no LLM sends raw motor commands; disclose simulator-only scope if hardware not tested. |

### Project 9 — Petoi Local AI Companion
**Problem:** Explore a constrained offline robot assistant without giving a language model unrestricted physical control.
**Architecture:** camera/sensor input → local perception → LLM high-level suggestion → deterministic policy → human confirmation → Petoi approved motion interface.
**Requirements:** explicit stop, rate and step limits, disconnect fail-safe, no camera upload, approved motion allowlist, supervised operation away from pets/people/edges and obstructions. Hardware is optional; no extra hardware purchase required.
**Acceptance:** 20+ simulated test cases; safe rejection for malformed/unauthorized inputs; measure end-to-end latency; document hardware configuration and limits. Hardware results only if actually tested.
**Deliverables:** simulator, safe control interface, policy tests, architecture, short demo video or GIF, evaluation report and threat model.
**Stretch topics:** ROS 2 nodes/topics/services, ONNX export, more sophisticated perception and TinyML, after learning basics. No credential necessary for this phase.

## Scoring rubric (apply to every phase)
| Category | Points | Evidence |
|---|---:|---|
| Concept mastery | 20 | Explain checkpoint concepts without notes and solve one new example. |
| Working implementation | 30 | Requirements met, reproducible commands, meaningful functionality. |
| Evaluation and testing | 25 | Baselines or test cases, honest metrics, known failures, no leakage. |
| Documentation and usability | 15 | README, diagram, data/model provenance, clear demo. |
| Security, ethics and maintainability | 10 | Safe boundaries, privacy, dependency hygiene and limitation disclosure. |
| Total | 100 | Gate: 80+ AND all mandatory safety/authorization tests pass. |

## Certification and career milestones
Prices are indicative US exam or assessment fees checked December 29, 2026, not packages; tax, optional prep, renewals, membership, cloud usage and retakes may add costs. Check the live exam page and blueprint before paying. A course certificate is evidence of course completion, not equivalent to an independently proctored professional certification. The roles below are plausible targets supported by your existing experience, projects and credential; none guarantees employment or automatically meets employer requirements.

| When / knowledge coverage | Credential and official link | Estimated fee | Remaining preparation and role alignment |
|---|---|---:|---|
| Phase 1–2 | [Kaggle Learn Pandas / Intro to Machine Learning certificates](https://www.kaggle.com/Learn) | $0 | Complete course exercises (availability may change). Course certificates; useful evidence for data/AI intern, junior analyst or junior ML project roles. |
| Phase 2–4 | [AWS Certified AI Practitioner](https://aws.amazon.com/certification/certified-ai-practitioner/) | $100 | Learn AWS Bedrock, SageMaker concepts, responsible AI, security and exam outline. Foundational; AI solutions associate, AI automation analyst, technical AI support. Optional if pursuing more technical certs. |
| Phase 4–5 | [NVIDIA Certified Associate: Generative AI LLMs (NCA-GENL)](https://www.nvidia.com/en-us/learn/certification/generative-ai-llm-associate/) | $125 | Review NVIDIA-specific tools, LLM app integration, data and evaluation blueprint. Associate generative AI developer, LLM application developer, junior AI engineer. |
| Phase 6 | [Hugging Face AI Agents Course Unit 1 certificate](https://huggingface.co/learn/agents-course/en/unit1/get-your-certificate) | $0 | Pass 80% of Unit 1 quiz; pursue final course credential if available and complete requirements. Course certificate; agent developer, AI automation developer portfolio evidence. |
| Phase 6 | [Microsoft Applied Skills: Develop an agent with integrated tools](https://learn.microsoft.com/en-us/credentials/applied-skills/develop-an-agent-with-integrated-tools/) | $0 estimated | Complete Microsoft Learn training and hands-on Foundry lab; a narrow skills credential, not AI-103. AI agent developer, automation engineer, Azure AI associate. Verify assessment availability. |
| Phase 6–7 plus Azure study | [Microsoft Certified: Azure AI Apps and Agents Developer Associate (AI-103)](https://learn.microsoft.com/en-us/credentials/certifications/exams/ai-103) | $165 | Build and manage Azure/Foundry solutions, agents, models, security and monitoring; use current study guide and practice assessment. Azure AI engineer, applied AI engineer, AI solutions developer. |
| Phase 7 plus AWS study | [AWS Certified Machine Learning Engineer – Associate](https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/) | Budget $150 standard; beta $75 if available | Review MLA-C02 blueprint (updated exam standard rollout expected early 2027); AWS recommends ~1 year hands-on ML services experience. Add SageMaker, Bedrock, data prep, orchestration, deployment, monitoring and IAM labs. ML engineer, MLOps engineer, LLMOps engineer, backend AI developer. |
| Phase 7 plus Kubernetes extension | [Linux Foundation Certified Kubernetes Application Developer (CKAD)](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/) | $445 | Extra hands-on Kubernetes practice: pods, services, deployments, configs, storage, health probes, troubleshooting, timed lab. AI platform developer, cloud-native developer, junior MLOps/DevOps; not essential for first AI job. |
| Phase 8 plus security review | [CompTIA SecAI+ (CY0-001) exam voucher](https://www.globalknowledge.com/en-us/products/comptia/cy0-001) | ~$293 (training partner listing; confirm direct price) | Study official current objectives and expand threat mitigation, AI governance and security operations labs. Provider recommends 3–4 years IT and 2+ years hands-on cybersecurity; Security+ is a good foundation but verify experience/readiness. AI security analyst, AI security engineer, security automation engineer, AI risk specialist. |
| Longer-term after AI RMF work and CISSP/CISM | [ISACA Advanced in AI Security Management (AAISM)](https://www.isaca.org/credentialing/aaism) | $459 member / $599 nonmember, exam only | Active full CISSP or CISM required; merely passing CISSP does not fulfill certification status. Add enterprise risk/governance and exam practice. AI security governance engineer, AI risk manager, security architect (experience-dependent). |
| Longer-term after production GCP experience | [Google Cloud Professional Machine Learning Engineer](https://cloud.google.com/learn/certification/machine-learning-engineer) | $200 | No formal prereq, but recommends 3+ years industry including 1+ year designing/managing GCP solutions. Add GCP production labs. ML engineer, cloud ML engineer, AI platform engineer. |

### Recommended certification sequence for Key
1. Free: Kaggle and HF Agents certificates; Microsoft Applied Skills if assessment available.
2. Phase 4–5: NVIDIA NCA-GENL ($125).
3. Phase 6–7: start with Azure AI-103 ($165) OR AWS MLA-C02 ($150) rather than both, depending on target job stack and actual vendor experience.
4. Phase 8+: CompTIA SecAI+ (budget ~$293) after reviewing objectives and practice results. With Security+ this complements your security specialization.
5. After full CISSP and relevant experience: consider AAISM only if targeting AI risk/security management. Defer Google Professional ML Engineer or CKAD until jobs demand them.

**Core paid exam budget:** NVIDIA + Azure + SecAI+ = ~$583 before tax/retakes. Alternative AWS track = ~$568 at typical standard pricing. Optional AWS AI Practitioner adds $100. These are professional-development costs, not a required investment. Seek employer reimbursement and WGU career resources where eligible; no assumption that reimbursement is approved.
**Exam readiness gate:** Compare every objective to completed work; address weak vendor topics; take 2 independent practice sets, aiming for ≥80% on each as a self-study target, not an official passing score; do a hands-on lab without notes; register only when confident.

## Final portfolio and application milestones
- Week 8: publish the first two data/ML projects with honest metrics; apply to adjacent data/AI automation opportunities if relevant.
- Week 16: publish the vision classifier and offline LLM benchmark; target junior AI developer or applied AI roles.
- Week 24: demonstrate document-grounded RAG and controlled agents; target AI automation specialist, AI solutions developer and junior agent engineer.
- Week 28: show reproducible deployment and monitoring; target junior MLOps, platform and applied AI roles.
- Week 32: publish security assessment with mitigation evidence; target AI security analyst, security automation and secure-agent roles.
- Week 36: present a cohesive AI engineering portfolio; show the Petoi demo or simulator and clearly label scope.

Keep the four strongest projects featured on LinkedIn and your portfolio (MedTech Risk Dashboard, Local Security Assistant, AI Automation Consultant and Secure AI Evaluation Framework). Make each README understandable to a recruiter: problem, audience, demo, results, technical decisions, security and limitations. In interviews explain a failure you diagnosed, why you chose the model, how you measured it and which controls prevent mistakes.

## Resource and pricing references
Public training pages used in the curriculum: Kaggle Learn, Google ML Crash Course, PyTorch Learn the Basics, fast.ai, Hugging Face Learn (LLM/Agents/MCP/Robotics), Qdrant local tutorials, LangChain Academy, Made With ML, MITRE ATLAS, NIST AI RMF and OWASP GenAI. Links are in each phase. Training content is free to access, although optional cloud compute, certificates outside the listed free course requirements, accounts, hardware and hosted inference may incur fees. Skip paid labs or use local substitutes. Certification fees and eligibility are based on linked providers, except SecAI+ which uses a training partner voucher estimate. Recheck all fees, exam versions and enrollment terms at booking.
