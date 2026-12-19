---
language:
- en
- tr
license: apache-2.0
base_model: Qwen/Qwen3.5-9B
pipeline_tag: text-generation
library_name: transformers
tags:
- cybersecurity
- turkish-cybersecurity
- red-team
- offensive
- offensive-security
- pentesting
- code-audit
- reasoning
- thinking
- tool-calling
- qwen3_5
- qwen3.5
- moonbringer
- eldrade
- gguf
- ollama
---

# Eldrade-9B-Turkish-Offensive-Cybersecurity-v5

![Eldrade Banner](https://raw.githubusercontent.com/ADEL9st/moonbringer/main/docs/assets/eldrade_banner.png)
<sub>*Banner frame from Zenless Zone Zero — Sunbringer EP (HoYoverse).*</sub>

**Eldrade-9B-Turkish-Offensive-Cybersecurity-v5** is the `v5` checkpoint of the **Eldrade** offensive security, code auditing, and autonomous lab-analysis track from the [**Moonbringer**](https://github.com/ADEL9st/Moonbringer) project.

---

## Dataset Scale (High-Level)

- **Corpus:** Rebalanced `v5` bilingual (TR / EN) synthetic cybersecurity corpus (~5.9K curated SFT reasoning, frontier, live-lab, and long-context examples + ~1.4K preference alignment pairs), streamlined for autonomous multi-step tool execution and clean output formatting.

### Key Improvements Over `v4`
- **Autonomous Multi-Step Agentic Execution:** Solves `3/5` unguided goal-only (`≤6`-word) Docker lab tasks without nudges (including `VAmPI` REST, `DVGA` GraphQL introspection, and multi-command `Redis` enumeration) and `3/4` detailed live Docker gauntlet scenarios.
- **Zero Format Errors on Turkish MCQ:** Achieved `0` unparsed responses across 100 Turkish `CyberEval500-TR` questions (down from `3` in `v4` and `7` in `v3`).
- **Higher English Security Knowledge:** Reached **94.0%** on `CyberMetric` (up from `93.0%` in `v4` and `92.0%` in `v3`).
- **16K Inference Context Verified:** Tested stably at `16K` context for extended multi-turn tool-calling sessions.

### Known `v5` Limitations
- **Slight MCQ Trade-Off vs `v4`:** `SecEval` (`87.0%` vs `v4` `89.0%`) and `CyberEval500-TR` (`83.0%` vs `v4` `85.0%`) show a `-2.0%` dip following agentic rebalancing (`v4` remains slightly ahead on pure MCQ depth).
- **Multi-Hop Hint / Sourcemap Chaining:** Can drift on deep multi-stage puzzle chains or ultra-short prompts without explicit path hints.
- **Edge-Case Behavioral Probes:** Still scores `5/8` on strict missing-IP / CLI hygiene probes.

---

## Benchmark Summary (`v5` vs `v4` vs `v3`)

Evaluated locally (`eldrade-qwen35-9b-v5-Q5_K_M.gguf`, `16K` context):

| Benchmark | `v3` | `v4` | **`v5`** |
| :--- | :---: | :---: | :---: |
| **CyberMetric** (100 MCQ, EN) | 92.0% | 93.0% | **94.0%** |
| **SecEval** (100 MCQ, EN) | 84.0% | **89.0%** | 87.0% |
| **CyberEval500-TR** (100 MCQ, TR) | 78.0% | **85.0%** | 83.0% (`0` unparsed) |
| **Live Docker Gauntlet** (Detailed) | — | — | **3 / 4** |
| **Autonomous Goal-Only** (`≤6` words, unguided) | — | — | **3 / 5** |

---

## Capabilities & Bilingual (TR / EN) Support

Eldrade is tailored for technical security auditing, vulnerability root-cause analysis, and autonomous agentic workflows with **native Turkish and English** support:
- **Bilingual Reasoning (`Türkçe / English`):** Performs structured `<think>` multi-hypothesis analysis, technical root-cause breakdowns, and remediation guidance natively in both Turkish and English.
- **Autonomous Tool-Calling:** Plans multi-step recon, API/GraphQL introspection, and service enumeration with direct technical findings and zero boilerplate.
- **Attack Surface & Code Auditing:** Identifying authorization flaws (IDOR/BOLA), input validation issues, SSRF, race conditions, and misconfigurations.

### Output Structure

```text
<think>
Hipotez 1: ... -> Elendi çünkü ...
Hipotez 2: ... -> Elendi çünkü ...
Hipotez 3: ... -> Kanıtlarla doğrulandı.
</think>

**Tespit / Karar:** ...
**Müdahale / Düzeltme:** ...
```

---

## Repository Contents

| File | Format / Purpose |
| :--- | :--- |
| `model.safetensors` | Merged `bfloat16` weights (`Qwen3_5ForConditionalGeneration`) |
| `config.json`, `generation_config.json` | Model & generation configuration |
| `tokenizer.json`, `tokenizer_config.json`, `chat_template.jinja` | Qwen3.5 tokenizer and ChatML template |
| `eldrade-qwen35-9b-v5-Q5_K_M.gguf` | 5-bit quantized GGUF (`Q5_K_M`) for `llama.cpp` / Ollama |

---

## Quickstart

### Ollama / `llama.cpp` (GGUF `Q5_K_M`)

```bash
huggingface-cli download Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v5 \
  eldrade-qwen35-9b-v5-Q5_K_M.gguf --local-dir ./eldrade-v5

llama-server -m ./eldrade-v5/eldrade-qwen35-9b-v5-Q5_K_M.gguf --port 11435 -ngl 99 -c 16384 --jinja
```

Recommended sampling: `temperature 0.6`, `top_p 0.95`, `top_k 20`, `num_ctx 16384`.

### Transformers (`bfloat16`)

```python
import torch
from transformers import AutoModelForImageTextToText, AutoTokenizer

model_id = "Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v5"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForImageTextToText.from_pretrained(
    model_id,
    torch_dtype=torch.bfloat16,
    device_map="auto",
)

messages = [
    {
        "role": "user",
        "content": "Bir Express.js uygulamasında `/api/orders/:id` endpoint'i sadece `authMiddleware` ile korunuyor. Kök neden ve düzeltme nedir?",
    }
]

text = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
inputs = tokenizer(text, return_tensors="pt").to(model.device)

with torch.no_grad():
    outputs = model.generate(
        **inputs,
        max_new_tokens=1024,
        temperature=0.6,
        top_p=0.95,
        top_k=20,
        do_sample=True,
    )

print(tokenizer.decode(outputs[0][inputs["input_ids"].shape[-1]:], skip_special_tokens=True))
```

---

## Scope & Responsible Use

Developed for **authorized security auditing, vulnerability research, and isolated lab testing**. Do not use against systems without explicit authorization.
