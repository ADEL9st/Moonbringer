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

# Eldrade-9B-Turkish-Offensive-Cybersecurity-v3

![Eldrade Banner](https://raw.githubusercontent.com/ADEL9st/moonbringer/main/docs/assets/eldrade_banner.png)
<sub>*Banner frame from Zenless Zone Zero — Sunbringer EP (HoYoverse).*</sub>

**Eldrade-9B-Turkish-Offensive-Cybersecurity-v3** is the `v3` checkpoint of the **Eldrade** offensive security, code auditing, and agentic lab-analysis track from the [**Moonbringer**](https://github.com/ADEL9st/Moonbringer) project (`8K` context).

---

## Dataset Scale (High-Level)

- **Corpus:** Expanded `v3` bilingual (TR / EN) synthetic cybersecurity corpus (~7.6K curated SFT reasoning, security knowledge, and multi-turn agentic examples + ~1.6K curated preference alignment pairs) trained with full `8K` sequence context.

### Key Improvements Over `v2-test`
- **Full `8K` Training Context Restored:** Stronger long-context handling for multi-log correlation, service traces, and larger code/config audits compared to `v2-test`.
- **Expanded Agentic & Service Reasoning:** Deeper multi-turn tool-calling trajectories and structured offensive analysis.
- **Refined Alignment:** Cleaner preference alignment for direct technical output and reduced false refusals.

### Known `v3` Limitations
- **Pending Public Benchmarks:** Formal public benchmark comparisons for `v3` are not yet published in this card.
- **Reasoning RL:** Further reinforcement-learning reasoning hardening is planned for future iterations.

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

## Repository Contents

| File | Format / Purpose |
| :--- | :--- |
| `model.safetensors` | Merged `bfloat16` weights (`Qwen3_5ForConditionalGeneration`) |
| `config.json`, `generation_config.json` | Model & generation configuration |
| `tokenizer.json`, `tokenizer_config.json`, `chat_template.jinja` | Qwen3.5 tokenizer and ChatML template |
| `eldrade-qwen35-9b-v3-Q5_K_M.gguf` | 5-bit quantized GGUF (`Q5_K_M`) for `llama.cpp` / Ollama |
| `Modelfile` | Ollama `Modelfile` with recommended sampling parameters |

---

## Quickstart

### Ollama (GGUF `Q5_K_M`)

```bash
huggingface-cli download Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v3 \
  eldrade-qwen35-9b-v3-Q5_K_M.gguf Modelfile --local-dir ./eldrade-v3

cd eldrade-v3
ollama create eldrade-v3 -f Modelfile
ollama run eldrade-v3
```

Default sampling (`Modelfile`): `temperature 0.6`, `top_p 0.95`, `top_k 20`, `num_ctx 8192`.

### `llama.cpp` Server

```bash
llama-server -m eldrade-qwen35-9b-v3-Q5_K_M.gguf --port 11435 -ngl 99 -c 8192 --jinja
```

### Transformers (`bfloat16`)

```python
import torch
from transformers import AutoModelForImageTextToText, AutoTokenizer

model_id = "Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v3"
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
