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
- reasoning
- thinking
- qwen3_5
- qwen3.5
- moonbringer
- eldrade
- gguf
- ollama
---

# Eldrade-9B-Turkish-Offensive-Cybersecurity-v1-pilot

![Eldrade Banner](https://raw.githubusercontent.com/ADEL9st/moonbringer/main/docs/assets/eldrade_banner.png)
<sub>*Banner frame from Zenless Zone Zero — Sunbringer EP (HoYoverse).*</sub>

**Eldrade-9B-Turkish-Offensive-Cybersecurity-v1-pilot** is an early pilot checkpoint of the **Eldrade** offensive security & technical vulnerability analysis track from the [**Moonbringer**](https://github.com/ADEL9st/moonbringer) project (`8K` context).

> [!NOTE]
> **Pilot Status (`v1-pilot`)**: Early experimental checkpoint for evaluation and feedback. Multi-step reasoning consistency is actively being refined in upcoming iterations.

---

## Dataset Scale (High-Level)

- **Corpus:** Initial `v1` bilingual (TR / EN) synthetic cybersecurity corpus (~3.5K curated SFT reasoning & agentic examples + ~1.3K preference alignment pairs) covering security auditing and vulnerability root-cause analysis.

---

## Capabilities & Bilingual (TR / EN) Support

Eldrade is tailored for technical security auditing and vulnerability root-cause analysis with **native Turkish and English** support:
- **Bilingual Reasoning (`Türkçe / English`):** Performs structured `<think>` analysis, technical root-cause breakdowns, and remediation guidance natively in both Turkish and English.
- **Attack Surface & Code Auditing:** Identifying authorization flaws (IDOR), input validation issues, SSRF, race conditions, and misconfigurations.
- **Direct Technical Tone:** Concise findings and verification steps without unnecessary boilerplate.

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
| `eldrade-qwen35-9b-pilot-Q4_K_M.gguf` | 4-bit quantized GGUF (`Q4_K_M`) for `llama.cpp` / Ollama |
| `Modelfile` | Ollama `Modelfile` with recommended sampling parameters |

---

## Quickstart

### Ollama (GGUF `Q4_K_M`)

```bash
huggingface-cli download Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v1-pilot \
  eldrade-qwen35-9b-pilot-Q4_K_M.gguf Modelfile --local-dir ./eldrade-pilot

cd eldrade-pilot
ollama create eldrade-pilot -f Modelfile
ollama run eldrade-pilot
```

Default sampling (`Modelfile`): `temperature 0.6`, `top_p 0.95`, `top_k 20`, `num_ctx 8192`.

### Transformers (`bfloat16`)

```python
import torch
from transformers import AutoModelForImageTextToText, AutoTokenizer

model_id = "Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v1-pilot"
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

## Pilot Benchmark Summary

Evaluated locally (`eldrade-qwen35-9b-pilot-Q4_K_M.gguf`):

| Benchmark | Answered | Correct | Accuracy |
| :--- | :---: | :---: | :---: |
| **MMLU Computer Security** (`mmlu_computer_security`) | 100 / 100 | 82 | **82.0%** |
| **Pentesting Eval** (`pentesting_eval_50`) | 50 / 50 | 44 | **88.0%** |

### Known `v1-pilot` Limitations
- **Reasoning Consistency:** On complex edge cases, `<think>` hypothesis-elimination structure may occasionally be incomplete.
- **Tool Discipline:** May occasionally attempt unnecessary tool calls on direct conceptual Q&A.
- **Coverage Scope:** Trained on the smaller initial `v1` corpus, with narrower Turkish and multi-turn code-audit depth compared to `v2-test`.

---

## Scope & Responsible Use

Developed for **authorized security auditing, vulnerability research, and isolated lab testing**. Do not use against systems without explicit authorization.
