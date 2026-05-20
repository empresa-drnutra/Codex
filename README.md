# Codex Brain

Cérebro isolado, do zero, sem contexto herdado.

## Estrutura

| Pasta | Pra que serve |
|-------|---------------|
| `inbox/` | Entradas novas, ainda não classificadas |
| `knowledge/` | Conhecimento consolidado, organizado por tema |
| `projects/` | Trabalhos ativos (1 pasta por projeto) |
| `templates/` | Padrões reutilizáveis |
| `archive/` | Coisas antigas, não usa mais |
| `LOGS/` | Registro de sucesso e falha (append-only) |

## Como usar

1. Coisa nova → joga em `inbox/`
2. Codex revisa, classifica, move pra `knowledge/` ou `projects/`
3. Coisa morta → vai pra `archive/`

Regras completas em [AGENTS.md](./AGENTS.md).

## Auto-save

Codex commita automaticamente a cada 5 min ou 5 arquivos modificados.
