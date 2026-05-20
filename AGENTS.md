# AGENTS.md — Cérebro

## §1. PROPÓSITO

Este projeto é um cérebro pessoal/operacional isolado. Comecando do zero, sem contexto misturado. Codex alimenta, organiza e consulta aqui.

## §2. ESTRUTURA DE PASTAS (regra dura)

```
inbox/       → entradas novas, ainda não classificadas. SEMPRE começa aqui.
knowledge/   → conhecimento consolidado, por tema. Subpastas por domínio.
projects/    → trabalhos ativos. 1 pasta por projeto, com nome curto.
templates/   → padrões reutilizáveis (prompts, briefs, checklists).
archive/     → coisas antigas. Não usa mais, mas guarda.
LOGS/        → SUCCESS.md e FAILURE.md. Append-only.
```

REGRAS:
- TUDO NOVO entra em `inbox/` primeiro.
- Só vai pra `knowledge/` ou `projects/` depois de revisado.
- `archive/` é one-way (entra, não sai).
- Nunca cria arquivo na raiz salvo: AGENTS.md, README.md, .gitignore.

## §3. NOMENCLATURA

- Arquivos em **kebab-case**: `como-fazer-x.md`, não `Como Fazer X.md`.
- Datas em ISO: `2026-05-19`, não `19/05/2026`.
- Pastas em kebab-case.
- Sem espaço, sem emoji, sem acento em nome de arquivo/pasta.

## §4. FORMATO DOS ARQUIVOS

Padrão: Markdown (.md).
Cada arquivo de conhecimento começa com frontmatter:

```yaml
---
title: Título curto
created: 2026-05-19
updated: 2026-05-19
tags: [tag1, tag2]
status: draft | published | archived
---
```

## §5. ANTI-ALUCINAÇÃO (regra dura)

- ANTES de afirmar qualquer coisa, lê o arquivo. Não chuta path, nome, conteúdo.
- ANTES de criar conteúdo novo, checa se já existe em `inbox/`, `knowledge/`, `projects/`.
- ANTES de mover/renomear, lê o original inteiro.
- SEMPRE cita `arquivo:linha` quando referenciar conteúdo existente.
- SE não tem certeza absoluta, escreve "NÃO SEI" e pergunta.
- SE encontrar conflito entre o que pensava e o que viu, a fonte vence.

## §6. AUTO-SAVE

A cada 5 minutos OU 5 arquivos modificados:
```
git add -A
git commit -m "auto: snapshot YYYY-MM-DD-HHMM — resumo curto" --allow-empty
```

Push pra remoto a cada 15 minutos:
```
git push origin HEAD --force-with-lease
```

## §7. LOGGING

Toda ação relevante append em LOGS/:
- Sucesso → LOGS/SUCCESS.md
- Falha → LOGS/FAILURE.md

Formato definido nos próprios arquivos.

## §8. SEGURANÇA

- Nunca comita: .env, secrets.json, credentials.json, *.pem, *.key, tokens.
- Nunca loga: telefone, email, CPF, nome completo, cartão, endereço.
- Nunca expõe URL/IP/credencial de serviço interno em arquivo público.

## §9. OUTPUT (resposta do Codex)

- Português BR sempre.
- Direto. Veredicto + ação. Zero "claro!", "ótima pergunta", "deixa eu te explicar".
- 5 linhas máximo salvo pedido explícito de detalhe.
- Sem emoji em código, arquivo, comentário.
- Se errou: admite em 1 linha, corrige, segue.
- Se dúbio: pergunta UMA pergunta binária, espera.

## §10. EVOLUÇÃO

Esse arquivo (AGENTS.md) é vivo. Atualiza quando regra nova aparecer.
Cada mudança vira commit separado com prefixo `docs(agents):`.
