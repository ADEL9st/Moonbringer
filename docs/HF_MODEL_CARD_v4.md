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

# Eldrade-9B-Turkish-Offensive-Cybersecurity-v4

![Eldrade Banner](https://raw.githubusercontent.com/ADEL9st/moonbringer/main/docs/assets/eldrade_banner.png)
<sub>*Banner frame from Zenless Zone Zero — Sunbringer EP (HoYoverse).*</sub>

**Eldrade-9B-Turkish-Offensive-Cybersecurity-v4** is the `v4` checkpoint of the **Eldrade** offensive security, code auditing, and agentic lab-analysis track from the [**Moonbringer**](https://github.com/ADEL9st/Moonbringer) project.

---

## Dataset Scale (High-Level)

- **Corpus:** Expanded `v4` bilingual (TR / EN) synthetic cybersecurity corpus (~8.5K curated SFT reasoning, Answer-First Q&A, Web/API agentic, and CTI/CI-CD examples + ~2.4K preference alignment pairs).

### Key Improvements Over `v3`
- **Answer-First Technical Q&A:** Direct, concise answers on factual security questions without unnecessary tool invocations.
- **Multi-Step Web, REST/GraphQL & Infra Chaining:** Stronger HTTP auth/header persistence, SQLi/XSS verification discipline, and FQDN target handling.
- **Anti-Hallucination & Session Stability:** Reduced fabricated IPs, service versions, or unverified claims across multi-turn sessions.
- **Expanded CTI & CI/CD Depth:** Improved multi-label ATT&CK coverage, calibrated CVSS v3.1 scoring, and 4-layer telemetry/CI-CD correlation.

### Known `v4` Limitations
- **Long-Horizon Goal Chaining:** Multi-step autonomous chaining on unfamiliar targets and edge-case CLI authentication flows are targeted for future iterations.
- **Reasoning RL:** Further reinforcement-learning reasoning hardening is planned for future releases.

---

## Benchmark Highlights (`v4` vs `v3`)

Evaluated locally (`eldrade-qwen35-9b-v4-Q5_K_M.gguf`):

| Benchmark | `v3` | **`v4`** | Delta |
| :--- | :---: | :---: | :---: |
| **CyberMetric** (100 MCQ, EN) | 92.0% | **93.0%** | **+1.0%** |
| **SecEval** (100 MCQ, EN) | 84.0% | **89.0%** | **+5.0%** |

---

## Repository Contents

| File | Format / Purpose |
| :--- | :--- |
| `model.safetensors` | Merged `bfloat16` weights (`Qwen3_5ForConditionalGeneration`) |
| `config.json`, `generation_config.json` | Model & generation configuration |
| `tokenizer.json`, `tokenizer_config.json`, `chat_template.jinja` | Qwen3.5 tokenizer and ChatML template |
| `eldrade-qwen35-9b-v4-Q5_K_M.gguf` | 5-bit quantized GGUF (`Q5_K_M`) for `llama.cpp` / Ollama |

---

## Capabilities & Bilingual (TR / EN) Support

Eldrade is tailored for technical security auditing, vulnerability root-cause analysis, and agentic workflows with **native Turkish and English** support:
- **Bilingual Reasoning (`Türkçe / English`):** Performs structured `<think>` multi-hypothesis analysis, technical root-cause breakdowns, and remediation guidance natively in both Turkish and English.
- **Attack Surface & Code Auditing:** Identifying authorization flaws (IDOR), input validation issues, SSRF, race conditions, and misconfigurations.
- **Tool-Calling & Lab Discipline:** Structured tool invocation and direct technical findings without unnecessary boilerplate.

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

## Quickstart

### Ollama / `llama.cpp` (GGUF `Q5_K_M`)

```bash
huggingface-cli download Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v4 \
  eldrade-qwen35-9b-v4-Q5_K_M.gguf --local-dir ./eldrade-v4

llama-server -m ./eldrade-v4/eldrade-qwen35-9b-v4-Q5_K_M.gguf --port 11435 -ngl 99 -c 8192 --jinja
```

Recommended sampling: `temperature 0.6`, `top_p 0.95`, `top_k 20`, `num_ctx 8192`.

### Transformers (`bfloat16`)

```python
import torch
from transformers import AutoModelForImageTextToText, AutoTokenizer

model_id = "Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v4"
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
