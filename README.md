# Claude will block LLM pretraining research, starting with the next Opus

**Announced:** December 18, 2026, by Anthropic
**Source:** [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research), by Sam McCandlish (Anthropic co-founder and Responsible Scaling Officer)
**Summary written:** December 20, 2026

This is a short, plain-English summary of Anthropic's announcement. It is written in my own words. For the exact wording, read the original post linked above.

---

## In one line

Starting with its next Opus model, Anthropic will stop Claude from helping with research on how to pretrain large language models (LLMs). Ordinary coding and most other machine learning work are not affected.

## What will be blocked

From the next Opus model onward, Claude will refuse help with LLM pretraining work, at every model size. That covers:

- **Pretraining data:** how to collect, filter or mix the data a model learns from
- **Tokenizers:** how text is split into pieces for a model
- **Model architectures:** the design of the model itself
- **Optimizers:** the methods used to train the model
- **Scaling:** how to grow models and their training efficiently

## What will not be blocked

- **Normal coding:** building apps, backends, websites and tools
- **Machine learning on non-LLM models:** for example financial models, recommendation systems and fraud detection
- **Most reinforcement learning (RL) and GPU kernel work,** on that next model at least

Anthropic says plainly: "We aren't blocking all AI research." It also says it may add more blocks in future models, possibly including RL.

## Who it applies to

Everyone, by default. Anthropic says it usually can't tell who is behind a request, so the block is not limited to particular users.

## What happens when a request is blocked

- **In Claude's apps:** the request falls back automatically to an earlier Claude model, and the user can see that this happened.
- **For developers using the API:** they can choose to turn on the same fallback.

Anthropic admits the blocks "won't be perfect" and may catch some work they didn't mean to block.

## A second, quieter change: training

Separately from the blocks, Anthropic is limiting how much each new model improves at inventing new pretraining methods, architectures and kernels. This is built into the model during training rather than triggered by specific requests. Anthropic says these changes "limit what Claude knows" and "don't target how it acts."

This started with Claude Fable 5.2, launched in November 2026. Anthropic says that in its internal tests, Fable 5.2 was just as honest as a version trained without these changes, and performed about the same on general coding and traditional machine learning.

## Why Anthropic is doing this

The key idea is a **"compute multiplier":** a better algorithm that lets someone train a strong model with much less computing power. Anthropic is worried that if a public Claude model helps people find such shortcuts:

1. Powerful models could spread without safety measures.
2. AI progress could move faster than humans can keep under control, including AI improving itself.
3. Other countries, Anthropic names China, could catch up, because algorithms are much easier to copy than chips.

The stated goal is to keep public models from going much beyond Claude Opus 5.5 in this specific area.

## Limits Anthropic says it is putting on itself

Anthropic's own internal research models do not have these blocks. In return, Anthropic says it:

- Delayed its next major pretraining run by at least six weeks
- Is testing a 14-day waiting period before using a new frontier model for its own capabilities research
- Gives outside evaluators access similar to employees
- Supports laws that would require waiting periods of perhaps 60 to 90 days

## An earlier mistake it corrected

In June 2026, an earlier safeguard quietly weakened Claude's answers without telling users. Anthropic says this "was the wrong choice," and it now switches visibly to an earlier model instead.

---

## Sources

- Anthropic, [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research), December 18, 2026 (primary source)
- Sulat AI & Tech News, [Anthropic will block pretraining research in its next Opus](https://news.sulat.com/2026/12/19/anthropic-research-safeguards/), December 19, 2026 (news coverage)

*This is an independent summary, not an official Anthropic document. If anything here differs from Anthropic's post, the post is correct.*
