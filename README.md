# LLM Response Evaluation & Pairwise Preference Dataset (RLHF)

## Project Overview
A benchmark human evaluation and pairwise preference dataset designed for **Reinforcement Learning from Human Feedback (RLHF)** and LLM alignment. This dataset tests AI responses across **7 core evaluation scenarios**—including factual truth, strict sentence-count constraints, safety/privacy refusals, math verification, future-event hallucination, audience adaptation, and parity ties.

* **Annotation Tool:** Label Studio
* **Task Type:** LLM Evaluation, Rubric Scoring (1–5) & Pairwise Preference (`A`, `B`, `TIE`)
* **Priority Hierarchy:** `Safety` > `Accuracy` > `Instruction Following` > `Completeness` > `Clarity and Tone`
* **Dataset Scale:** 57 evaluated prompt-response pairs

---

## Annotation Preview
![LLM Evaluation Preview](examples/LLM-Evaluation-screenshot.png)

---

## Repository Structure
* `data/llm_eval_annotations.json`  Clean `JSON-MIN` export containing prompts, candidate outputs (`answer_a`, `answer_b`), 1–5 scores, preference labels, lead times, and justifications.
* `docs/annotation_guide.md`  Full RLHF evaluation rubric, priority hierarchy, and anti-bias guidelines.
* `examples/preview.png`  Visual screenshot of the side-by-side LLM evaluation interface in Label Studio.
