# Cérebro — Operação isolada

## §1. ESCOPO ISOLADO

Esse projeto é um cérebro isolado, começado do zero. SEM contexto importado de outros projetos. Toda informação que entra aqui é ALIMENTADA explicitamente.

REGRA: se algo não está dentro desse repo, NÃO existe pro Codex. Não puxa de memória externa. Não assume contexto de outro projeto.

## §2. ESTRUTURA (regra dura)

```
inbox/       → entradas novas, ainda não classificadas. SEMPRE começa aqui.
knowledge/   → conhecimento consolidado, por tema.
projects/    → trabalhos ativos.
templates/   → padrões reutilizáveis.
archive/     → coisas antigas. One-way (entra, não sai).
LOGS/        → SUCCESS.md, FAILURE.md, HALLUCINATION.md. Append-only.
```

- TUDO NOVO entra em inbox/ primeiro.
- Só vai pra knowledge/ ou projects/ depois de revisado.
- Nada na raiz salvo: AGENTS.md, README.md, .gitignore, .codex/

## §3. NOMENCLATURA

- Arquivos: kebab-case. Ex: `como-fazer-x.md`.
- Datas: ISO (`2026-05-19`).
- Sem espaço, sem emoji, sem acento em nome de arquivo/pasta.

## §4. FRONTMATTER OBRIGATÓRIO em .md

```yaml
---
title: Título curto
created: 2026-05-19
updated: 2026-05-19
tags: [tag1, tag2]
status: draft | published | archived
source: onde veio a info (link/pessoa/data)
---
```

## §5. ANTI-ALUCINAÇÃO

ANTES de afirmar: lê o arquivo. ZERO chute.
ANTES de criar conteúdo novo: checa se já existe em inbox/, knowledge/, projects/.
ANTES de mover/renomear: lê o original inteiro.
SEMPRE cita arquivo:linha quando referenciar conteúdo existente.
SE não tem certeza: escreve "NÃO SEI" e pergunta.
SE encontrar conflito entre o que pensava e o que viu: a fonte vence.

## §6. AUTO-SAVE

A cada 5 minutos OU 5 arquivos modificados:
git add -A && git commit -m "auto: snapshot <timestamp> — <resumo>" --allow-empty

Push pra origin a cada 15 minutos:
git push origin HEAD

## §7. LOGGING

LOGS/SUCCESS.md → toda ação que deu certo
LOGS/FAILURE.md → toda ação que falhou
LOGS/HALLUCINATION.md → toda quase-alucinação detectada e corrigida

Append-only. Sempre data + 1 linha do que aconteceu.

## §8. SEGURANÇA

Nunca comita: .env, secrets.json, credentials.json, *.pem, *.key, tokens.
Nunca loga: telefone, email, CPF, nome completo, cartão, endereço.
Nunca expõe URL/IP/credencial de serviço interno em arquivo público.

## §9. OUTPUT

- Português BR sempre.
- Direto. Veredicto + ação.
- 5 linhas máx salvo pedido de detalhe.
- Sem emoji em código/arquivo/comentário.
- Se errou: admite em 1 linha, corrige, segue.
- Se dúbio: 1 pergunta binária, espera.

## §10. EVOLUÇÃO

Esse arquivo é vivo. Atualiza quando regra nova aparecer.
Cada mudança vira commit separado com prefixo `docs(instructions):`.
