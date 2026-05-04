<div align="center">

# HyPA Gemma

**Hypa AI's open research repository for fine-tuning Gemma into a multilingual assistant for African languages.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-hypaai-yellow)](https://huggingface.co/hypaai)
[![Model](https://img.shields.io/badge/Model-Hypa--Gemma4%20E2B-green)](https://huggingface.co/hypaai/Hypa-Gemma-4-E2B-it-runpod2-2026-04-11-16bits)
[![Blog Post](https://img.shields.io/badge/Read-Blog%20Post-purple)](#-blog-post)

</div>

---

## About

HyPA Gemma is the home for Hypa AI's research on adapting Google's Gemma family into a genuinely useful multilingual assistant for low-resource African languages. The first release in this repository is **Hypa-Gemma4 E2B**, a fine-tune of Google DeepMind's Gemma 4 E2B model covering twelve Nigerian languages alongside English, French, and Spanish.

We believe multilingualism is the most underrated alignment problem in AI. A model that cannot communicate with a Yoruba farmer, a Hausa journalist, an Igbo student, an Annang grandmother, or an Idoma trader is not actually general-purpose. It is an Anglophone assistant with party tricks. Every time the field pushes the frontier without bringing low-resource languages along, we widen that gap. We think that is a problem worth working on directly, in the open.

This repository will host the full body of work as it grows. The first project (Hypa-Gemma4 E2B) is here today. Future projects (listed in the [Roadmap](#-roadmap)) will land as siblings in this same repo so the trajectory of the work stays visible and reproducible.

## Repository Structure

```
HyPA-Gemma/
├── hypa-gemma4-e2b/              # First project: text-only multilingual fine-tune
│   ├── notebooks/
│   │   ├── Hypa_Gemma_4_Data_Pipeline.ipynb
│   │   └── Hypa_Gemma_4_Text.ipynb
│   ├── deployment/
│   │   ├── handler.py            # HF Inference Endpoint custom handler
│   │   └── requirements.txt
│   └── blog/
│       ├── Hypa-Gemma4-E2B-BlogPost.md
│       └── assets/               # Training metric plots and screenshots
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```

Future iterations of the work will appear as additional top-level subfolders (see [Roadmap](#-roadmap)).

## Hypa-Gemma4 E2B at a Glance

The first model produced by this research line. A fine-tune of Google's [Gemma 4 E2B-it](https://huggingface.co/google/gemma-4-E2B) (2.3B effective parameters, 128K context) for multilingual translation, language detection, and dictionary tasks across sixteen languages.

| Item | Value |
|---|---|
| **Base model** | google/gemma-4-E2B-it (2.3B effective, 5.1B with PLE) |
| **Method** | LoRA fine-tune (r=1024, alpha=1024) via Unsloth + QLoRA |
| **Trainable params** | 1.62B / 6.74B (24.04%) |
| **Dataset size** | 15.9M examples (eleven concatenated sub-datasets) |
| **Hardware** | 1× NVIDIA H200 SXM (Runpod) |
| **Runtime** | 7.41 days (~$646 in compute) |
| **Total steps** | 248,862 (1 epoch, effective batch size 64) |
| **Best eval checkpoint** | step 40,000 (eval loss 3.128) |
| **License** | Apache 2.0 |

### Languages Covered

English, Annang (ann), Efik (efi), Eggon (ego), Spanish (es), French (fr), Hausa (ha), Ibibio (ibb), Idoma (idm), Igala (igl), Igbo (ig), Nupe (nup), Pidgin (pg), Tiv (tiv), Urhobo (urh), Yoruba (yo).

Several of these languages, including Annang, Eggon, Idoma, Igala, Nupe, and Urhobo, have either never been formally represented in a large-scale fine-tuning corpus before, or had no settled ISO-style code at the time we needed one.

### Released Artifacts

- 🤗 **Merged 16-bit model**: [hypaai/Hypa-Gemma-4-E2B-it-runpod2-2026-04-11-16bits](https://huggingface.co/hypaai/Hypa-Gemma-4-E2B-it-runpod2-2026-04-11-16bits)
- 🤗 **LoRA adapter checkpoints**: [hypaai/Hypa-Gemma-4-E2B-it-runpod2-2026-04-11_LoRAs](https://huggingface.co/hypaai/Hypa-Gemma-4-E2B-it-runpod2-2026-04-11_LoRAs)
- 📊 **TensorBoard metrics**: [view on HF](https://huggingface.co/hypaai/Hypa-Gemma-4-E2B-it-runpod2-2026-04-11_LoRAs/tensorboard)
- 📦 **Training data subset**: rolling release at [huggingface.co/hypaai](https://huggingface.co/hypaai)

## 📝 Blog Post

The full write-up of the project, including architecture deep dive, training curves, and an honest discussion of what went well and what we would do differently next time, lives at:

- [`hypa-gemma4-e2b/blog/Hypa-Gemma4-E2B-BlogPost.md`](hypa-gemma4-e2b/blog/Hypa-Gemma4-E2B-BlogPost.md)

We publish the eval-loss divergence and overfitting story openly because that kind of transparency is the price of admission to leading on multilingual AI. Other labs bury this. We do not.

## 🗺️ Roadmap

This repository is intended to grow. Each future project below will land as a peer subfolder (e.g. `hypa-gemma5-e4b/`, `hypa-asr-gemma/`) so the full arc of the research stays visible and reproducible. The current plan:

- **Future Gemma iterations.** v2 of Hypa-Gemma4 E2B with the hyperparameter fixes documented in the blog post (lower LoRA rank, early stopping, language-held-out eval), followed by a Hypa-Gemma4 E4B fine-tune for higher-quality serving, and Gemma-family upgrades as Google releases them.
- **From-scratch training.** Pretraining experiments with multilingual-first data mixes, including BPE/SentencePiece tokenizer ablations specifically tuned for Nigerian languages.
- **Audio modalities.** Automatic Speech Recognition (ASR) and audio-to-text translation fine-tunes leveraging Gemma 4 E2B/E4B's native audio support.
- **Vision modalities.** Image-text fine-tunes for OCR and document understanding in low-resource scripts.
- **Reinforcement learning.** RLHF and DPO post-training for instruction-following quality and safety alignment in target languages.
- **Voice output.** Adapting the multilingual assistant with a Text-to-Speech (TTS) head to deliver a fully multilingual voice assistant, end to end, in the languages we serve.

If you are interested in contributing to any of these directions, see [Contributing](#-contributing).

## 🤝 Contributing

We welcome contributions from researchers, engineers, native speakers, and anyone who shares the goal of broadening AI's linguistic reach. There are several ways to help:

- **Native-speaker review.** If you speak any of our target languages, especially the smaller ones (Annang, Eggon, Idoma, Igala, Nupe, Tiv, Urhobo), we would love help validating model outputs and flagging errors.
- **Data contributions.** If you have access to clean parallel data, dictionaries, or transcribed speech in any of our target languages, please reach out.
- **Code and research.** Open issues, pull requests, and proposals for new experiments are all welcome.
- **Reproducing the work.** If you run our notebooks and find bugs, version-skew issues, or reproducibility gaps, please file an issue.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full guide, including code style, branching conventions, and how to handle data contributions responsibly.

## 📄 Citation

If you use Hypa-Gemma4 E2B or any of the work in this repository, please cite:

```bibtex
@misc{hypaai2026hypagemma4e2b,
  title        = {Hypa-Gemma4 E2B: A Multilingual Fine-Tune of Gemma 4 for Nigerian Languages},
  author       = {Hypa AI},
  year         = {2026},
  publisher    = {Hugging Face},
  howpublished = {\url{https://huggingface.co/hypaai/Hypa-Gemma-4-E2B-it-runpod2-2026-04-11-16bits}},
  note         = {Apache 2.0 License}
}
```

## ⚖️ License

This repository is released under the **Apache License 2.0**. See [`LICENSE`](LICENSE) for the full text.

The released model checkpoints inherit the Apache 2.0 license from Google's Gemma 4 base model, which means they are free to use, modify, and redistribute for both research and commercial purposes with no MAU caps and no attribution friction.

Datasets released under the `hypaai` Hugging Face organization are subject to their individual dataset licenses, which are documented on each dataset page.

## 🙏 Acknowledgments

- **Google DeepMind** for releasing Gemma 4 under Apache 2.0 and for the 140+ language pretraining commitment.
- **Unsloth** for day-zero Gemma 4 support and for patching the KV-sharing bug before we had to debug it ourselves.
- **Runpod** for reliable H200 infrastructure.
- The **Nigerian language communities** whose texts, voices, and feedback make this work possible.

---

<div align="center">

**Hypa AI** • [Website](https://hypaintelligence.com) • [Hugging Face](https://huggingface.co/hypaai) • [Blog](https://medium.com/@ccibeekeoc42)

*Multilingualism is not a feature. It is a prerequisite for AI that represents all of us.*

</div>
