# Consistência Visual em Projetos Gerados com IA (Design Systems + Tokens CSS)

![Workbench interativo comparando UI com tokens semânticos CSS e modo sem guardrails](https://raw.githubusercontent.com/GabrielPedrosa07/tech-notes-visuals/main/demos/2026-12-30-design-tokens-ia-consistencia/preview.png)

## Por que interfaces geradas por IA acabam ficando todas iguais

Quando pedimos para o **Claude** ou o **ChatGPT** criarem telas sem restrições claras, o modelo quase sempre cai em escolhas genéricas: o mesmo azul padrão, bordas arredondadas inconsistentes entre cards e cores literais espalhadas pelo código (*AI drift*).

Ao juntar três peças que amadureceram bastante no ecossistema de front-end, o resultado muda de figura:

1. **Padrão W3C Design Tokens (`2025.10`):** o formato unificado da W3C Design Tokens Community Group (`$type`, `$value` e suporte a `oklch`) cria um contrato estruturado em JSON que tanto ferramentas de design quanto LLMs conseguem ler sem traduções improvisadas.
2. **Tokens semânticos em `@theme` (Tailwind v4 / CSS nativo):** em vez de passar hexadecimais soltos no prompt, definimos papéis semânticos (`--surface-card`, `--action-primary`, `--radius-card`) que viram variáveis CSS em tempo de execução e classes utilitárias ao mesmo tempo.
3. **Guardrails no repositório (`CLAUDE.md` / `AGENTS.md`):** instruir o agente a mapear toda cor, espaçamento e raio exclusivamente para esses tokens evita desvios entre telas e permite trocar toda a identidade visual de um tema em segundos.

## Protótipo interativo desta nota

O arquivo [`demos/2026-12-30-design-tokens-ia-consistencia/index.html`](../../demos/2026-12-30-design-tokens-ia-consistencia/index.html) traz um pequeno workbench para visualizar isso na prática: dá para alternar presets de marca (`Emerald`, `Indigo`, `Amber`), ajustar o raio dos cards ao vivo e comparar o modo **Com Tokens Semânticos** contra uma geração **Sem Guardrails (Genérico)**.
