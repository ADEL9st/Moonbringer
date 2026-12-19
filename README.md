# Moonbringer

![Eldrade Banner](docs/assets/eldrade_banner.png)
<sub>*Banner frame from Zenless Zone Zero — Sunbringer EP (HoYoverse).*</sub>

> **Hugging Face Collection:** [Eldrade — Turkish Offensive Cybersecurity Reasoning](https://huggingface.co/collections/Adel9st/eldrade-turkish-offensive-cybersecurity-reasoning-6b12d9f76a5f5a9dbdfca62f)

**Moonbringer** is a specialized cybersecurity reasoning model suite featuring structured `<think>` multi-hypothesis analysis and evidence-based elimination across three tracks:

- **Eldrade:** Red Team / Offensive Security & Code Auditing (`<think>` + root-cause & remediation)
- **Dracaene:** Blue Team / SOC Telemetry Correlation & Cloud IAM Hardening
- **Lindverne:** Purple Team / Low-Latency Hybrid Triage & False-Positive Filtering

## Eldrade Releases (Gated Checkpoints)

| Version | Hugging Face | Model Card | Dataset Scale (High-Level) | Focus & Status |
| :--- | :--- | :--- | :--- | :--- |
| **`v6`** | [`Eldrade-9B-Turkish-Offensive-Cybersecurity-v6`](https://huggingface.co/Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v6) | [`HF_MODEL_CARD_v6.md`](docs/HF_MODEL_CARD_v6.md) | ~7.3K SFT + ~2.0K alignment pairs (`8K` SFT / `6K` DPO) | Long-horizon `9–10`-turn chaining, persistent pivoting & AD/PCAP/Cloud |
| **`v5`** | [`Eldrade-9B-Turkish-Offensive-Cybersecurity-v5`](https://huggingface.co/Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v5) | [`HF_MODEL_CARD_v5.md`](docs/HF_MODEL_CARD_v5.md) | ~5.9K SFT + ~1.4K alignment pairs (`16K` ctx) | `94.0%` CyberMetric, `3/5` unguided Docker autonomy, `0` TR format errors |
| **`v4`** | [`Eldrade-9B-Turkish-Offensive-Cybersecurity-v4`](https://huggingface.co/Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v4) | [`HF_MODEL_CARD_v4.md`](docs/HF_MODEL_CARD_v4.md) | ~8.5K SFT + ~2.4K alignment pairs | `93.0%` CyberMetric / `89.0%` SecEval (`+5.0%` vs `v3`), Answer-First Q&A |
| **`v3`** | [`Eldrade-9B-Turkish-Offensive-Cybersecurity-v3`](https://huggingface.co/Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v3) | [`HF_MODEL_CARD_v3.md`](docs/HF_MODEL_CARD_v3.md) | ~7.6K SFT + ~1.6K alignment pairs (`8K` context) | Full `8K` context restored, expanded agentic & service reasoning |
| **`v2-test`** | [`Eldrade-9B-Turkish-Offensive-Cybersecurity-v2-test`](https://huggingface.co/Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v2-test) | [`HF_MODEL_CARD_v2_test.md`](docs/HF_MODEL_CARD_v2_test.md) | ~6.6K SFT + ~2.1K alignment pairs (~2× `v1-pilot`) | Expanded TR/EN reasoning, code-audit & tool-calling |
| **`v1-pilot`** | [`Eldrade-9B-Turkish-Offensive-Cybersecurity-v1-pilot`](https://huggingface.co/Adel9st/Eldrade-9B-Turkish-Offensive-Cybersecurity-v1-pilot) | [`HF_MODEL_CARD_v1_pilot.md`](docs/HF_MODEL_CARD_v1_pilot.md) | ~3.5K SFT + ~1.3K alignment pairs | Initial pilot (`82.0%` MMLU Sec / `88.0%` Pentest Eval) |

See the model cards above for Ollama (`GGUF`) / Transformers quickstart, bilingual examples, improvements, and known limitations.
