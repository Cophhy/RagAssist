# RagAssist

Experimentos para Assistentes/RAG e agentes, organizados como:

- `openai-python-sdk/` — exemplos com o SDK Python da OpenAI
- `anthropic-python-sdk/` — exemplos com o SDK Python da Anthropic (Claude)
- `crewai-x-agentops/` — orquestração multiagente com CrewAI + AgentOps
- `llamastack-x-agentops/` — uso de LlamaStack com observabilidade via AgentOps

> Cada pasta tem seu próprio README com setup e comandos.

## Requisitos
- Python **3.10–3.13** (recomendado 3.12)
- `pip` atualizado e um **virtualenv** por pasta
- **Ollama** se quiser LLM/embeddings locais

## Setup rápido (exemplo)
```bash
# no WSL/Ubuntu
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip

# entre em uma pasta de projeto e siga o README local ;)
cd openai-python-sdk
pip install -r requirements.txt
