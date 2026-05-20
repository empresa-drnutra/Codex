# HALLUCINATION LOG

Registro de QUASE-alucinações detectadas e corrigidas. Append-only.

Toda vez que o Codex detectar que ia inventar algo (nome de função, path, parâmetro, node n8n, etc), registra AQUI antes de corrigir.

Formato:
```
## [YYYY-MM-DD HH:MM] — contexto curto
**O que ia inventar:** descrição literal do erro evitado
**Fonte que usei pra confirmar:** arquivo:linha | URL | MCP usado | comando rodado
**Verdade:** o que era de fato
**Categoria:** [path | função | parâmetro | API | n8n_node | lib_version | outro]
---
```

Esse log alimenta autocrítica. Quanto mais registros, mais consciência o agente tem dos próprios padrões de erro.
