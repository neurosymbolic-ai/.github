# Neuro-Symbolic AI (Neurosymbolic AI) — Open Stack, Engines, Ontologies & Executable Reasoning

[![YPipe Neuro-Symbolic AI Platform](https://img.shields.io/badge/Runtime-YPipe_Neuro--Symbolic_AI-C7123A?style=for-the-badge&logo=rocket&logoColor=white)](https://ypipe.com/neuro-symbolic-ai/)
[![Reasoning Hub](https://img.shields.io/badge/Reasoning_Hub-ypipe.com%2Freasoning-0F62FE?style=for-the-badge&logo=bookstack&logoColor=white)](https://ypipe.com/reasoning/)
[![MCP Server](https://img.shields.io/badge/MCP_Server-ypipe.com%2Fmcp-0D9488?style=for-the-badge&logo=plug&logoColor=white)](https://ypipe.com/mcp/)
[![GLiNER INT8 Extractor](https://img.shields.io/badge/HF_Weights-GLiNER_INT8_JSON--LD-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor)
[![Paper arXiv:2612.11826](https://img.shields.io/badge/arXiv-2612.11826-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.11826)

Welcome to **`neurosymbolic-ai`** — the open engineering hub for **Neuro-Symbolic AI** (*neurosymbolic AI* / *neurosymbolische KI* / *neuro-symbolische KI*), **deterministic reasoning**, **neural-to-symbolic grounding**, **ontologies & `SHACL` schemas**, **safe Model Context Protocol (`MCP`) agents**, and **machine-verifiable clinical & enterprise `KnowledgeModules`**.

Pure Large Language Models (LLMs) are statistical next-token predictors, not formal logic engines: scaling to `70B+` parameters does not eliminate cutoff drift, arithmetic hallucinations, skipped policy preconditions, or tool-calling loops. **Neuro-symbolic AI separates neural perception from deterministic CPU logic** — pairing compact neural models (`800M–32B` LLMs & `INT8` ONNX encoders) that turn messy text, PDFs, audio, and images into typed symbols with formal symbolic solvers (`Datalog`, `ASP`, `SMT`, `OWL 2`, `SHACL`, `AGM` belief revision) that verify every rule before an answer or tool call executes.

$$\text{Raw Text / PDFs / Audio / SQL} \;\xrightarrow{\textbf{1. Symbolizers}}\; \text{Typed JSON-LD \& RDF} \;\xrightarrow{\textbf{2. Ontologies \& Schemas}}\; \text{Grounded Facts} \;\xrightarrow{\textbf{3. Symbolic Engines \& Airlocks}}\; \text{Verified Proofs \& Safe Actions}$$

---

## 🗺️ How Our 7 Repositories Fit Together (The Neuro-Symbolic Stack)

Every repository in this organization covers one distinct layer of a production neuro-symbolic system — from raw document grounding all the way to executable clinical studies and local execution in **[YPipe](https://ypipe.com)**:

```mermaid
flowchart LR
    subgraph Input["Unstructured Inputs"]
        RAW["Text · PDFs · Tables<br/>Audio · Images · Live SQL"]
    end

    subgraph Stack["neurosymbolic-ai Open Engineering Stack"]
        SYM["1. symbolizers<br/>27 Grounding Models & INT8 ONNX"]
        ONT["2. ontologies-and-schemas<br/>43 Standards · Wikidata · SHACL"]
        ENG["3. symbolic-ai-engines<br/>57 Solvers · Datalog · SMT · ASP"]
        FRM["4. frameworks-and-architectures<br/>26 Hybrid SDKs & JVM Stacks"]
        SEC["5. mcp-and-agent-security<br/>29 MCP Scanners & Pre-Exec Airlocks"]
        BEN["6. reasoning-datasets-and-benchmarks<br/>30 Suites Where Pure LLMs Break"]
    end

    subgraph Packs["Executable Domain Logic"]
        OMR["7. open-medical-reasoning<br/>Declarative .ypipe Clinical Studies"]
    end

    subgraph Runtime["100% Local & On-Premise Runtime"]
        YP["YPipe 2.0 · ypipe Manifold Engine<br/>800M–32B Local Models + MCP Server"]
    end

    RAW --> SYM --> ONT --> ENG --> FRM --> SEC
    BEN -. "Evaluates & Verifies" .-> ENG
    BEN -. "Evaluates & Verifies" .-> FRM
    ONT --> OMR
    ENG --> OMR
    OMR ==> YP
    SEC ==> YP
```

### Complete Repository Directory

| Layer | Repository | Scope & Machine-Readable Assets | Key Technologies Covered |
| :--- | :--- | :--- | :--- |
| **1. Grounding** | **[`symbolizers`](https://github.com/neurosymbolic-ai/symbolizers)** | **`27` neural-to-symbolic grounding models** + CSV matrix & zero-dependency offset/JSON-LD verification script | `GLiNER`, [`ypipe/gliner-neuro-symbolic-extractor`](https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor) (`22 ms` CPU INT8), `GLiNER2`, `SapBERT`, `ReFinED`, `Docling`, `Outlines` |
| **2. Semantics** | **[`ontologies-and-schemas`](https://github.com/neurosymbolic-ai/ontologies-and-schemas)** | **`43` ontologies, open knowledge graphs & schema frameworks** + **`20` ecosystem leaders** + `JSON-LD`/`SHACL`/`PROV-O` demo | `Wikidata`, `Schema.org JSON-LD`, `SNOMED CT`, `WHO ATC`, `HL7 FHIR`, `EDM FIBO`, `W3C DPV` (`GDPR` & `EU AI Act`), `ISA-95`, `Brick`, `BFO`, `LinkML`, `W3C SHACL` |
| **3. Solvers** | **[`symbolic-ai-engines`](https://github.com/neurosymbolic-ai/symbolic-ai-engines)** | **`57` symbolic & differentiable reasoning engines** across `11` logic families + **`16` production adopters**, Big-O complexity & Python stdlib suite | `Datalog` (`Soufflé`, `Nemo`, `CozoDB`), `Prolog`, `ASP` (`Clingo`), `SAT/SMT` (`Z3`, `cvc5`), `Drools`, `egglog`, `Lean 4`, `OWL 2`, `PDDL`, `PyReason`, `JTMS / AGM` |
| **4. Hybrid SDKs** | **[`frameworks-and-architectures`](https://github.com/neurosymbolic-ai/frameworks-and-architectures)** | **`26` neuro-symbolic frameworks & coupled enterprise JVM/Python stacks** classified by **Henry Kautz Types `1–6`** & LLM-Modulo laws | Enterprise Java/JVM (`YPipe`, `Spring AI`, `LangChain4j`, `Embabel GOAP`, `Drools/DMN`, `Timefold`, `Jena/RDF4J`) & Python (`Scallop`, `DeepProbLog`, `NeurASP`, `LTNtorch`, `SymbolicAI`) |
| **5. Security** | **[`mcp-and-agent-security`](https://github.com/neurosymbolic-ai/mcp-and-agent-security)** | **`29` MCP & AI agent security tools**, sandboxes, read-only `Text-to-SQL` patterns & deterministic pre-execution airlocks | MCP poisoning scanners (`Snyk Agent Scan`, `Cisco`, `ToolHive`), red-teaming (`garak`, `PyRIT`, `Promptfoo`), `Cedar`/`OPA`/`Z3`/`SHACL` airlocks, `OWASP LLM06` controls |
| **6. Evaluation** | **[`reasoning-datasets-and-benchmarks`](https://github.com/neurosymbolic-ai/reasoning-datasets-and-benchmarks)** | **`30` formal verification & reasoning benchmarks** exposing structural failure modes of standalone LLMs + runnable `GSM-Symbolic` demo | `ARC-AGI-1/2`, `BFCL V4`, `FOLIO`, `PrOntoQA`, `ProofWriter`, `GSM-Symbolic`, `MiniF2F` (`Lean 4`), `PlanBench`, `CLUTRR`, `AGM-Bench`, `Open Medical Reasoning` |
| **7. Applied Modules** | **[`open-medical-reasoning`](https://github.com/neurosymbolic-ai/open-medical-reasoning)** | **Executable `CC-BY-4.0` clinical `KnowledgeModules`** symbolized from peer-reviewed medical studies & guidelines ([arXiv:2612.11826](https://arxiv.org/abs/2612.11826)) | Declarative `.knowledgemodule.ypipe`, `.rules.ypipe` & `.triples.ypipe` packs (`apiVersion: ypipe.com/v2`), half-open `[min, max)` lab intervals, exact clinical formulas & `PMID`/`DOI` provenance |

---

## ⚡ Execute Locally in YPipe — The Sovereign Local-First Neuro-Symbolic AI Platform

Research directories explain the theory; **[YPipe](https://ypipe.com)** ([`github.com/iunera/ypipe`](https://github.com/iunera/ypipe)) puts the entire neuro-symbolic stack to work **100% locally and on-premise** on standard Windows, macOS, and Linux hardware — **Made in Germany** by **[iunera](https://www.iunera.com)**.

Inside YPipe, the deterministic **[`ypipe Manifold Engine`](https://ypipe.com/neuro-symbolic-ai/)** governs compact **`800M`–`32B`** local models (`llama.cpp`, `whisper.cpp`, `ONNX Runtime`) alongside bundled **Node.js, Python (`uv`), and Java (`JBang`) MCP runtimes** — beating unconstrained `70B+` cloud models in deterministic scopes without sending a single database row or patient record to an external cloud API.

| Capability | Pure Cloud / Standalone LLM | Local Neuro-Symbolic Execution in [YPipe 2.0](https://ypipe.com) |
| :--- | :--- | :--- |
| **Compact Tool Calling ([BFCL V4 Benchmark](https://ypipe.com/benchmarks/))** | `19.62%` on standalone `0.8B` Qwen 3.5; invent missing parameters or enter tool loops | **`79.17%` on the exact same `0.8B` local model** via Manifold Engine schema pruning, precondition checks & **Safe Abstention** |
| **Neural-to-Symbolic Extraction ([GLiNER INT8](https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor))** | Slow generative JSON decoding (`~8.7 s/doc` on CPU) prone to substring mutation | **`22.0 ms/doc` on CPU (`398×` faster)** single-pass `INT8` ONNX `Schema.org JSON-LD` & relation extraction (`0%` substring mutation, Python & pure Java 17+) |
| **Clinical & Policy Rules ([Open Medical Reasoning](https://github.com/neurosymbolic-ai/open-medical-reasoning))** | Probabilistic prose cutoffs; silent arithmetic and unit-conversion errors | Stratified symbolic rules, half-open `[min, max)` intervals, `WHO ATC` / `RDF` ontology joins & verbatim `DOI`/`PMID` traces |
| **MCP Data Sovereignty ([Local MCP Platform](https://ypipe.com/local-mcp-platform/))** | Local MCP query rows travel back to cloud LLMs & 7-year safety classifiers | **Zero cloud egress** — bundled offline MCP **Couplings**, zero-ETL SQL **KnowledgePipes** RAG & multi-modal **SmartPipes** workflows for **GDPR** & **EU AI Act** compliance |

### 🚀 Run Any KnowledgeModule or Connect Your AI Agent in Seconds

1. **Desktop & JBang Quickstart (Free Community Edition):**
   Download native installers for **macOS, Windows, and Linux** at **[ypipe.com/download](https://ypipe.com/download)** ([GitHub Releases](https://github.com/iunera/ypipe/releases)), or launch instantly via JBang:
   ```bash
   jbang --fresh ypipe@iunera/ypipe
   ```
2. **Browse & Launch Studies in 1 Click:**
   Explore verified neuro-symbolic studies on the **[YPipe Reasoning Hub (`ypipe.com/reasoning`)](https://ypipe.com/reasoning/)** and open any `.knowledgemodule.ypipe` pack directly in your local YPipe client.
3. **Connect Claude, ChatGPT, Cursor, Windsurf & VS Code via MCP ([`ypipe.com/mcp`](https://ypipe.com/mcp/)):**
   - **Zero-Install Discovery (`https://ypipe.com/mcp`):** Inspect published KnowledgeModules, required lab parameters, `[min, max)` thresholds, and `DOI`/`PMID` provenance via `ypipe_inspect_module`.
   - **100% Local Deterministic Evaluation (`http://127.0.0.1:12000/mcp`):** Point your MCP client to your local YPipe instance to run `ypipe_evaluate` completely offline with zero data egress.

---

## 🛠️ Free Open-Weights Models, Interactive Tools & Documentation Hubs

### Open Weights, Schemas & Interactive Browser Utilities
- 🤗 **[`ypipe/gliner-neuro-symbolic-extractor` (Apache-2.0)](https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor)** — Open-weights `INT8` ONNX entity, relation & `Schema.org JSON-LD` symbolizer for Python & Java 17+ ([Live Hugging Face Space](https://huggingface.co/spaces/ypipe/gliner-neuro-symbolic-space) · [Zero-Install Browser Extractor](https://ypipe.com/tools/json-ld-extractor/)).
- 📐 **[Declarative `ypipe.com/v2` KnowledgeModule JSON Schemas](https://ypipe.com/schema/knowledgemodule/knowledgemodule.schema.json)** — Public formal schemas for `.knowledgemodule.ypipe`, [`rules.schema.json`](https://ypipe.com/schema/knowledgemodule/rules.schema.json), and [`triples.schema.json`](https://ypipe.com/schema/knowledgemodule/triples.schema.json).
- 🛡️ **[AI Agent, MCP & EU AI Act Readiness Scorecard](https://ypipe.com/scorecard/)** ([Deutsch: Risiko-Scorecard](https://ypipe.com/de/scorecard/)) — Free 60-second, 100% browser-local self-assessment for CISOs, IT architects, and Data Protection Officers.

### Deep-Dive Architecture Hubs, Benchmarks & Research (EN / DE)
- 🌐 **English Hubs:** [YPipe Sovereign Local AI Platform](https://ypipe.com/) · [Neuro-Symbolic AI Architecture (`ypipe Manifold Engine`)](https://ypipe.com/neuro-symbolic-ai/) · [Local MCP Platform & Couplings](https://ypipe.com/local-mcp-platform/) · [Reproducible BFCL V4 & INT8 ONNX Benchmarks](https://ypipe.com/benchmarks/) · [YPipe Reasoning Hub](https://ypipe.com/reasoning/) · [`llms-full.txt` Technical Spec](https://ypipe.com/llms-full.txt)
- 🇩🇪 **Deutsche Hubs (Neurosymbolische KI / Neuro-symbolische KI):** [YPipe Übersicht (DSGVO & EU AI Act)](https://ypipe.com/de/) · [Lokale neurosymbolische KI (neuro-symbolische KI) Plattform](https://ypipe.com/de/neurosymbolische-ki/) · [Lokale MCP-Plattform ohne Cloud-Datenabfluss](https://ypipe.com/de/lokale-mcp-plattform/) · [Neurosymbolische KI Benchmarks](https://ypipe.com/de/benchmarks/)
- 📄 **Papers & Engineering Studies:** [Frey, *arXiv:2612.11826*](https://arxiv.org/abs/2612.11826) · [What Is Neuro-Symbolic AI?](https://www.iunera.com/kraken/machine-learning-ai/what-is-neuro-symbolic-ai/) · [GLiNER INT8 ONNX Java/Python Benchmark](https://www.iunera.com/kraken/machine-learning-ai/gliner-neuro-symbolic-extractor-int8-onnx-schema-org-json-ld-java-python/) · [Neuro-Symbolic BFCL V4 Study](https://www.iunera.com/kraken/machine-learning-ai/what-a-neuro-symbolic-bfcl-ai-test-revealed-about-the-anthropic-ipo/) · [The Hidden Data Leakage Risk of MCP Servers](https://www.iunera.com/kraken/machine-learning-ai/the-hidden-data-leakage-risk-of-mcp-servers/)
- 🎥 **Video Playlists:** [Neuro-Symbolic AI Engineering Series (YouTube)](https://www.youtube.com/playlist?list=PLHdQ8AW-42P8) · [YPipe Platform & On-Premise Scenarios (YouTube)](https://www.youtube.com/playlist?list=PLIB7VtTuXX3Y)
- 🌍 **Companion Open-Data Organization:** [`world-ai-observatory`](https://github.com/world-ai-observatory) — [`sovereign-and-onprem-ai`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai) · [`cpu-and-npu-edge-ai`](https://github.com/world-ai-observatory/cpu-and-npu-edge-ai) · [`global-ai-nations-scorecard`](https://github.com/world-ai-observatory/global-ai-nations-scorecard)

---

## 🤝 Contributing & Governance

Maintained by **[iunera GmbH & Co. KG](https://www.iunera.com)** (Walldorf, Germany) together with the open neuro-symbolic research community.

- **Pull Requests & Issues Welcome:** Every directory repository includes machine-readable CSV catalogs (`data/`), runnable zero-dependency Python verification scripts (`examples/`), and a `CONTRIBUTING.md`. New open-source engines, symbolizers, ontologies, benchmarks, and factual updates are warmly invited.
- **Notice on Clinical Scenarios:** *YPipe is not a certified EU MDR medical device, and the modules in [`open-medical-reasoning`](https://github.com/neurosymbolic-ai/open-medical-reasoning) are provided `"AS IS"` for reproducible research, education, and architectural demonstration — never for autonomous clinical diagnosis or treatment.*
