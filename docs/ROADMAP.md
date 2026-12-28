# Roteiro do concierge de relógios

Cada ciclo da ementa vira um marco no GitHub. Cada bloco de estudo produz algo no repositório: código, teste, medição ou decisão escrita.

## Visão geral

| Versão | Período | O que o usuário consegue fazer |
|---|---|---|
| **v0.1** | 4/jan a 31/jan | Registrar um uso, receber até 3 indicações por foto e texto e ler um insight |
| **v0.2** | 1/fev a 28/fev | Fazer perguntas ao diário, usar uma caixa única, refinar a conversa e ver seus perfis |
| **v0.3** | 1/mar a 28/mar | Registrar compra, manutenção e venda, com confirmação e leitura de recibos |
| **v0.4** | 5/abr a 2/mai | Receber dicas pela rotina, com respostas mais rápidas e baratas |
| **v0.5** | 3/mai a 30/mai | Receber o resumo semanal e usar junto com outras pessoas |
| **v1.0** | 31/mai a 27/jun | Usar uma versão de teste no ar, por convite |

## v0.1: tudo funcionando uma vez

| Nº | Entrega | O que você aprende | Pronto quando |
|---|---|---|---|
| 1 | Entrada `recomendar` só com texto, em funções Python, com uma chamada ao LLM, 10 relógios e um diário fictícios em JSON | LLM, latência | A entrada responde e registra tokens, custo e tempo; o custo bate com o painel do provedor, com diferença de até 5% |
| 2 | Texto vira pedido ou evento de uso | Saída estruturada | 5 pedidos e 5 registros geram JSON válido, com cada campo conferido à mão |
| 3 | `recomendar` aceita foto, texto ou ambos | Modelo com visão | 4 fotos processadas e descartadas; quando texto e foto discordam, o texto vence |
| 4 | Mesmas extrações de texto em modelo local | Ollama | Tabela comparando local e API: acerto por campo, JSON válido, tempo até o primeiro token, tokens por segundo e pico de memória |
| 5 | 15 casos de teste e regra simples de comparação | Avaliação | Um comando roda os casos das entradas já prontas, compara com a regra simples, e cada erro tem uma causa anotada; o teto de gasto está ativo antes da primeira rodada, e o comando mostra o custo total |
| 6 | Coleção e diário no Postgres, com a entrada `registrar` para uso | Modelagem de dados | Um texto vira evento gravado e pode ser desfeito; relógio desconhecido não é gravado; sem ocasião, o app oferece opções, texto livre ou responder depois |
| 7 | RAG em `recomendar`: busca nas descrições de 50 relógios, com modelo local pequeno e janela de 4 mil tokens | RAG, pgvector | 3 pedidos devolvem até 3 indicações; você conferiu que a descrição recuperada sustenta cada motivo; os tokens são contados antes da chamada |
| 8 | Traces identificados por caso de uso | Langfuse | Uma falha é localizada no painel, sem foto gravada; um teste automático confirma que a foto não é enviada |
| 9 | `recomendar` e `registrar` migram para um grafo, com subgrafos | LangGraph, estado, nós, subgrafos, testes | Cada subgrafo é testado sozinho; entrada inválida é recusada; os casos de teste não pioram depois da migração |
| 10 | `recomendar` reformula a busca quando nenhum candidato serve | RAG agêntico | Limite de uma repetição respeitado; há um caso em que a segunda busca ajudou e um em que não resolveu e o sistema disse que nenhum relógio serve |
| 11 | Entrada `insights`: top usos, dias sem uso, ofensiva e um texto curto | Quando não usar LLM, fidelidade | As estatísticas batem com a conta à mão; um teste confere cada número do texto |
| 12 | LoRA de demonstração | Fine-tuning | Modelo treinado responde localmente; 5 respostas comparadas antes e depois do treino; curva de perda explicada |
| 13 | API em Docker, com contrato por caso de uso e limite de gasto | Produção | Sobe com um comando, recusa entrada inválida e para ao atingir o limite de gasto |
| 14 | 3 ataques de prompt: usuário, descrição de relógio e foto | Segurança | Resultados registrados, inclusive falhas; nenhum ataque faz o sistema recomendar um relógio fora da coleção |

**Demonstração do mês:** o ciclo completo em 3 minutos: registrar, recomendar e ver um insight.

**Se atrasar, adie:** 13 e 10, nessa ordem.

## v0.2: medir

- Planilha de uso real importada, fora do repositório.
- Entrada `perguntar`, um analytics em linguagem natural: escolhe entre consultas prontas e anotações e responde em texto e tabela, com fonte.
- Experimento do RAG com 10, 50 e 150 relógios: modelo pequeno com tudo no prompt, modelo pequeno com RAG e modelo grande com tudo no prompt.
- Descrições geradas das fotos do relógio, revisadas antes de salvar.
- Entrada `livre`: caixa única de texto e foto, com classificador que encaminha ou pergunta e matriz de confusão.
- Refinamento de `recomendar` na mesma conversa; aceitar a sugestão registra o uso. Casos de teste com conversas inteiras.
- Perfil da coleção e perfil de uso, escritos a partir do SQL, só com pelo menos 20 dias de uso.
- Acervo com 150 anotações fictícias, algumas longas e várias parecidas entre si.
- 50 casos: 35 de desenvolvimento e 15 guardados, distribuídos entre as entradas.
- Acerto por atributo da foto, por campo do pedido e por campo do evento.
- Comparação entre busca por texto, busca vetorial e busca híbrida.
- Em `perguntar`, comparação entre RAG simples com 5 trechos, RAG simples com 10 e agente com até duas buscas de 5.
- Experimentos no Langfuse, primeiro trace no LangSmith e o mesmo experimento nas duas ferramentas, com três observações anotadas.
- Três modelos locais comparados.
- 200 registros escritos e revisados para fine-tuning, 50 por semana, separados dos casos de avaliação.
- Custo por resposta correta em cada entrada.
- Ataques da v0.1 como casos de teste fixos.

**Demonstração:** o diálogo "Como tudo se amarra" do projeto, e a tabela de RAG simples, RAG híbrido, agente e modelo local.

## v0.3: robustez

- `registrar` para compra, manutenção e venda, com **aprovação antes de gravar**.
- Descrição extraída de um site indicado pelo usuário.
- Leitura de recibos e relatórios de manutenção, com OCR e tabelas.
- Conversa que sobrevive à queda do processo, sem gravar duas vezes.
- Foto escura, roupa parcial, coleção vazia, diário vazio e nenhum relógio adequado.
- Pergunta ao usuário quando a informação muda a resposta.
- Text-to-SQL em `perguntar`, com acesso somente leitura, comparado às consultas prontas.
- Perguntas que pedem interpretação: "qual relógio eu poderia vender?"
- Perguntas que juntam estatística e anotação: "quantas vezes usei o relógio que recebeu elogio?"
- Modelo local com visão testado na análise da foto, contra o modelo por API.
- Juiz dos textos de insights comparado a 30 rótulos seus.
- Mascaramento de dados pessoais nos textos dos traces.
- Mesma falha investigada no Langfuse e no LangSmith, com a escolha registrada em `docs/decisoes/`.
- Limite de passos e de custo por execução, e limite por usuário e por dia.
- Isolamento entre dois usuários e entre duas tarefas do mesmo usuário.
- Fine-tuning da extração de registros contra base e bom prompt.
- Teste às cegas da recomendação com 3 a 5 pessoas.

**Decisão:** o agente vence o fluxo fixo? O fine-tuning vence o prompt?

## v0.4: otimizar

- Dicas que consideram a rotina: ocasiões frequentes, dias da semana e relógios esquecidos. Sem repetir insight e com ação sugerida.
- Cache de prompt e modelo menor para extração simples.
- Reranking das anotações e pontuação aprendida com as avaliações, se houver dados suficientes.
- Preferências do usuário, visíveis e editáveis.
- Análise da roupa e busca do histórico em paralelo.
- Casos obrigatórios com LLM na integração contínua e deploy automático.
- Quantização e novos experimentos de LoRA, conforme a regra de parada da ementa.

**Meta:** reduzir o custo por resposta correta em 30%, sem perda relevante de qualidade.

## v0.5: escalar

- Resumo semanal com os 3 achados mais relevantes, gerado em lote.
- Fila para análise de fotos.
- Atualização incremental da busca nas anotações.
- HNSW contra busca exata, com volume sintético.
- Teste de carga com imagens próprias ou sintéticas.
- vLLM em GPU alugada por poucas horas.
- Resposta alternativa quando o provedor cair: regra simples, sem LLM.
- Alertas de custo, erro e latência.

**Demonstração:** gráfico de latência por carga e o primeiro gargalo.

## v1.0: teste por convite

- Interface web simples e login.
- Exportar e apagar os próprios dados.
- Aviso de privacidade e consentimento para fotos.
- Restauração de backup testada.
- Simulação de incidente e reversão de versão.
- Uso por 3 a 5 convidados durante uma semana.
- Relatório: qualidade, custo, limites e próximos passos.

**Antes de abrir ao público:** revisar LGPD e termos dos provedores.

**Ideias guardadas para depois da v1.0:** provador virtual e descobrir relógios em um catálogo para comprar.

## Como trabalhar no GitHub

1. **Uma issue por entrega**, com o critério de pronto.
2. **Uma branch e um PR por issue**, mesmo trabalhando sozinho.
3. **Todo PR responde:** o que mudou, como medi, quanto custou e o que aprendi.
4. **Decisões grandes** viram uma página curta em `docs/decisoes/`.
5. **Fim do ciclo:** versão marcada, placar e demonstração.

**Nunca vão para o repositório:** chaves, `.env`, fotos de pessoas, sua coleção e seu diário reais, modelos treinados e textos sem licença. Os exemplos usam coleção e diário fictícios.
