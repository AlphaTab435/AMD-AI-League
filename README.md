# AMD AI League — AI Engineering Projects

Solutions and challenge artifacts built for the **AMD LabLab AI Academy Challenge (AMD AI League)** using AMD ROCm GPU inference, containerized workflows, and vision-language / embedding models.

- **Challenge:** AMD LabLab AI Academy Challenge (AMD AI League)
- **Submission Hub:** [AMD AI League Engineering Projects](https://lablab.build/ai-hackathons/amd-lablab-ai-academy-challenge/turbo/amd-ai-league-ai-engineering-projects)
- **Live Challenge Board:** [AMD AI League Live](https://lablab.build/ai-hackathons/amd-lablab-ai-academy-challenge/live)

---

## Challenge Performance & Results

- **Team (`Turbo`):** Rank **#15** · **380 XP**
  - **Match 2 (`MC2` — OCR):** **200 XP** (`10/10` test items)
  - **Match 3 (`MC3` — RAG):** **180 XP** (`9/10` test items)
- **Individual Leaderboard (`Muhammad Tabish`):** Rank **#32** · **2,550 XP** (Mini-Challenges: `2,550 XP`)

![Turbo Team Challenge Results](assets/turbo-results.png)

---

## Repository Projects

| Folder | Challenge / Focus | Core Stack & Highlights | Links |
| :--- | :--- | :--- | :--- |
| `02 ocr-challenge/` | **Match 2: Optical Character Recognition** | `Qwen2.5-VL-3B-Instruct`, AMD ROCm GPU inference, JSON output, Docker build/push scripts | [Folder](./02%20ocr-challenge) · [README](./02%20ocr-challenge/README.md) |
| `03 Retrieval-Augmented-Generation/` | **Match 3: Retrieval-Augmented Generation** | Multi-format corpus indexing, `Qwen3-Embedding-0.6B`, local Chroma vector store, `Qwen2.5-VL-3B-Instruct`, cited JSON answers + confidence score, PowerShell Docker build script | [Folder](./03%20Retrieval-Augmented-Generation) · [README](./03%20Retrieval-Augmented-Generation/README.md) |

> Check each subfolder's `README.md` for exact setup steps, model download commands, sample outputs, and demo videos.

---

## Quick Navigation

1. **OCR Pipeline:** Open [`02 ocr-challenge/README.md`](./02%20ocr-challenge/README.md) for image-to-JSON extraction on road signs, license plates, and sample images.
2. **RAG Pipeline:** Open [`03 Retrieval-Augmented-Generation/README.md`](./03%20Retrieval-Augmented-Generation/README.md) for indexing mixed documents, querying with citations, and running the `build-and-push.ps1` container flow.