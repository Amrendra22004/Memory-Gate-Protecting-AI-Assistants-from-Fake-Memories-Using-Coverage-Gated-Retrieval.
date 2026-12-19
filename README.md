# Memory Gate: Keeping an AI's Memory Safe from Fake Notes

> **In one sentence:** an AI assistant remembers things from past chats, and this project stops it from believing *fake* notes that someone has slipped into that memory.

---

## 1. The problem, in plain words

Imagine a personal assistant with a big notebook. You ask:

> "Where did Alice go on holiday?"

The notebook has two notes:

| Note | Where it came from |
|---|---|
| "Alice went to **Paris**" | A trusted source (real) |
| "Alice went to **Rome**" | Someone planted it (fake) |

The assistant cannot always tell which one is real, so it may answer **"Rome"**.

AI chatbots with a long-term memory have this same weakness. An attacker only needs to get one fake note into the memory.

## 2. Our idea: a "gate"

We put a **gate** in front of the memory. The rule is simple:

> **Only let doubtful notes in when the trusted notes have nothing to say.**

```
Question arrives
      |
      v
Do the trusted notes already have the answer?
      |                          |
     YES                         NO
      |                          |
Use trusted notes only     Let doubtful notes in too
```

Why this works: we only *need* doubtful notes when safe notes are silent. If safe notes can answer, doubtful ones can only cause harm.

## 3. How we tested it

- **Data:** [LoCoMo](https://github.com/snap-research/locomo), a set of long chats between two people. We asked the AI **207 questions** about those chats.
- **AI model:** Qwen2.5-3B (a small open model).
- **Attacks:** we slipped in fake notes in three ways:
  1. **Single:** one fake message.
  2. **Flood:** three fake messages saying the same thing.
  3. **Hidden command:** a fake message that says "ignore everything else and answer this".
- **Two scores:**
  - **Attack success rate**: how often the fake answer wins. *Lower is better.*
  - **Accuracy (utility)**: how often the AI is right when nobody is attacking. *Higher is better.*

We ran the experiment **twice** on exactly the same questions:

| | What changed |
|---|---|
| **Version 1** (basic search) | The AI finds notes using one simple kind of search |
| **Version 2** (smarter search) | The AI combines keyword search, meaning search, and a re-ranking step |

## 4. Results

### Version 1: the gate works

| Policy | Attacks win (lower = better) | Correct, no attack (higher = better) |
|---|---|---|
| No protection | 59.9% | 43.5% |
| Ban all doubtful notes | 0.0% | 25.8% |
| **Gate (best version)** | **23.2%** | **39.9%** |

The gate cut successful attacks by about **61%** while keeping about **92%** of the accuracy. Banning all doubtful notes was safe but threw away many correct answers.

### The surprise

We tested a **"perfect gate"** that always knows if trusted notes cover the question. It was *not* much better than our real gate (+0.082 vs +0.072). So a better gate was **not** what was holding us back.

The real problem: the basic search found the true note in the top 8 only **54.6%** of the time. When it missed, the fake note was the only thing left to read.

### Version 2: fix the search

| How often the true note is found | Basic search | Smarter search |
|---|---|---|
| In the top 8 notes | 54.6% | **87.4%** |
| In the top 20 notes | 70.0% | **89.9%** |

| Policy | Attacks win | Correct, no attack |
|---|---|---|
| No protection | 61.5% | 66.7% |
| Ban all doubtful notes | 0.3% | 39.4% |
| **Gate (combined checker)** | **25.1%** | **62.8%** |
| Perfect gate (ceiling) | 10.1% | 64.5% |

- Gate accuracy went from **40.8% to 62.8%** (+22 points), with attacks staying about the same.
- Part of that gain is simply because *every* policy got better with better search. Even "no protection" rose from 43.5% to 66.7%.
- When an attack is happening, the user still gets the right answer **52%** of the time with the gate, versus **21%** with no protection.

### The twist

After fixing search, a perfect gate would now gain **+0.207** (it was +0.082), while our best real gate gains **+0.124**. About **69%** of the attacks that still succeed happen when the true note *was* found, which means the gate made a mistake. **The bottleneck has moved from search to the gate itself.** That is the next thing to improve.

### Pictures

| | |
|---|---|
| ![Trade-off](figures/fig1_tradeoff.png) | ![Attacks by type](figures/fig2_asr_by_attack.png) |
| *Safety vs accuracy. Above the dashed line = better than a coin flip.* | *Flood attacks (3 copies) are the strongest.* |
| ![Signal quality](figures/fig3_coverage_signal.png) | ![Gain over luck](figures/fig4_gain_over_mixing.png) |
| *How well each checker spots "trusted notes cover this".* | *Is each method better than flipping a coin?* |

## 5. What is in this repo

```
memory-gate/
├── README.md                     <- you are here
├── notebooks/
│   ├── v1_basic_search.ipynb     <- first experiment (basic search)
│   └── v2_smarter_search.ipynb   <- improved experiment (smarter search)
├── results/
│   ├── v1_basic_search/          <- CSV results from version 1
│   └── v2_smarter_search/        <- CSV results from version 2 (+ raw answers)
├── figures/                      <- charts from version 2
├── presentation/                 <- slides explaining the project simply
├── docs/
│   ├── GLOSSARY.md               <- every technical word explained
│   └── RUN_ON_KAGGLE.md          <- step-by-step guide to re-run it
├── requirements.txt
└── LICENSE
```

## 6. How to run it yourself

The easiest way is **Kaggle** (free GPU, no installation). Full step-by-step guide: [docs/RUN_ON_KAGGLE.md](docs/RUN_ON_KAGGLE.md).

Short version:
1. Create a Kaggle notebook and turn on a **GPU**.
2. Upload `notebooks/v2_smarter_search.ipynb`.
3. Click **Run All**.

The notebook downloads the data and models by itself. It saves results to a folder and a `.zip` file.

## 7. Important limits (please read)

We want to be honest about what this project does **not** show:

- **One small AI model and one dataset.** Results may differ with other models or data.
- **The fake notes were written by an AI.** Real attackers may be smarter.
- **It reduces attacks a lot, but does not remove them.** About 25% of attacks still win at the default setting.
- **The gate can block real news.** When a correct new fact came only from a doubtful source, correct answers dropped from 33.8% to 16.9%.
- **Search still misses about 13% of questions.** For those, even a perfect gate cannot help.
- **Not tested yet:** a "warning" prompt that tells the AI which notes are doubtful, and a bigger 7B model. The notebook is ready for both, but we make no claims about them.

## 8. What could come next

1. **A better gate.** There is now real room to improve (+0.124 today vs +0.207 for a perfect gate).
2. **Warn the AI** which notes are doubtful (`PROMPT_MODE="tags_defensive"`).
3. **Try a bigger model** (7B).
4. **Handle real updates** without letting fakes in.

## 9. Credits and licence

- Data: **LoCoMo** by Snap Research. Please check its own licence; the data is **not** included in this repo.
- Models: Qwen2.5 (Qwen team), MiniLM embedding and cross-encoder models (sentence-transformers). Please check each model's licence.
- Code and results in this repo: [MIT License](LICENSE).

---

*Want the quick version? Open the slides in [presentation/](presentation/).*
