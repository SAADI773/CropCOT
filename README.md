# CropCOT

> Chain-of-thought reasoning for interpretable crop disease diagnosis.

CropCOT does not compete with classification models on accuracy. It answers a different question: **given a diagnostic reasoning chain, is it agronomically correct, and does it actually support the final label?**

Built on insights from AgriChain (LREC 2026) and the open Qwen2.5-VL ecosystem, CropCOT targets the failure modes that existing models still struggle with: rare disease classes, look-alike symptom pairs, and rationales that sound plausible but cite the wrong visual evidence.

---

## What it does

- **Input:** a leaf image + a model-generated diagnostic rationale
- **Output:**
  1. Reasoning correctness score (agronomic validity of the rationale)
  2. Evidence-label consistency check (does the cited evidence support the label?)
  3. Error localization (which part of the reasoning is wrong, and why)

Goal: make agricultural VLM diagnosis **auditable**, not just accurate.

---

## Why this matters

AgriChain-VL3B reports 73.1% top-1 accuracy and 0.466 macro-F1 on a 1,000-image test set, outperforming Gemini 1.5 Flash, Gemini 2.5 Pro, and GPT-4o Mini. But its own paper acknowledges three weaknesses:

- Rare disease categories perform poorly
- Look-alike pairs (e.g., downy mildew vs. powdery mildew) are easily confused
- Explanations sometimes over-rely on high-frequency words like "velvety"

CropCOT is built to catch exactly these failures — not by retraining a bigger classifier, but by **checking the reasoning itself**.

---

## Architecture

```
┌──────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│ Leaf image   │────▶│ Reasoning source │────▶│  CropCOT Evaluator  │
│ + rationale  │     │ (any VLM)        │     │                     │
└──────────────┘     └──────────────────┘     │  1. Agronomic check │
                                              │  2. Consistency     │
                                              │  3. Error localization│
                                              └──────────┬──────────┘
                                                         │
                                                         ▼
                                              ┌─────────────────────┐
                                              │ Score + explanation │
                                              └─────────────────────┘
```

**Components:**
- **Reasoning source adapter** — accepts rationales from AgriChain-VL3B, Qwen2.5-VL, GPT-4o, or human annotators
- **Agronomic checker** — rule-based + LLM-judge hybrid; validates symptom descriptions against a crop-disease knowledge base
- **Consistency checker** — tests whether the cited evidence logically supports the final label
- **Error localizer** — pinpoints the failing step in the reasoning chain

---

## Quick start

```bash
git clone https://github.com/<you>/cropcot.git
cd cropcot
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add model API keys if using LLM judge
python -m cropcot.eval --suite agrichain_sample --source agrichain-vl3b
```

---

## Evaluation metrics

| Metric | What it measures |
|--------|------------------|
| Reasoning correctness | Agronomic validity of each rationale step |
| Evidence-label consistency | Whether cited evidence supports the label |
| Error localization accuracy | Correct identification of the failing step |
| Rare-class reasoning score | Performance on low-frequency disease classes |
| Look-alike discrimination | Ability to separate visually similar pairs |

---

## Data

- **Primary:** AgriChain dataset (open source, ~11,000 expert-verified leaf images with chain-of-thought rationales)
- **Supplementary:** public plant disease datasets for rare-class and look-alike pair construction

> Respect the original dataset license. Do not commit raw images to the repo.

---

## Roadmap

- [x] v0.1 — evaluator on AgriChain sample
- [ ] v0.2 — rare-class reasoning benchmark
- [ ] v0.3 — look-alike pair test suite
- [ ] v0.4 — rationale enhancer (suggests corrections)
- [ ] v0.5 — human agronomist validation study
- [ ] v1.0 — public leaderboard for agricultural VLM reasoning

---

## Disclaimer

CropCOT is a research tool for evaluating model reasoning. It is not a substitute for agronomist judgment in the field.

---

## License

MIT — see [`LICENSE`](LICENSE).

---

## Acknowledgements

- AgriChain (LREC 2026) — dataset and baseline model
- Qwen2.5-VL — open vision-language backbone
- The plant pathology community for open disease datasets
