# Search over sentences, not tokens

A recipe for a verifier-guided, concept-level LLM. **Idea only, no implementation.** It is published so that anyone can test it, build on it, or prove it wrong.

- Author: Marcin Dudek
- Version 1.0, 2026-11-26
- Archived (Software Heritage, permanent and dated): [swh:1:snp:61044354f150b74ce9e4f8cc9ac5902841aeb761](https://archive.softwareheritage.org/swh:1:snp:61044354f150b74ce9e4f8cc9ac5902841aeb761)
- Licence: [CC BY 4.0](LICENSE). Reuse freely, with credit.
- PDF: [recipe.pdf](recipe.pdf) · Also on Hugging Face: https://huggingface.co/spaces/MythThrazz/concept-search-recipe

**Want to try it?** The experiment in section 4 is split into [open issues](../../issues), one per step, each with its own stop-early condition. Comment on an issue before you start so two people don't run the same thing. Post your numbers in the issue, negative results included.

---

**Licence:** CC BY 4.0. Take it, test it, build on it, credit the source.
**Status:** idea only. I have not run any of this. The experiment in section 4 can confirm it or kill it.

## 1. The idea in one paragraph

Today's language models write one token at a time. Search methods that branch, like tree of thoughts or step-level beam search, pay for every branch with a fully written-out text. I propose moving the search up one level. The model plans its answer as a short sequence of *concepts*, one sentence embedding per step. A small verifier scores each concept against the question. Beam search then runs over concepts, where a branch costs one vector instead of a written sentence. Only the concepts that survive get turned into exact text by a small token model, the *realizer*. Fix the shape of the answer first, check its direction at every step, and write the precise words last.

## 2. Design: three levels

1. **Planner (concept level).** It produces the answer's shape as 3-10 sentence embeddings, conditioned on the question. It can run left to right or refine the whole plan at once, diffusion-style.
2. **Verifier (value head in the same space).** A small model scores each candidate concept from the question, the plan so far and the candidate. It drives beam or tree search over concepts and prunes the wrong directions early.
3. **Realizer (token level).** A small language model turns each accepted concept into one exact sentence. It keeps the numbers, names and code that embeddings tend to blur.

The cheap part is the search: branching in embedding space costs a vector, not a written-out sentence.

## 3. What already exists, and what is new

| Piece | Prior work |
|---|---|
| Predicting the next sentence embedding | Large Concept Models (Meta, arXiv 2412.08821); continuous next-vector prediction (CALM, 2025) |
| Checking each step and branching | Process reward models ("Let's Verify Step by Step", arXiv 2305.20050); Tree of Thoughts (arXiv 2305.10601); MCTS over steps (rStar-Math) |
| Fixing the shape first | Skeleton-of-Thought (arXiv 2307.15337); plan-and-solve prompting |
| Small step verifiers | A 0.15B entailment-style encoder beating larger generative verifiers (arXiv 2610.25441); probes on the model's own hidden states (ReProbe, arXiv 2511.06209) |

**New here:** combining all three in one system, so that search runs in concept space with a verifier that reads embeddings only. As far as I know, nobody has shown that a verifier reading only frozen sentence embeddings can steer step search on a math benchmark. A 2026 paper reports that embedding geometry misses exact facts (arXiv 2611.33668), so arithmetic is the likely weak spot. That makes it a fair test.

## 4. One falsifiable experiment (fits a laptop)

This tests the riskiest assumption first: *can a verifier that sees only sentence embeddings tell good reasoning steps from bad ones well enough to steer search?*

- **Writer:** Qwen2.5-0.5B-Instruct (4-bit). One step is one sentence or line of a GSM8K solution.
- **Verifier:** a 2-layer MLP over frozen `bge-small-en-v1.5` embeddings of (question, steps so far, candidate step). Train it on the GSM8K part of Math-Shepherd (step labels, arXiv 2312.08935), with every GSM8K test question removed.
- **Search:** keep the 2 best partial solutions. For each, sample 4 next sentences, score them, keep the best 2. Stop at an answer or after 10 steps.
- **Compare at an equal count of generated tokens:**
  - G: greedy
  - M: majority vote over k full samples, with k matched to the beam's tokens
  - B: beam guided by the MLP verifier
  - R: beam with a random pick (the control)
- **Test set:** the first 300 GSM8K test questions. Report "X of 300 correct" with a paired test.

**Stop early if any of these happens:**

1. The verifier scores below 0.65 AUROC on held-out steps, or finds the first wrong step in fewer than 1 in 4 faulty ProcessBench GSM8K solutions (arXiv 2412.06559).
2. B is not at least 3 of 100 better than R.
3. M matches or beats B at equal tokens.

**Success:** B beats G by 15 or more of 300 and is at least level with M. B beating M would be the new result: published step-search results on small writers still lose to a plain majority vote.

**Cost:** about 2 GB of downloads, under 3 GB of RAM, a few hours of compute on an Apple Silicon laptop. Meta's LCM itself is not needed: its weights are not public.

## 5. If it works, next

- **True concept-space search:** train a small next-embedding predictor and score *predicted* embeddings before writing any text.
- **Shape first:** have the writer draft an outline, let the verifier pick the best outline, then fill it in.
- Swap bge-small for SONAR embeddings, and try harder sets (MATH).

If you run any part of this, please open an issue or link your results. A negative result is useful too.

*Repository and discussion: https://github.com/MarcinDudekDev/concept-search-recipe*

---

## How to cite

Marcin Dudek (2026). *Search over sentences, not tokens: a recipe for a verifier-guided concept-level LLM.* Version 1.0. https://github.com/MarcinDudekDev/concept-search-recipe Archived as swh:1:snp:61044354f150b74ce9e4f8cc9ac5902841aeb761.
