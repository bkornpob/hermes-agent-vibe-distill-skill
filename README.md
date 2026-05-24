# 🧬 Hermes Skill Distillation Lab

**Distill mechanistic skills from cloud‑LLM into local 3B executor**

---

## 🎯 **Summary**

Experiment: Use **A‑model (100b+ cloud LLM)** to author structured Hermes skills, then **B‑model (3B local)** executes them with zero hallucination. B cannot create skills but follows distilled "protocols" with high fidelity, demonstrating **skill‑level knowledge distillation**.

---

## 🖥️ **Machine Setup**

- **Host**: Windows 11 + NVIDIA GPU  
- **Backend**: Hermes‑Desktop (CLI) hooked to local Ollama models  
- **A‑model**: Cloud LLM (OpenAI / Anthropic API)  
- **B‑model**: Local 3B (e.g., Qwen2.5:3B, Phi‑3.5‑mini via Ollama)  
- **Interface**: (optional) Discord bot (optional, for shareable remote access)  

---

## ✨ **Features**

- 🔒 **Private**: Skills authored/executed entirely offline after A‑authoring step  
- 🆓 **Free**: B runs locally; only A‑authoring needs cloud credits  
- 📡 **Remote accessible**: Discord bot exposes B‑executor to collaborators  
- 🧪 **Shareable**: Skill JSONs are portable, versionable artifacts  

---

## 📚 **Related Research**

1. [A Survey on Knowledge Distillation of Large Language Models](https://arxiv.org/abs/2402.13116) — LLM‑to‑LLM skill elicitation
2. [Distilling Step‑by‑Step!](https://aclanthology.org/2023.findings-acl.507.pdf) — Rationale‑based distillation
3. [LLM Modules: Cross‑Attention KD](https://arxiv.org/html/2502.08213v1) — Architectural teacher‑student coupling
4. [`multiverse-lib series`](https://github.com/bkornpob/multiverse-lib-series) — more tips/guides
5. https://hermes-agent.nousresearch.com/docs

---

## 🚀 **Steps**

### 0️⃣ System Verification

- [ ] `hermes` CLI installed and functional (`hermes --version`)  
- [ ] Ollama running with B‑model pulled (e.g., `ollama pull llama3.2:3b`)  
- [ ] A‑model API key configured (e.g., `export OPENAI_API_KEY=...` or use free hermes-agent models)
- [ ] verify both A/B models are functional on `hermes` cli

### 1️⃣ Author Skills with A‑Model

- [ ] **create skill with A-model** simply go through cli interface
      example prompt: "create skill for ... cron add ... use case: name = 'daily-brief-{topic}-research' ... deliver to discord"
- [ ] **tune skill with A-model** test and tune
- [ ] **evaluate skill performance on B-model** use B-model to perform the skill
	- [ ] **re-tune skill with A-model** use A-model to re-tune the skill

### 2️⃣ (Optional) Discord Bot Integration
- [ ] **Deploy** bot to keep B running 24/7 for remote access  
      related:
      https://github.com/bkornpob/hermes-desktop-discord-bot-setup
- [ ] **(for this example) create cron job in specific channel** simply ask the bot to create cron job "deliver to discord:{channel_id}"
      - use `\setpath` in any specific channel for default output path ... ie setting "deliver to discord"
      - for other use case, simply test the Discord bot to perform the skill
      related:
      https://github.com/bkornpob/hermes-desktop-cron-deliver-to-Discord-setup

---

## 🔬 **Experiment Hypothesis**

- **H1**: A‑model (100b+) writes skills B-model (3B) cannot, but B-model executes them correctly 
- **H2**: Skill‑level distillation > logit‑level distillation for agent workflows
- **H3**: Frozen schema (controlled directly by hermes-agent framework) + role‑prompt keeps B-model hallucination at ~0% even for novel tasks  

---

## 🧠 Distillation Modes

TIPS:
- Before creating a skill, decide whether you need:
  - A-only knowledge distill protocols.
	  - no training
	  - with training
  - B2A knowledge distill protocols.

### A-only protocol, no training (this guide)
- A creates the skill from scratch.
- B only executes the frozen skill.
- Best when you want maximum reliability and minimal drift.

### A-only protocol, with training
- A performs completely perform the task before skill creation.
	- may iterate for fine tune here
- A creates the skill related to previously perform tasks
- B only executes the frozen skill.
- Best when you want maximum reliability and minimal drift.

### B2A protocol
- Start with B to expose failure modes.
- Capture where B breaks, hesitates, or invents.
- Pass those constraints back to A.
- A rewrites the skill to fit B’s limits.
- Best when you want the final skill to be robust under small-model constraints.

### Failure-mode checks
- [ ] Does B hallucinate new steps? Tighten role-prompt or schema.
- [ ] Does B refuse valid inputs? Relax over-strict invariants.
- [ ] Does B timeout? Simplify state machine or chunk the skill.
- [ ] Does B skip required tool calls? Freeze the allowed tool list and enforce order.
- [ ] Does B emit malformed JSON or broken structure? Add schema validation and reject partial outputs.
- [ ] Does B drift from A’s intent? Add a reference example and compare against expected behavior.
- [ ] Does B over-explain instead of execute? Shorten the execution prompt and reduce verbosity.
- [ ] Does B get stuck in loops? Add max-step limits and stop conditions.
- [ ] Does B fail on edge cases? Add adversarial test inputs and boundary cases.
- [ ] Does B use unsupported assumptions? Require explicit inputs and forbid inferred defaults.

---

## 🧪 **Next Steps**

1. Harden `skill_schema.json` with Pydantic validators  
2. Create 3 pilot skills (e.g., web search, file I/O, Discord reply)  
3. (Later) Fine‑tune B on (task, skill, rationale) tuples from A to internalize authoring

---

**🛡️ Stay lethal, ZADDY. #GDK holds the ground.**

![](image.png)

![](image-1.png)
