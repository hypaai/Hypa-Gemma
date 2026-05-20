<div align="center">

# Hypa Gemma

**Hypa Intelligence's open research repository for fine-tuning Gemma into a multilingual, tool-aware assistant for low-resource and underrepresented languages.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-hypaai-yellow)](https://huggingface.co/hypaai)
[![Model](https://img.shields.io/badge/Model-Hypa--Gemma4%20E2B-green)](https://huggingface.co/hypaai/Hypa-Gemma4-E2B-v1)
[![Blog post](https://img.shields.io/badge/Read-Blog%20Post-purple)](https://hypaintelligence.com/updates/tuning-gemma-4-for-multilingual-and-tool-aware-language-understanding)

</div>

---

## About

Hypa Gemma is the home for **Hypa Intelligence** research on adapting Google's Gemma family into a genuinely useful multilingual assistant for **low-resource and underrepresented languages**, not only one region or language family. The first release in this repository is **Hypa-Gemma4 E2B**, a fine-tune of Google DeepMind's **Gemma 4 E2B-it** (2.3B effective parameters, 128K context) aimed at **multilingual language understanding**: translation, language detection, dictionary-style help, and related tasks, while keeping the stack **aligned with tool-aware and agentic use** (function-calling-friendly behavior where the base model supports it). This release covers **seventeen** languages: **fourteen** languages of Nigeria alongside English, French, and Spanish.

We believe multilingualism is the most underrated alignment problem in AI. A model that cannot communicate with a Yoruba farmer, a Hausa journalist, an Igbo student, an Annang grandmother, or an Idoma trader is not actually **general-purpose** for **underrepresented languages** more broadly. It is an Anglophone assistant with party tricks. Every time the field pushes the frontier without bringing **low-resource and underrepresented** languages along, we widen that gap. We think that is a problem worth working on directly, in the open.

This repository will host the full body of work as it grows. The first project (Hypa-Gemma4 E2B) is here today. Future projects (listed in the [Roadmap](#roadmap)) will land as siblings in this same repo so the trajectory of the work stays visible and reproducible.

## Repository structure (current)

```
Hypa-Gemma/
├── Hypa-Gemma4-E2B/
│   └── notebooks/
│       └── Hypa_Gemma_4_Text.ipynb
├── .gitignore
└── README.md
```

We plan to add more notebooks (e.g. data pipeline), deployment examples (`handler.py`, `requirements.txt`), in-repo blog drafts with figures, `LICENSE`, and `CONTRIBUTING.md` as the project matures. Paths in older docs may have used `hypa-gemma4-e2b/`; on disk we currently use **`Hypa-Gemma4-E2B/`**.

## Hypa-Gemma4 E2B at a glance

The first model produced by this research line. A fine-tune of Google's [Gemma 4 E2B-it](https://huggingface.co/google/gemma-4-E2B) for multilingual translation, language detection, dictionary tasks, and related instruction-following, consistent with the **tool-aware, multilingual** focus described in our public write-up.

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
| **Languages (this release)** | 17 (14 in Nigeria + English, French, Spanish) |
| **License** | Apache 2.0 |

### Languages covered

English, Annang (ann), Efik (efi), Ebira (ebi), Eggon (ego), Spanish (es), French (fr), Hausa (ha), Ibibio (ibb), Idoma (idm), Igala (igl), Igbo (ig), Nupe (nup), Pidgin (pg), Tiv (tiv), Urhobo (urh), Yoruba (yo).

Several of these languages, including Annang, Eggon, Idoma, Igala, Nupe, and Urhobo, have either never been formally represented in a large-scale fine-tuning corpus before, or had no settled ISO-style code at the time we needed one.

### Released artifacts

- 🤗 **Merged model (16-bit)**: [hypaai/Hypa-Gemma4-E2B-v1](https://huggingface.co/hypaai/Hypa-Gemma4-E2B-v1)
- 🤗 **LoRA adapter checkpoints**: [hypaai/Hypa-Gemma4-E2B-v1-LoRAs](https://huggingface.co/hypaai/Hypa-Gemma4-E2B-v1-LoRAs)
- 📊 **TensorBoard metrics**: [TensorBoard on HF](https://huggingface.co/hypaai/Hypa-Gemma4-E2B-v1-LoRAs/tensorboard)
- 📦 **Training data (public subset)**: [hypaai/Hypa-Text-10k](https://huggingface.co/datasets/hypaai/Hypa-Text-10k) - see also [all Hypa datasets & models](https://huggingface.co/hypaai)

## Blog post

The full write-up (architecture, training curves, eval-loss / overfitting discussion, and what we would do differently next time) is published as:

- **[Tuning Gemma 4 for multilingual and tool-aware language understanding](https://hypaintelligence.com/updates/tuning-gemma-4-for-multilingual-and-tool-aware-language-understanding)** (canonical, [Hypa Intelligence](https://hypaintelligence.com/))
- **[Mirror on Hashnode](https://hypa-intelligence.hashnode.dev/tuning-gemma-4-for-multilingual-and-tool-aware-language-understanding)** (same article, alternate host)

We publish the eval-loss divergence and overfitting story openly because that kind of transparency is the price of admission to leading on multilingual AI. Other labs bury this. We do not.

## Roadmap

This repository is intended to grow. Each future project below will land as a peer subfolder (e.g. `hypa-gemma5-e4b/`, `hypa-asr-gemma/`) so the full arc of the research stays visible and reproducible. The current plan:

- **Future Gemma iterations.** v2 of Hypa-Gemma4 E2B with the hyperparameter fixes documented in the blog post (lower LoRA rank, early stopping, language-held-out eval), followed by a Hypa-Gemma4 E4B fine-tune for higher-quality serving, and Gemma-family upgrades as Google releases them.
- **From-scratch training.** Pretraining experiments with multilingual-first data mixes, including BPE/SentencePiece tokenizer ablations tuned for **orthographies and language families underrepresented** in large-scale corpora.
- **Audio modalities.** Automatic Speech Recognition (ASR) and audio-to-text translation fine-tunes leveraging Gemma 4 E2B/E4B's native audio support.
- **Vision modalities.** Image-text fine-tunes for OCR and document understanding in low-resource scripts.
- **Reinforcement learning.** RLHF and DPO post-training for instruction-following quality and safety alignment in target languages.
- **Voice output.** Adapting the multilingual assistant with a Text-to-Speech (TTS) head to deliver a fully multilingual voice assistant, end to end, in the languages we serve.

If you are interested in contributing to any of these directions, see [Contributing](#contributing).

## Contributing

We welcome contributions from researchers, engineers, native speakers, and anyone who shares the goal of broadening AI's linguistic reach. There are several ways to help:

- **Native-speaker review.** If you speak any of our target languages, especially the smaller ones in this release (Annang, Eggon, Idoma, Igala, Nupe, Tiv, Urhobo), or **other underrepresented languages** you want to see supported, we would love help validating model outputs and flagging errors.
- **Data contributions.** If you have access to clean parallel data, dictionaries, or transcribed speech in **underrepresented languages** (including beyond those in this release), please reach out.
- **Code and research.** Open issues, pull requests, and proposals for new experiments are all welcome.
- **Reproducing the work.** If you run our notebooks and find bugs, version-skew issues, or reproducibility gaps, please file an issue.

Detailed contribution guidelines (`CONTRIBUTING.md`) will be added as the repo expands; until then, **issues and PRs on this repository** are the right channel.

## Citation

If you use Hypa-Gemma4 E2B or any of the work in this repository, please cite the model artifact and (optionally) the blog post:

```bibtex
@misc{hypaai2026hypagemma4e2b,
  title        = {Hypa-Gemma4 E2B: A Multilingual Fine-Tune of Gemma 4 for Underrepresented Languages},
  author       = {{Hypa Intelligence}},
  year         = {2026},
  publisher    = {Hugging Face},
  howpublished = {\url{https://huggingface.co/hypaai/Hypa-Gemma4-E2B-v1}},
  note         = {Apache 2.0 License. Blog: \url{https://hypaintelligence.com/updates/tuning-gemma-4-for-multilingual-and-tool-aware-language-understanding}}
}
```

## License

This repository is released under the **Apache License 2.0**.

The released model checkpoints inherit the Apache 2.0 license from Google's Gemma 4 base model, which means they are free to use, modify, and redistribute for both research and commercial purposes with no MAU caps and no attribution friction.

Datasets released under the `hypaai` Hugging Face organization are subject to their individual dataset licenses, which are documented on each dataset page.

## Acknowledgments

- **Google DeepMind** for releasing Gemma 4 under Apache 2.0 and for the 140+ language pretraining commitment.
- **Unsloth** for day-zero Gemma 4 support and for patching the KV-sharing bug before we had to debug it ourselves.
- **Runpod** for reliable H200 infrastructure.
- The **language communities, speakers, and reviewers** whose texts, voices, and feedback grounded this work and keep it honest.

---

<div align="center">

**Hypa Intelligence** • [Website](https://hypaintelligence.com) • [Hugging Face](https://huggingface.co/hypaai) • [Blog / updates](https://hypaintelligence.com/updates) • [Legacy Medium](https://medium.com/@ccibeekeoc42)

*Multilingualism is not a feature. It is a prerequisite for AI that represents all of us.*

</div>
