# Prototipação de Interfaces Direto em Código com Claude e ChatGPT

![Protótipo interativo de seletor de planos com inspetor de tokens CSS e estados da UI](https://raw.githubusercontent.com/GabrielPedrosa07/tech-notes-visuals/main/demos/2026-12-23-prototipacao-codigo-claude-chatgpt/preview.png)

## O que mudou entre o wireframe estático e o protótipo clicável

Ao estudar o fluxo atual de prototipação com **Claude (Artifacts / Claude Code)** e **ChatGPT**, fica claro que a distância entre uma caixa cinza estática e um componente clicável em **HTML + CSS/Tailwind** encurtou bastante.

Em vez de passar horas desenhando setinhas entre telas estáticas para simular micro-interações, hoje dá para abrir um arquivo único no navegador e testar o comportamento real do componente em poucos minutos:

1. **Estados reais antes da aprovação final:** no protótipo de exemplo ([`demos/2026-12-23-prototipacao-codigo-claude-chatgpt/index.html`](../../demos/2026-12-23-prototipacao-codigo-claude-chatgpt/index.html)), já dá para alternar entre modo wireframe e interface final, simular carregamento, erro de pagamento inline, troca de ciclo mensal/anual e responsividade (`1280px` vs `390px`).
2. **Tokens CSS evitam cara genérica de IA:** quando a conversa começa definindo variáveis (`--accent`, `--radius`, escala tipográfica e superfície dark), o código gerado mantém consistência visual e pode ser aproveitado quase direto no front-end.
3. **Quando o wireframe ainda faz sentido:** para mapear jornadas longas com dezenas de telas e arquitetura de informação macro, o fluxo de baixa fidelidade ainda ajuda a não se distrair com cores cedo demais. Já para validar hierarquia, espaçamento, estados de borda e responsividade de componentes, testar direto no navegador economiza várias idas e vindas.
