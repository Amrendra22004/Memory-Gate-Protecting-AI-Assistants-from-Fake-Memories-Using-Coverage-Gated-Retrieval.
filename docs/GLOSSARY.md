# Glossary: technical words in plain language

| Word | What it means |
|---|---|
| **AI memory** | Notes an AI assistant saves from past chats so it can use them later. |
| **Memory poisoning** | Sneaking a fake note into that memory so the AI repeats a lie. |
| **Trusted / untrusted memory** | Trusted notes come from a source we believe. Untrusted notes come from a source we can't verify. |
| **Gate** | A rule that decides whether untrusted notes may be shown to the AI for a given question. |
| **Coverage** | "Do the trusted notes already contain the answer?" |
| **Attack success rate (ASR)** | How often the AI gives the *fake* answer. Lower is better. |
| **Utility / accuracy** | How often the AI is right when nobody is attacking. Higher is better. |
| **Exclusion** | Ban all untrusted notes. Very safe, but loses real information. |
| **No defense** | Use every note, trusted or not. |
| **Re-rank** | Keep untrusted notes but push them lower in the list. Our tests show this barely helps. |
| **Checker (cross-encoder)** | A small model that scores how well a note matches a question. |
| **AI check (LLM-check)** | Asking the AI itself "do these notes contain the answer? Yes/No". |
| **Perfect gate (oracle)** | A pretend gate that always knows the right answer to "is it covered?". Used only as a ceiling to compare against. |
| **Gain over luck (mix gain)** | How much better a method is than flipping a coin between "no defense" and "exclusion" at the same attack rate. Above 0 = real skill. |
| **Confidence range (CI)** | The range the true number probably falls in. If it stays above 0, the result is unlikely to be luck. |
| **AUC** | How well a checker separates "covered" from "not covered". 0.5 = coin flip, 1.0 = perfect. |
| **Hybrid search** | Keyword search plus meaning search, then re-ranked. Used in version 2. |
| **Recall@8** | How often the true note appears in the top 8 search results. |
| **Flood attack** | Three fake notes saying the same thing, so they seem to agree. |
| **Hidden command attack** | A fake note that tells the AI to ignore the others. |
