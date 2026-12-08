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

# Eldrade-9B-Turkish-Offensive-Cybersecurity-v2-test

![Eldrade Banner](https://raw.githubusercontent.com/ADEL9st/moonbringer/main/docs/assets/eldrade_banner.png)
<sub>*Banner frame from Zenless Zone Zero — Sunbringer EP (HoYoverse).*</sub>

**Eldrade-9B-Turkish-Offensive-Cybersecurity-v2-test** is the `v2-test` checkpoint of the **Eldrade** offensive security, code auditing, and agentic lab-analysis track from the [**Moonbringer**](https://github.com/ADEL9st/moonbringer) project.

> [!NOTE]
> **Test Release (`v2-test`)**: Internal evaluation checkpoint with expanded reasoning, code-audit, and tool-calling alignment.

---

## Dataset Scale (High-Level)

- **Corpus:** Expanded `v2` bilingual (TR / EN) synthetic cybersecurity corpus (~6.6K curated SFT reasoning, security knowledge, and multi-turn tool-calling examples + ~2.1K preference alignment pairs) — roughly **2×** the `v1-pilot` scale.

### Key Improvements Over `v1-pilot`
- **Broader Technical & Turkish Coverage:** Expanded cybersecurity knowledge, secure-coding diff analysis, and multi-turn agentic tool-calling trajectories.
- **Stronger Alignment & Direct Tone:** Fewer false refusals on authorized security analysis with cleaner technical output.
- **Improved Tool & Benign-Noise Discipline:** Better restraint on simple Q&A and sharper separation between true vulnerabilities and benign behavior.

### Known `v2-test` Limitations
- **Shorter Training Context:** Trained with a tighter sequence budget than full `8K+` multi-log correlation; very long inputs may lose accuracy.
- **Pending Final Verification:** Full public benchmark comparisons and RL reasoning hardening are reserved for the upcoming release.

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
| `eldrade-qwen35-9b-v2-Q5_K_M.gguf` | 5-bit quantized GGUF (`Q5_K_M`) for `llama.cpp` / Ollama |
| `eldrade-qwen35-9b-v2-Modelfile` | Ollama `Modelfile` with recommended sampling parameters |

---

## Quickstart

### Ollama (GGUF `Q5_K_M`)

```bash
huggingface-cli download Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v2-test \
  eldrade-qwen35-9b-v2-Q5_K_M.gguf eldrade-qwen35-9b-v2-Modelfile --local-dir ./eldrade-v2-test

cd eldrade-v2-test
ollama create eldrade-v2 -f eldrade-qwen35-9b-v2-Modelfile
ollama run eldrade-v2
```

Default sampling (`eldrade-qwen35-9b-v2-Modelfile`): `temperature 0.6`, `top_p 0.95`, `top_k 20`, `num_ctx 8192`.

### `llama.cpp` Server

```bash
llama-server -m eldrade-qwen35-9b-v2-Q5_K_M.gguf --port 11435 -ngl 99 -c 8192 --jinja
```

### Transformers (`bfloat16`)

```python
import torch
from transformers import AutoModelForImageTextToText, AutoTokenizer

model_id = "Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v2-test"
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
