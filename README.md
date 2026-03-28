# Traduzindo IA

Pipeline automatizado de produção de conteúdo sobre IA, gerando 2 roteiros por dia com publicação programada — sem intervenção manual.

## O problema

Criar conteúdo consistente sobre IA exige acompanhar notícias em tempo real, adaptar linguagem para público não técnico e manter cadência diária de publicação. Fazer isso manualmente é inviável em escala.

## A solução

Pipeline com IA que monitora o cenário de IA, seleciona os temas mais relevantes, gera roteiros estruturados e entrega prontos para publicação — 2 por dia, todo dia, no horário certo.

## Como funciona

```
Cron job (8h03 todo dia)
    ↓
Busca de notícias e temas relevantes sobre IA
    ↓
Seleção e priorização por impacto e relevância
    ↓
Roteiro 1: notícia do dia (formato atualidade)
Roteiro 2: conteúdo evergreen (formato educacional)
    ↓
Geração com IA usando prompt especializado
    ↓
Entrega estruturada pronta para publicação
```

## Tipos de roteiro

**Notícia do dia**
Traduz uma novidade recente do mundo de IA para linguagem acessível, explicando o impacto prático para pessoas e negócios.

**Evergreen**
Explica conceitos, ferramentas ou aplicações de IA de forma atemporal — conteúdo que continua relevante meses depois.

## Arquitetura

```
Cron (agendador)
    ↓
Claude API (geração de roteiros)
    ├── Prompt: notícia do dia
    └── Prompt: evergreen
    ↓
Output estruturado (título, gancho, desenvolvimento, CTA)
    ↓
Armazenamento e fila de publicação
```

## Stack

- **Claude API (Anthropic)** — geração dos roteiros
- **n8n** — orquestração e agendamento
- **Cron jobs** — disparo automático diário às 8h03
- **Notion / Google Drive** — armazenamento e revisão

## Prompt base (estrutura)

Cada roteiro segue a estrutura:
1. Gancho (primeiros 3 segundos)
2. Contextualização (o que é / o que aconteceu)
3. Impacto prático (o que muda para você)
4. Exemplo concreto
5. CTA (próximo passo para o espectador)

## Configuração

```env
ANTHROPIC_API_KEY=sua_chave_aqui
N8N_WEBHOOK_URL=sua_url_aqui
NOTION_TOKEN=seu_token_aqui
```

## Status

Em produção desde março de 2026. +50 roteiros gerados.

---

Construído por [Matheus Domingos](https://github.com/mtdomingos79-cyber) — AI Product Operator
