# Awesome-AI-Safety-Model-Evaluation

# Awesome AI Safety & Model Evaluation [![Awesome](https://awesome.re)](https://awesome.re)



Top AI Safety Model Evaluation (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source AI safety & model evaluation software, autonomous capability & threat research evaluation harnesses, adversarial red-teaming & vulnerability scanners, runtime LLM guardrails & AI firewalls, model supply-chain security & adversarial robustness toolkits, fairness & interpretability libraries, and commercial SaaS AI safety & evaluation platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [AI Safety, Autonomous Agent & Capability Evaluation Harnesses](#ai-safety-autonomous-agent--capability-evaluation-harnesses)

  - [Adversarial Red-Teaming, Jailbreak & Vulnerability Scanners](#adversarial-red-teaming-jailbreak--vulnerability-scanners)

  - [Runtime LLM Guardrails, Safety Classifiers & AI Firewalls](#runtime-llm-guardrails-safety-classifiers--ai-firewalls)

  - [Model Security, Supply-Chain Scanning & Adversarial Robustness](#model-security-supply-chain-scanning--adversarial-robustness)

  - [Observability, Tracing & Continuous Safety Evaluation](#observability-tracing--continuous-safety-evaluation)

  - [AI Fairness, Alignment, Interpretability & PII Privacy](#ai-fairness-alignment-interpretability--pii-privacy)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### AI Safety, Autonomous Agent & Capability Evaluation Harnesses



* [Inspect AI (UK AISI)](https://aisi.org.uk) - Open-source framework created by the UK AI Safety Institute for evaluating frontier AI models and multi-step tool-using agents across custom sandboxes, autonomy tasks, and safety scorers. ([Source Code](https://github.com))

* [Inspect Hawk (METR)](https://metr.org) - Open-source platform developed by METR for running large-scale autonomous AI agent capability and threat evaluations. ([Source Code](https://github.com))

* [DeepEval](https://confident-ai.com) - Open-source LLM and agent evaluation framework providing Pytest-style unit testing with research-backed metrics for hallucination, toxicity, bias, and tool correctness. ([Source Code](https://github.com))

* [Promptfoo](https://promptfoo.dev) - Open-source CLI and library for evaluating, regression-testing, and red-teaming LLM prompts and agents against OWASP LLM Top 10 and NIST safety benchmarks. ([Source Code](https://github.com))

* [OpenAI Evals](https://github.com) - Open-source framework for evaluating LLMs and LLM systems with an open registry of safety, reasoning, and model-graded evaluation templates.

* [EleutherAI lm-evaluation-harness](https://github.com) - Unified open-source framework to benchmark generative language models across hundreds of academic, reasoning, and safety tasks.

* [Giskard](https://giskard.ai) - Open-source testing and quality assurance framework for AI models and agents, automatically scanning for hallucinations, prompt injections, stereotypes, and robustness issues. ([Source Code](https://github.com))



### Adversarial Red-Teaming, Jailbreak & Vulnerability Scanners



* [Garak (NVIDIA)](https://garak.ai) - Open-source LLM vulnerability scanner and red-teaming probe suite testing models and agents for prompt injection, data leakage, jailbreaks, and toxicity. ([Source Code](https://github.com))

* [PyRIT (Microsoft)](https://github.com) - Python Risk Identification Tool for generative AI, an open-source automation framework for adversarial red-teaming of AI models and multi-turn agents.

* [CyberSecEval (Meta Purple Llama)](https://github.com) - Open-source benchmark suite evaluating LLM and agent cybersecurity risks, insecure code generation, and prompt injection susceptibility.

* [HarmBench](https://harmbench.org) - Standardized open-source evaluation framework for automated red-teaming and robust refusal evaluation across large language models. ([Source Code](https://github.com))

* [JailbreakBench](https://github.io) - Open-source robustness benchmark and artifact repository tracking adversarial jailbreak attacks and defenses on LLMs. ([Source Code](https://github.com))



### Runtime LLM Guardrails, Safety Classifiers & AI Firewalls



* [NeMo Guardrails (NVIDIA)](https://github.com) - Open-source toolkit by NVIDIA for adding programmable topical, safety, fact-checking, and jailbreak guardrails to conversational AI systems.

* [LLM Guard (Protect AI)](https://llm-guard.com) - Comprehensive open-source security toolkit for sanitizing prompts, detecting prompt injections, redacting PII, and preventing data leakage at runtime. ([Source Code](https://github.com))

* [Guardrails AI](https://guardrailsai.com) - Open-source Python framework for validating LLM inputs and outputs against structural, ethical, PII, and hallucination risk policies. ([Source Code](https://github.com))

* [Llama Guard & Prompt Guard (Meta)](https://github.com) - Open-weights safety classification models designed to detect prompt injections, jailbreaks, and unsafe content in human-AI interactions.

* [WildGuard (AllenAI)](https://github.com) - Open-source one-stop moderation tool for detecting malicious user prompts, unsafe model responses, and refusal compliance.



### Model Security, Supply-Chain Scanning & Adversarial Robustness



* [ModelScan (Protect AI)](https://github.com) - Open-source security scanner that detects unsafe serialization attacks and malicious code embedded inside ML model files (Pickle, H5, SavedModel).

* [Adversarial Robustness Toolbox (IBM ART)](https://github.com) - Open-source Python library for defending and evaluating ML models against evasion, poisoning, extraction, and inference attacks.

* [Counterfit (Microsoft)](https://github.com) - Command-line tool and generic automation layer for assessing the security posture of machine learning systems against adversarial attacks.

* [Fickling (Trail of Bits)](https://github.com) - Open-source Python decompiler, static analyzer, and bytecode rewriter for detecting malicious payloads in pickled ML models.



### Observability, Tracing & Continuous Safety Evaluation



* [Arize Phoenix](https://arize.com) - Open-source AI observability and evaluation platform built on OpenTelemetry for tracing multi-step agent trajectories, spans, and running automated safety evals. ([Source Code](https://github.com))

* [Langfuse](https://langfuse.com) - Open-source LLM engineering platform providing nested trace visualization, prompt versioning, user feedback collection, and model-based safety scoring. ([Source Code](https://github.com))

* [Comet Opik](https://comet.com) - Open-source LLM and agent evaluation and tracing platform enabling nested trace inspection, golden datasets, and CI/CD safety gates. ([Source Code](https://github.com))

* [OpenLIT](https://openlit.io) - OpenTelemetry-native AI observability stack capturing LLM traces, token costs, and real-time hallucination/guardrail evaluations. ([Source Code](https://github.com))



### AI Fairness, Alignment, Interpretability & PII Privacy



* [AI Fairness 360 (IBM AIF360)](https://ibm.com) - Comprehensive open-source toolkit by IBM containing 70+ fairness metrics and bias mitigation algorithms for datasets and ML models. ([Source Code](https://github.com))

* [TransformerLens](https://github.com) - Open-source mechanistic interpretability library designed to inspect, intervene on, and reverse-engineer internal activations of GPT-style language models.

* [Microsoft Presidio](https://github.io) - Open-source context-aware PII detection and anonymization SDK for text and images to safeguard sensitive data in AI pipelines. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The global AI safety, model evaluation, and AI security SaaS market is estimated at **$1.6B–$3.3B in 2025**, projected to surpass **$4.0B in 2026** (23%–29% CAGR), driven by enterprise GenAI adoption, agentic workflows, and regulatory mandates like the EU AI Act. The sector is **fragmented at the innovation edge**—with dozens of specialized startups competing on evals, guardrails, and red-teaming—while **moderately consolidating at the platform core** through major M&A by cybersecurity and observability incumbents (e.g., Palo Alto Networks, Dynatrace, Cisco/Splunk).

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Arize AX (Arize AI)](https://arize.com) | Enterprise AI observability and LLM evaluation platform providing automated root-cause analysis, drift detection, and continuous guardrail monitoring. | **$50/mo** (AX Pro: 50K spans/mo, 10 GB ingestion) | **$0/mo** (AX Free: 25,000 trace spans/mo, 1 GB ingestion/mo, 15-day retention) | **$915M** (Acquired by Dynatrace, Aug 2026) |
| [Braintrust](https://braintrust.dev) | End-to-end AI evaluation, prompt playground, and observability platform enabling teams to score model outputs, manage golden datasets, and gate CI/CD deployments. | **$249/mo** (Pro: 5 GB data, 50K scores/mo) | **$0/mo** (Starter: 1 GB trace data/mo, 10,000 scores/mo, 14-day retention) | **$800M** valuation (Series B, Feb 2026) |
| [Protect AI (Guardian & Radar)](https://protectai.com) | End-to-end AI security platform providing model scanning, AI Bill of Materials (AI-BOM), LLM guardrails, and vulnerability management. | **Enterprise NGFW credits** (Prisma AIRS; consumption per billion tokens) | **Enterprise trial** + open-source tools (ModelScan, Rebuff; no standalone SaaS free tier) | **~$700M** (Acquired by Palo Alto Networks, Jul 2025) |
| [Patronus AI](https://patronus.ai) | Automated AI evaluation and security platform offering Lynx hallucination detection models, adversarial red-teaming, and regulatory compliance scoring. | **$10–$20 per 1,000 API calls** (Pay-as-you-go) | **$5 in free starter credits** (Self-serve developer tier) | **~$442M** est. valuation ($70M total funding; 15x YoY growth) |
| [Lakera (Lakera Guard)](https://lakera.ai) | Real-time GenAI security and AI firewall platform protecting enterprise LLM applications against prompt injections, jailbreaks, data leakage, and toxic content. | **Custom Enterprise** (Sales-gated; Community tier is $0) | **$0/mo** (Community: 10,000 requests/mo, 8,000 tokens max prompt) | **~$300M** est. acquisition / **$100M–$250M** valuation (~$5.7M–$7.6M est. ARR) |
| [Galileo](https://rungalileo.io) | AI evaluation and observability platform featuring Luna proprietary evaluation foundation models for real-time hallucination, safety, and agent trajectory scoring. | **$100/mo** (Pro, billed annually; $150/mo monthly) | **$0/mo** (Free: 5,000 traces/mo, unlimited users) | **$100M–$250M** pre-acquisition valuation (Acquired by Cisco/Splunk, May 2026) |
| [METR (Model Evaluation & Threat Research)](https://metr.org) | Nonprofit research and evaluation organization conducting independent frontier AI risk assessments, autonomous capability evaluations, and red-teaming of AI monitoring systems. | **Nonprofit / Research partnerships** (No commercial SaaS tiers) | **Open-source tools & public evals** (e.g., Inspect Hawk; no commercial trial) | **Nonprofit** (Research org; no commercial valuation) |
