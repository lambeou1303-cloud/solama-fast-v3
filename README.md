# solama-fast-v3
Lightweight --!strict Luau coding preset for Roblox Studio (Open WebUI + Ollama Qwen2.5-Coder 7B).
notice:
- Turn off the `Builtin Tools`(and MCP/Skills) in Open WebUI -> feature to prevent some unwanted respond from the AI
- Keep VS Code (Continue) in **Chat** mode rather than Agent mode to avoid hallucinated `ask_user` JSON blocks or `does not support tools` errors.
- Because this is a Modelfile preset on top of qwen2.5-coder:7b (no weight fine-tuning), the model may occasionally fall back to default base-model identity answers (e.g., mentioning OpenAI or Microsoft)
