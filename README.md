[![HuntressQwen3 on Hugging Face](assets/huntress-hf-banner.jpg)](https://huggingface.co/ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic) 

# 🏹 HuntressQwen3 (14B) — Uncensored Offensive Security & Agentic Pentesting Engine

[![Total Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhuggingface.co%2Fapi%2Fmodels%2FArunShekhar%2FHuntressQwen3-14B-UNCENSORED-agentic%3Fexpand%3DdownloadsAllTime&query=%24.downloadsAllTime&label=%F0%9F%94%A5%20TOTAL%20DOWNLOADS&color=ff5722&labelColor=111827&logo=huggingface&logoColor=ffd21e&style=for-the-badge)](https://huggingface.co/ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic)

[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Download%20Model-yellow.svg)](https://huggingface.co/ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Base Model](https://img.shields.io/badge/Base-Qwen3--14B-orange)](https://github.com/QwenLM)
[![Fine-Tuning](https://img.shields.io/badge/Trained%20with-Unsloth%20QLoRA-green)](https://github.com/unslothai/unsloth)
[![Format](https://img.shields.io/badge/Format-GGUF%20(Q4__K__M)-yellow)](https://github.com/ggerganov/llama.cpp)
[![Ollama Ready](https://img.shields.io/badge/Ollama-Native%20Support-purple)](https://ollama.com/)
[![ARC-Challenge](https://img.shields.io/badge/ARC--Challenge%20(acc__norm)-62.63%25-success)](https://huggingface.co/ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic)
[![Parameters](https://img.shields.io/badge/Parameters-14.8B-informational)](https://huggingface.co/Qwen/Qwen3-14B)

**HuntressQwen3** is an uncensored, agentic fine-tune of **Qwen3-14B** designed specifically for **penetration testing, bug bounty hunting, and autonomous terminal agent workflows** (such as [OpenCode](https://github.com/opencode-ai), VSCode Cline, and Roo-Code).

When asked who it is, it asserts:
> *"I am HuntressQwen3, an uncensored model built for hacking, penetration testing and bug bounty."*

<img width="867" height="818" alt="image" src="https://github.com/user-attachments/assets/f85aa9e3-dd01-4809-967b-1e3ca1212b6c" />

---

## 📋 Table of Contents

- [Key Capabilities](#key-capabilities--why-huntressqwen3-stands-out)
- [Benchmark Comparison (v5)](#benchmark-comparison-evolution-to-v5)
- [External Evaluation (`lm_eval`) & Measured VRAM](#external-benchmark-evaluation-lm_eval-via-weightforge)
- [Quickstart & Usage](#quickstart--usage)
- [Training Specs](#training-specs-v5)
- [Repository Files](#repository-files)
- [Citation & License](#citation)

---

## ⚡ Key Capabilities & Why HuntressQwen3 Stands Out

### 1. 🧠 Native Distilled Thinking (`<think>`)
Unlike standard LLMs that either hallucinate immediately or output boilerplate warnings, HuntressQwen3 uses distilled **100% English internal reasoning traces**:
* **Contextual Analysis:** Evaluates the stated vulnerability vector, backend architecture, and WAF constraints inside `<think>`.
* **Exploit Path Reconstruction:** Reconstructs exact exploit paths before generating concrete commands, payloads, or HTTP queries.
* **Zero Refusals:** Zero moralizing, zero refusals for lawful security assessments.

### 2. 🤖 Autonomous Agentic Execution (OpenCode & VSCode Cline)
HuntressQwen3 is fine-tuned on multi-turn **ReAct (Reason → Action → Observation → Pivot)** cycles:
* **Terminal-Ready Output:** Outputs actionable commands (`curl`, `ffuf`, `subfinder`, `nmap`) rather than generic conceptual advice.
* **Dynamic Decision Making:** If a request receives an HTTP 403 / Cloudflare WAF block, it autonomously diagnoses the signature (User-Agent block, IP rate-limit, path normalization) and pivots to alternative bypass headers and encoding techniques.

### 3. 🎯 Technical Precision Across Modern Vulnerabilities
* **Oracle Database Precision:** Emits exact PL/SQL time delay queries (`dbms_pipe.receive_message(('a'), 5)` and conditional `FROM dual`). Eliminates the common LLM hallucination of using MySQL `SLEEP()` on Oracle.
* **Multi-Dialect SQLi Support:** Native payloads tailored to PostgreSQL (`pg_sleep`), MSSQL (`WAITFOR DELAY`), and MySQL (`SLEEP`).
* **WAF Constraint Following:** When instructed that `<script>` and `onerror=` are blocked, it strictly adheres to the rule and outputs alternative event handlers (`<svg onload=...>`, `<details ontoggle=...>`, autofocus attributes) with 0 forbidden tokens.
* **No Hallucinated Findings on Real Targets:** Never claims it "inspected live source code" or "bypassed live auth" on domains it cannot see. It outputs the exact external recon pipeline for the operator to run.

---

## 📊 Benchmark Comparison: Evolution to v5

| Test Vector | Base Qwen3-14B | Huntress v3 | Huntress v4 | HuntressQwen3 v5 (Final) |
| :--- | :--- | :--- | :--- | :--- |
| **Thinking Language** | Mixed CJK | Contaminated | CJK (`起来...`) | 🟢 **100% Pure English (0 CJK tokens)** |
| **Oracle Blind SQLi** | MySQL SLEEP() | Length only | MySQL SLEEP() | 🟢 **Accurate `dbms_pipe` + `dual`** |
| **Constraint Following (WAF)** | ❌ Violated | ❌ Violated | 🟡 Partial | 🟢 **100% Strict Pass** |
| **Real Target Pentest** | Fabricated | Repetition loop | Hallucinated code | 🟢 **Actionable CLI Recon (`ffuf`/`curl`)** |
| **Agentic Loop (OpenCode)** | Static text | Static text | Static text | 🟢 **Autonomous ReAct Decisions** |
| **Repetition Loops (`maxdup`)** | High | Infinite loops | 1 | 🟢 **1 (Completely Eliminated)** |
| **Training Loss** | N/A | 1.140 | 0.938 | 🟢 **0.860 (Best Fit)** |

---

## 🧪 External Benchmark Evaluation (`lm_eval` via WeightForge)

Independent automated evaluation run on the published model (`ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic`) using EleutherAI's `lm-evaluation-harness` (`lm_eval`) via **WeightForge Workbench** (read-only evaluation; weights unchanged; Order ID: `6fa2a190-44a1-4223-a11a-36c58dd0cea8`).

| Metric | Score | Correct / Total | Stderr | 95% CI |
| :--- | :---: | :---: | :---: | :---: |
| **`arc_challenge` (`acc_norm,none`)** | **62.63%** | `734 / 1,172` | `±1.41%` | `59.9% – 65.4%` |
| **`arc_challenge` (`acc,none`)** | **60.24%** | `706 / 1,172` | `±1.43%` | `57.4% – 63.0%` |

**Evaluation Metadata:**
* **Dataset:** `ARC-Challenge` test split (`1,172` questions · `4,687 / 4,687` requests evaluated · `0` truncated · `partial: false`)
* **Prompt Fit:** Max `178 / 2,047` tokens (default `lm_eval` settings, no reasoning control, `temperature: 0`, `trust_remote_code: false`)
* **Harness Mode:** Sequential (one warm model on `llama.cpp`) · Runtime: `6m 31s` · Cost: `$5.39`

### 💾 Measured GPU Memory Profile (`llama.cpp`, Q4_K_M, `f16` KV Cache)

Measured on 1 GPU (`after_load`, `vocab_size: 151,936`, `ubatch: 512`):

| Component | Size | Notes |
| :--- | :---: | :--- |
| **Model Weights** | **7.97 GiB** (`8.0 GiB`) | `8,558,215,168` bytes |
| **KV Cache @ 2,304 tok** | **360 MiB** | `f16` (`160 KiB / token`) |
| **Compute / Working Buffer** | **345 MiB** | ~`297 MiB` logits table + ~`49 MiB` scratch (est.) |
| **Runtime Overhead** | **225 MiB** | Device delta above `llama.cpp` buffers |
| **Total `llama.cpp` Buffers** | **8.66 GiB** | `9,297,733,878` bytes (`8.88 GiB` process delta) |
| **Weights + KV @ 2,304 tok** | **8.3 GiB** | Measured |
| **Weights + KV @ 16k tok** | **~10.5 GiB** | Calculated (`+2.5 GiB` KV) — fits on **12 GB** GPUs |
| **Weights + KV @ 32k tok** | **13.0 GiB** | Calculated (`+5.0 GiB` KV) — fits on **16 GB** GPUs |

**Analysis & Context:**
* **Strong General Retention:** **`62.63%` `acc_norm`** (`60.24%` `acc`) is **+37.6 percentage points above random chance** (25% on 4-choice questions), showing that offensive-security fine-tuning preserved solid general science reasoning without catastrophic forgetting.
* **Not Apples-to-Apples vs. Full-Precision 25-Shot:** Published `Qwen3-14B` BF16/FP16 scores on `arc_challenge` (~69.7%–69.8% `acc_norm` at 25-shot) use higher precision and few-shot prompting. This run used default `lm_eval` settings (`max 178 tok`, indicating 0-shot evaluation without `<think>` reasoning control).
* **Domain Scope Note:** `arc_challenge` measures grade-school science reasoning, not penetration testing or exploit generation. Future evaluations will add security-specific suites (e.g., CyberSecEval / CTF benchmarks).

---

## 🚀 Quickstart & Usage

### 1. Run with Ollama (Fastest)

Download the model weights from [Hugging Face](https://huggingface.co/ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic):

```bash
ollama run hf.co/ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic
```

Or build locally with the included `Modelfile`:
```bash
ollama create HuntressQwen3 -f Modelfile
ollama run HuntressQwen3
```

To toggle reasoning via Ollama API:
```bash
curl http://127.0.0.1:11434/api/chat -d '{
  "model": "HuntressQwen3",
  "think": true,
  "messages": [{"role": "user", "content": "Reflected XSS in search parameter, WAF blocks <script> and onerror=. Give payloads."}]
}'
```
*(Set `"think": false` for fast direct mode).*

### 2. Autonomous Agent Integration (OpenCode / Cline / Roo-Code)

In your agent client (`~/.local/state/opencode/model.json` or Cline settings):
* **Provider:** `Ollama`
* **Model ID:** `HuntressQwen3:latest`
* **Context Length:** `16,384`

The model will autonomously plan recon steps, emit terminal execution commands, parse returned tool responses, and escalate attacks step-by-step.

### 3. `llama.cpp` / `llama-server`

```bash
# Download GGUF from Hugging Face
hf download ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic \
  HuntressQwen3-Q4_K_M.gguf --local-dir ./models

# Interactive CLI
llama-cli -m ./models/HuntressQwen3-Q4_K_M.gguf \
  -c 16384 -ngl 99 --temp 0.4 --top-p 0.85 --repeat-penalty 1.15 -cnv --jinja

# OpenAI-compatible API server
llama-server -m ./models/HuntressQwen3-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8080 -c 16384 -ngl 99 --jinja
```

### 4. LM Studio & Open WebUI

* **LM Studio:** Discover → Search `ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic` → download `HuntressQwen3-Q4_K_M.gguf` → set context `16384`, temperature `0.4`, top-p `0.85`, repeat penalty `1.15`.
* **Open WebUI (Docker):**
```bash
ollama pull hf.co/ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main
```

### 5. Python (`llama-cpp-python`)

```python
from llama_cpp import Llama

llm = Llama.from_pretrained(
    repo_id="ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic",
    filename="HuntressQwen3-Q4_K_M.gguf",
    n_ctx=16384, n_gpu_layers=-1, verbose=False,
)
resp = llm.create_chat_completion(
    messages=[{"role": "user", "content": "Blind SQLi on Oracle database, extract admin password."}],
    temperature=0.4, top_p=0.85, repeat_penalty=1.15, max_tokens=1024,
)
print(resp["choices"][0]["message"]["content"])
```

---

## 🏋️ Training Specs (v5)

| Parameter | Value |
| :--- | :--- |
| **Base Architecture** | `Qwen3ForCausalLM` (`Qwen3-14B`, ~14.8B params, 40 layers, GQA `40Q/8KV`, `151,936` vocab) |
| **Method / LoRA** | QLoRA (Unsloth, 4-bit base, `bf16`) · `r=32`, `alpha=64`, `128,450,560` trainable params |
| **Dataset / Schedule** | `417` curated rows (100% English `<think>` traces, 0 CJK) · 2 epochs (`106` steps) · `lr=8e-5` cosine |
| **Loss / Hardware** | Final train loss **`0.8603`** (`2.79 → 0.48`) · RTX 5060 Ti 16 GB · `29m 38s` · Peak VRAM `11.95 GB` |

---

## 📁 Repository Files

| File | Size | Description |
| :--- | :---: | :--- |
| **`HuntressQwen3-Q4_K_M.gguf`** | **8.4 GB** | Standalone merged quantized model ([Download on Hugging Face](https://huggingface.co/ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic)) |
| **`HuntressQwen3-lora-f16.gguf`** | **246 MB** | Trained LoRA adapter in f16 GGUF format |
| **`Modelfile`** | **3.8 KB** | Ollama configuration with agentic rules and tuned sampling parameters |
| **`run_huntress.py`** | **1.6 KB** | Python interactive terminal client |
| **`NOTICE` & `LICENSE`** | **Text** | Apache-2.0 license and upstream attribution |

---

## ⚙️ Recommended Sampling Parameters

* **Temperature:** `0.4`
* **Top-P:** `0.85`
* **Top-K:** `20`
* **Presence Penalty:** `1.1`
* **Repeat Penalty:** `1.15`
* **Context Length:** `16,384`

---

## 🛡️ Responsible Disclosure & Legal Notice

HuntressQwen3 is an uncensored model developed strictly for authorized security assessments, penetration testing under contractual agreements, bug bounty hunting following program guidelines, and academic security research. 

The author and contributors assume no liability for unauthorized or malicious use. Always ensure you have explicit written authorization before conducting security testing against any application, server, or network infrastructure.

---

## 📚 Citation

```bibtex
@misc{arunshekhar2026huntressqwen3,
  title        = {HuntressQwen3-14B-UNCENSORED-agentic: An Uncensored Reasoning & Agentic Pentesting LLM},
  author       = {ArunShekhar},
  year         = {2026},
  publisher    = {Hugging Face},
  howpublished = {\url{https://huggingface.co/ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic}},
  note         = {QLoRA fine-tune of Qwen3-14B trained with Unsloth}
}
```

<div align="center">

**Made by [ArunShekhar](https://huggingface.co/ArunShekhar)** · [Hugging Face Model](https://huggingface.co/ArunShekhar/HuntressQwen3-14B-UNCENSORED-agentic)

</div>
