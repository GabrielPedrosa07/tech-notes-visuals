# IA na Engenharia Reversa de Código Legado e Binários (Ghidra, IDA Pro & MCP)

## Contexto estudado
Estudando como o uso de LLMs em engenharia reversa evoluiu recentemente, o maior salto não foi só "o modelo explicar assembly melhor", mas a mudança de fluxo: saiu do copiar-e-colar manual de pseudocódigo (ou plugins de botão único por função, como o **Gepetto**) para integrações autônomas via **MCP (Model Context Protocol)** diretamente dentro de ferramentas como **Ghidra** e **IDA Pro**.

## O que muda na prática ao analisar sistemas antigos e binários
1. **Do chat isolado para agentes navegando o grafo de chamadas:** projetos como o **GhidraMCP** (criado por LaurieWired, além de forks com análises mais profundas) e o **IDA MCP Server** oficial da **Hex-Rays** (sucessor natural de iniciativas da comunidade como o `ida-pro-mcp`) permitem que um agente consulte funções, strings, imports e referências cruzadas (`xrefs`) iterativamente sem sair do banco de análise.
2. **Limpeza semântica de código decompilado:** saídas de decompiladores costumam vir cheias de variáveis genéricas como `local_48` e fluxos difíceis de ler. Conectado via MCP, o modelo acompanha onde cada ponteiro é usado, infere estruturas de dados (`structs`), identifica constantes conhecidas e renomeia símbolos direto na interface.
3. **Uso prático em legado e interoperabilidade:** ajuda bastante quando é preciso recuperar regras de negócio ou formatos de arquivo/protocolos de sistemas legados cujo código-fonte original se perdeu.

## Limitações reais que aparecem no uso
- **Alucinação sem validação de fluxo:** código compilado perde semântica de alto nível. Se o agente não conferir referências cruzadas e estrutura real do binário, ele pode inventar uma explicação plausível, porém errada — motivo pelo qual pesquisas recentes têm combinado reescrita por LLM com métricas estruturais e checagem de equivalência funcional.
- **Filtros de segurança vs. modelos locais:** modelos comerciais em nuvem frequentemente disparam recusas quando veem trechos de decompilação ou análise de binários suspeitos, o que tem levado muita gente a contextualizar bem análises defensivas ou rodar modelos abertos localmente (via Ollama / LM Studio) quando o binário é sensível.
