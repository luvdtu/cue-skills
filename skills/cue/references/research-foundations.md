# Research Foundations Behind Cue's 4-Part Specification

1. **Multi-Turn Degradation (Laban et al., Microsoft Research & Salesforce Research, 2025 — *"LLMs Get Lost in Multi-Turn Conversation"*):**
   - Evaluated 15 frontier models across 200,000+ simulated conversations.
   - Underspecified multi-turn dialogues suffered an average **39% performance drop** compared to single-turn equivalents due to premature commitment ("wrong turns" that models anchor on and rarely recover from).
   - **Cue rule:** Stage the full specification upfront before turn one.

2. **Positional Attention Curve (Liu et al., Stanford / TACL 2024 — *"Lost in the Middle: How Language Models Use Long Contexts"*):**
   - Transformer attention follows a U-shaped curve: strongest at the absolute beginning (primacy) and absolute end (recency), weakest in the middle.
   - **Cue rule:** Put `Goal` at the top and `Output` contract at the very end, keeping `Context` compact in between.

3. **Persona Prompting Myth (Zheng et al., EMNLP 2024 — *"When 'A Helpful Assistant' Is Not Really Helpful"*):**
   - Tested 162 personas across 2,410 objective questions.
   - Generic "expert" personas gave zero systematic accuracy lift on factual/logical tasks and often degraded performance slightly.
   - **Cue rule:** Skip fake expert personas on objective/coding/math tasks; use voice only when audience register genuinely matters (writing, outreach, communication).
