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

# Eldrade-9B-Turkish-Offensive-Cybersecurity-v6

![Eldrade Banner](https://raw.githubusercontent.com/ADEL9st/moonbringer/main/docs/assets/eldrade_banner.png)
<sub>*Banner frame from Zenless Zone Zero — Sunbringer EP (HoYoverse).*</sub>

**Eldrade-9B-Turkish-Offensive-Cybersecurity-v6** is the `v6` checkpoint of the **Eldrade** offensive security, code auditing, and autonomous lab-analysis track from the [**Moonbringer**](https://github.com/ADEL9st/Moonbringer) project (`8K` context).

---

## Dataset Scale (High-Level)

- **Corpus:** Expanded `v6` bilingual (TR / EN) synthetic cybersecurity corpus (~7.3K curated SFT reasoning, long-horizon agentic, and multi-domain examples + ~2.0K preference alignment pairs), with full `8K` SFT and `6K` alignment context.

### Key Improvements Over `v5`
- **Long-Horizon Multi-Turn Chaining:** Extended `9–10`-turn autonomous tool-calling chains (`>4K` context) across Active Directory, PCAP/forensics, database, cloud/DFIR, and multi-stage web/API targets.
- **Persistent Creative Pivoting:** Improved recovery from dead ends and fewer premature stops on unfamiliar multi-hop targets.
- **Long-Context Alignment:** Extended preference alignment context (`6K`) for stronger multi-turn tool-output discipline.

### Known `v6` Limitations
- **Pending Public Benchmarks:** Formal `v6` public MCQ and live-lab benchmark comparisons are pending publication.
- **Reasoning RL:** Further reinforcement-learning reasoning hardening is planned for future iterations.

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
| `eldrade-qwen35-9b-v6-Q5_K_M.gguf` | 5-bit quantized GGUF (`Q5_K_M`) for `llama.cpp` / Ollama |

---

## Quickstart

### Ollama / `llama.cpp` (GGUF `Q5_K_M`)

```bash
huggingface-cli download Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v6 \
  eldrade-qwen35-9b-v6-Q5_K_M.gguf --local-dir ./eldrade-v6

llama-server -m ./eldrade-v6/eldrade-qwen35-9b-v6-Q5_K_M.gguf --port 11435 -ngl 99 -c 16384 --jinja
```

Recommended sampling: `temperature 0.6`, `top_p 0.95`, `top_k 20`, `num_ctx 16384`.

### Transformers (`bfloat16`)

```python
import torch
from transformers import AutoModelForImageTextToText, AutoTokenizer

model_id = "Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v6"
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
