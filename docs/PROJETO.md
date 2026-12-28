# Projeto: concierge de relógios

## Problema

Quem tem alguns relógios costuma usar sempre os mesmos, esquece o histórico de cada um e fica em dúvida em ocasiões específicas. O concierge registra o que acontece com a coleção e usa esse histórico para ajudar na próxima escolha.

**Primeiro usuário:** você, com a sua coleção.
**Usuários de teste:** de 3 a 5 pessoas que gostam de relógios, a partir do ciclo 3.

## Como tudo se amarra

> **Você:** *[foto do terno]* "Jantar de aniversário hoje, quero algo discreto"
> **App:** mostra 3 opções. "Minha primeira é o Seiko com couro marrom. Combina com o cinto, e você não o usa há 23 dias."
> **Você:** "Mas vai chover"
> **App:** "Então troque para a pulseira de aço."
> **Você:** "Fechado"
> **App:** registra o uso, com ocasião e roupa.

A recomendação lê o diário, e a escolha volta para ele. Esse diálogo completo é a meta da v0.2.

## As cinco capacidades

| Capacidade | O que o LLM faz | O que fica fora dele |
|---|---|---|
| **Registrar** por texto | Extrai o evento: uso, compra, manutenção ou venda | Validar e gravar |
| **Recomendar** por foto, texto ou ambos | Lê a roupa e o pedido; explica cada indicação a partir das descrições recuperadas (RAG) | Filtros, pontuação e histórico de uso |
| **Refinar** a conversa | Entende o que mudou no pedido | Refazer a pontuação |
| **Perguntar**: analytics em linguagem natural | Escolhe entre estatísticas e anotações; responde com fonte | Contas e filtros |
| **Gerar insights** | Escreve o perfil e as dicas | Todas as estatísticas |

## Escopo

| Primeira versão | Depois | Fora por enquanto |
|---|---|---|
| Coleção carregada de um arquivo | Compra, manutenção e venda por texto, com confirmação | Autenticar ou detectar falsificação |
| Registro de uso por texto | Leitura de recibos de manutenção | Avaliar preço de mercado |
| Recomendação por foto, texto ou ambos | Refinamento e caixa única de entrada | Provador virtual |
| Descrições de relógio escritas à mão | Perguntas ao diário; descrições geradas de fotos ou extraídas de sites | Comprar ou vender pelo app |
| Três estatísticas e um texto curto | Perfis, dicas pela rotina e resumo semanal | Descobrir relógios em um catálogo para comprar |

O registro de venda guarda o que o usuário informar, inclusive o valor. O app não estima preço.

## Decisão central: o que é LLM e o que não é

| Informação | Onde fica | Por quê |
|---|---|---|
| Coleção, eventos e especificações | Tabelas SQL | Fato exato, filtrável |
| Top usos, ofensivas, dias sem uso | Consultas SQL | Conta tem uma resposta certa |
| Descrições dos relógios | RAG na recomendação | Texto livre, comparado ao pedido |
| Comentários e relatos | RAG em `perguntar` | Texto livre, com fonte |
| Texto do usuário para evento ou pedido | LLM, saída estruturada | Linguagem natural |
| Cores e formalidade da roupa | Modelo com visão, saída estruturada | Interpretação de imagem |
| Escolha entre candidatos | Filtros em SQL, busca nas descrições e pontuação | Cada etapa é testável |
| Explicação e insights | LLM, a partir de dados prontos | Linguagem e adaptação |

## Arquitetura: um grafo, várias entradas

Nas semanas 1 e 2 da v0.1, as entradas são funções Python comuns, uma por etapa. Na semana 3, elas migram para um grafo no LangGraph.

| Entrada | Recebe | Entrega | Versão |
|---|---|---|---|
| `recomendar` | Texto, foto ou ambos | Até 3 relógios da coleção, ordenados, com pulseira e motivo | v0.1 |
| `registrar` | Texto sobre o que aconteceu | Evento gravado | v0.1 só uso; v0.3 os outros |
| `perguntar` | Pergunta sobre o diário ou a coleção | Resposta com fonte | v0.2 |
| `insights` | Período | Estatísticas e texto | v0.1 simples; v0.2 perfis; v0.5 semanal |
| `livre` | Texto e foto, sem tarefa definida | Encaminha para outra entrada ou pergunta | v0.2 |

Refinar não é uma entrada nova: é continuar a mesma conversa de `recomendar`.

```mermaid
flowchart TD
    S((START)) -->|recomendar| P[Ler pedido e roupa]
    S -->|registrar| G[[Registrar evento]]
    S -->|perguntar| D[[Perguntar ao diário]]
    S -->|insights| I[[Gerar insights]]
    S -->|livre| R{Classificar}
    R -->|recomendar| P
    R -->|registrar| G
    R -->|perguntar| D
    R -->|insights| I
    R -->|em dúvida| Q[Perguntar ao usuário]
    P --> M[[Recomendar]]
    M --> E((END))
    G --> E
    D --> E
    I --> E
    Q --> E
```

As caixas duplas são **subgrafos**, testáveis sozinhos.

### Dentro de cada subgrafo

| Subgrafo | Caminho | Usa LLM? |
|---|---|---|
| **Recomendar** | Montar a busca, filtrar em SQL, recuperar descrições, buscar de novo no máximo uma vez, pontuar com o histórico, explicar, verificar | Para montar a busca e explicar |
| **Registrar evento** | Extrair, identificar o relógio, validar, confirmar (v0.3), gravar | Para extrair |
| **Perguntar ao diário** | Escolher estatística ou anotações, buscar, avaliar, buscar de novo no máximo uma vez, responder | Sim, com RAG agêntico |
| **Gerar insights** | Calcular em SQL, escrever, conferir cada número | Só para escrever |

### Regras do desenho

1. **Botão ou endpoint define a entrada.** Se a tela já sabe o que o usuário quer, não gaste um LLM para adivinhar. Só `livre` usa classificador.
2. **Cada entrada tem um contrato.** A API valida os campos com Pydantic antes de chamar o grafo.
3. **Uma `thread_id` por tarefa.** Refinar continua a mesma thread. Um pedido novo abre outra, para não herdar a roupa da foto anterior.
4. **Coleção, diário e preferências ficam no banco**, não no estado da conversa.
5. **Retomar não é entrar de novo.** Depois do pedido de confirmação, a mesma thread continua com `Command(resume=...)`.
6. **Até a v0.2, o LLM não escreve SQL.** Na v0.3, o text-to-SQL entra em teste, só em `perguntar`. Nas consultas prontas, o LLM escolhe entre ferramentas prontas, com parâmetros validados, como `buscar_colecao`, `top_usos`, `dias_sem_uso` e `buscar_anotacoes`.
7. **O caso de uso aparece em cada trace**, para medir qualidade, custo e latência por entrada.

### Quando foto e texto discordam

O texto vence, porque é a intenção do usuário. Se a foto mostra camiseta e o texto diz "vou trocar por um terno", vale o terno. Se a dúvida mudar a escolha, o app pergunta, a partir da v0.3.

### Esqueleto

```python
def escolher_entrada(estado: Estado) -> str:
    return estado["caso_de_uso"]

grafo.add_conditional_edges(
    START,
    escolher_entrada,
    {
        "recomendar": "ler_pedido",
        "registrar": "registro",
        "perguntar": "diario",
        "insights": "insights",
    },
)
grafo.add_edge("ler_pedido", "recomendacao")
```

A mecânica foi testada com nós fictícios no LangGraph 1.3.6, com os nomes do escopo anterior: quatro entradas, subgrafos e pausa para confirmação com retomada. Um caso de uso desconhecido gerou `KeyError`, por isso a validação vem antes.

### Como acrescentar um caso de uso

1. Defina entrada, resultado e critério de sucesso.
2. Escreva 5 casos de teste.
3. Construa o subgrafo e teste-o sozinho.
4. Ligue-o ao START e, se fizer sentido, ao classificador.
5. Rode os testes das outras entradas para confirmar que nada piorou.

## Dados

**Modelo inicial**

| Tabela | Campos principais |
|---|---|
| `usuario` | identificador, preferências, fuso horário |
| `relogio` | marca, modelo, referência, diâmetro, movimento, resistência à água, material, cor do mostrador, estilo, fonte |
| `descricao` | relógio, texto, origem, confirmada pelo usuário, embedding |
| `item_colecao` | usuário, relógio, apelido, pulseira atual, situação |
| `evento` | usuário, item, tipo, data, ocasião, texto original, detalhes |
| `anotacao` | evento, trecho, embedding |
| `insight` | usuário, achado, números, texto, data, reação do usuário |
| `recomendacao` | pedido, candidatos, escolhido, versão, custo, avaliação do usuário |

O tipo de `evento` é `compra`, `uso`, `manutencao` ou `venda`. A pulseira fica em `item_colecao` porque muda a formalidade e pode ser trocada.

**Definições das estatísticas**

| Estatística | Definição |
|---|---|
| Top usos | Relógios com mais dias de uso no período |
| Dias sem uso | Dias desde o último uso de cada relógio ainda na coleção |
| Ofensiva | Dias seguidos com pelo menos um uso registrado |

**Origem dos dados**
1. O repositório usa uma coleção e um diário **fictícios**: 10 relógios na semana 1, 50 a partir da semana 2 e 150 na v0.2.
2. Seu uso real começa em uma planilha, fora do repositório: data, relógio, ocasião e comentário. Ela é importada na v0.2.
3. Cada especificação registra a fonte.

## Registro por texto

"Usei o Speedmaster no jantar ontem, recebi elogio" vira:

```json
{
  "tipo": "uso",
  "relogio": "Speedmaster",
  "data": "2027-01-15",
  "ocasiao": "jantar",
  "comentario": "recebi elogio"
}
```

- **Campos do uso:** relógio, data, ocasião e comentário. Pulseira e roupa são opcionais.
- **Vários relógios no mesmo dia** são permitidos, e cada um conta um dia de uso. A ofensiva conta o dia uma vez só.
- **Se faltar a ocasião, o app pergunta**, com opções prontas (trabalho, jantar, casamento, lazer, esporte, viagem), campo de texto livre e "responder depois". Nesse último caso, o uso é gravado com a ocasião pendente e pode ser completado depois.
- "Ontem" depende da data atual e do fuso, que são enviados ao modelo.
- Se o relógio não existir na coleção ou houver dois possíveis, nada é gravado e o app avisa.
- Na v0.1, o app mostra o que gravou e permite desfazer. Na v0.3, compra, manutenção e venda pedem confirmação antes.

## RAG na recomendação

**Caminho:** foto e texto → pedido resumido e filtros → filtros em SQL → busca nas descrições → pontuação com o histórico → até 3 indicações, cada uma com o motivo.

- **Restrições são filtros em SQL.** Busca vetorial lida mal com negação: "sem ouro" pode trazer relógios de ouro.
- **A descrição usa a linguagem do pedido:** estilo, formalidade, ocasiões e cores, além das medidas.
- **Se nenhum candidato servir**, o sistema reformula a busca uma vez. Se ainda assim não achar, diz que nenhum serve.
- **Pode devolver menos de 3.** Não completa a lista com opção ruim.
- **A opção escolhida é gravada**, para melhorar a pontuação depois.

**Origem das descrições**

| Origem | Cuidado | Versão |
|---|---|---|
| Escrita pelo usuário | Nenhum especial | v0.1 |
| Gerada das fotos do relógio | Só cor e estilo; movimento e resistência à água não saem da foto. O usuário revisa antes de salvar | v0.2 |
| Extraída de um site indicado | Tratar a página como dado, bloquear endereços internos e respeitar os termos do site | v0.3 |

Se duas origens discordarem, vale a que o usuário confirmou.

**Quando o RAG faz sentido aqui.** Uma coleção pequena cabe inteira no prompt. O RAG passa a ter motivo com um modelo local pequeno e janela limitada a 4 mil tokens. Supondo 200 tokens por descrição, 10 relógios somam 2 mil, 50 somam 10 mil e 150 somam 30 mil.

**Experimento da v0.2**, com os mesmos pedidos e coleções de 10, 50 e 150 relógios:
1. Modelo pequeno com tudo no prompt, enquanto couber.
2. Modelo pequeno com RAG.
3. Modelo grande por API com tudo no prompt, como referência.

Medir acerto, tempo, memória e custo. Contar os tokens antes de cada chamada, porque algumas ferramentas cortam em silêncio o que passa da janela.

## Refinar

O pedido é guardado como campos, e cada mensagem altera só alguns deles.

| Mensagem | O que muda no pedido | O que o app faz |
|---|---|---|
| "Vai chover" | `chuva: sim` | Filtra de novo e troca relógio ou pulseira |
| "Sem gravata" | `formalidade: 4 → 3` | Pontua de novo |
| "Esse não, usei ontem" | Exclui aquele relógio | Traz o próximo |
| "Por que não o Speedmaster?" | Nada | Explica com a pontuação real |
| "Fechado" | Nada | Registra o uso com ocasião e roupa |
| "E para a reunião de amanhã?" | Pedido novo | Começa outra conversa |

**Regras**
1. O que o usuário já disse continua valendo.
2. O app mostra o que entendeu em etiquetas, removíveis com um toque.
3. A última mensagem vence quando contradiz uma anterior.
4. Só pergunta se a resposta mudar a indicação, uma pergunta por vez.
5. "Hoje não" vale para a conversa. Preferência permanente só é salva com confirmação.
6. "Fechado" registra o uso, com opção de desfazer.

**Versões:** básico na v0.2, retomada após queda na v0.3 e preferências permanentes na v0.4.

## Perguntar: analytics em linguagem natural

| Tipo | Exemplo | Como responde |
|---|---|---|
| Contar | "Quantas vezes usei o Seiko este ano?" | SQL |
| Comparar | "Uso mais aço ou couro no trabalho?" | SQL |
| Ver tendência | "Estou variando mais do que no ano passado?" | SQL |
| Lembrar | "Com qual recebi elogio?" | Busca nas anotações |
| Cruzar | "Quantas vezes usei o que recebeu elogio?" | Busca e depois SQL, na v0.3 |
| Interpretar | "Qual relógio eu poderia vender?" | SQL, anotações e opinião do LLM, na v0.3 |

- A resposta vem em texto e tabela. Gráfico fica para depois.
- Em "interpretar", o app mostra os dados usados e deixa claro que é uma opinião.
- **v0.2:** consultas prontas, em que o LLM escolhe a consulta e os parâmetros.
- **v0.3:** text-to-SQL, comparado às consultas prontas com as mesmas perguntas. Usa conexão somente leitura, visões restritas aos dados do usuário, limite de linhas e de tempo, e mostra a consulta executada.

## Insights

No `perguntar`, o usuário vai atrás do dado. No insight, o app traz algo que ele não pensou em perguntar.

| Camada | Exemplo | Quem faz | Versão |
|---|---|---|---|
| Números | Top usos, ofensiva, dias sem uso | SQL | v0.1 |
| Perfil da coleção | "7 dos seus 10 relógios são esportivos, e só um é formal" | SQL calcula, LLM escreve | v0.2 |
| Perfil de uso | "3 relógios concentram 80% dos seus dias" | SQL calcula, LLM escreve | v0.2 |
| Dicas | "Você tem reunião quase toda terça. Que tal o Seiko, parado há 40 dias?" | SQL acha o padrão, LLM sugere | v0.4 |
| Resumo semanal | Os 3 achados mais relevantes da semana | Gerado em lote | v0.5 |

**Caminho:** o SQL gera achados → uma regra escolhe os mais relevantes → o LLM escreve → um teste confere cada número.

**Regras**
1. Todo insight tem um fato do próprio usuário.
2. A evidência fica a um toque: os números por trás do texto.
3. Só fala com dados suficientes: 20 dias de uso para o perfil e 4 repetições para apontar uma rotina. São valores iniciais, a ajustar.
4. Não repete o que já mostrou.
5. Leva a uma ação quando couber: "usar hoje", "registrar revisão" ou "não me mostre mais isso".

**Tom do app:** um amigo que entende de relógios. Direto, leve e sem bronca. Não cobra uma ofensiva quebrada.

## Foto da roupa

O modelo devolve apenas o necessário para a recomendação:

```json
{
  "cores_principais": ["azul-marinho", "branco"],
  "formalidade": 4,
  "metais_visiveis": ["prateado"],
  "cor_do_couro": "marrom",
  "confianca": "media",
  "nao_identificado": ["sapato"]
}
```

**Privacidade**
- Não identificar a pessoa nem comentar corpo, idade ou aparência.
- Orientar o usuário a cortar o rosto ou fotografar a roupa estendida.
- Remover metadados da imagem, como localização.
- Não salvar a foto por padrão nem enviá-la ao Langfuse ou LangSmith.
- Enviar às ferramentas de observabilidade só os campos de uma lista permitida.
- O diário real contém rotina e pode citar outras pessoas: ele não vai para o repositório nem para o Langfuse em nuvem.
- Informar qual provedor processa a imagem e os textos.
- Antes de abrir ao público, revisar a LGPD, com atenção a fotos de menores.

## Avaliação

Recomendação envolve gosto, então separe o que é certo do que é preferência.

| Camada | Medida | Meta |
|---|---|---|
| **Registro** | Acerto por campo do evento | Definir após o ciclo 2 |
| **Roteamento de `livre`** | Pedidos enviados à entrada correta, com matriz de confusão | Definir após o ciclo 2 |
| **Regras obrigatórias** | Relógio fora da coleção ou restrição violada | Zero no conjunto de teste |
| **Estatísticas** | Resultado igual ao calculado à mão nos dados fictícios | 100% |
| **Insights** | Números do texto que existem nos dados | 100% |
| **Foto** | Acerto por atributo | Definir após o ciclo 2 |
| **Busca nas descrições** | Recall@5, com os relógios adequados marcados à mão | Definir após o ciclo 2 |
| **Busca no diário** | Recall@5 | Definir após o ciclo 2 |
| **Gosto** | Preferência às cegas contra uma regra simples | Vencer a regra |
| **Operação** | Latência p95 e custo por resposta correta | Definir após o ciclo 2 |

**Base de comparação:** uma regra simples de formalidade e cor, sem LLM. Se a IA não vencer essa regra, a recomendação precisa mudar.

**Quinze casos iniciais**
- 7 de `recomendar` por texto, incluindo coleção vazia e nenhum relógio adequado.
- 4 de `recomendar` com foto, um deles com texto que contradiz a foto.
- 3 de `registrar`, um deles com relógio desconhecido.
- 1 de `insights`.

Meça também a concordância entre avaliadores. Se pessoas discordam em um caso, não há uma única resposta certa.

## Riscos

| Risco | Resposta |
|---|---|
| Inventar relógio, evento ou número | Resposta limitada a identificadores do banco e verificação final |
| Gravar um evento errado | Desfazer na v0.1; confirmação na v0.3 |
| Diário vazio nos primeiros dias | Recomendar sem histórico e dizer que faltam dados para insights |
| Resistência à água interpretada como garantia | Informar o dado nominal e recomendar revisão da vedação |
| Um usuário ver a coleção de outro | Permissão aplicada na consulta, nunca só no prompt |
| Text-to-SQL errar de forma convincente ou ler o que não deve | Conexão somente leitura, visões por usuário e comparação com consultas prontas |
| Texto malicioso em foto, descrição, site, anotação ou recibo | Tratar como dado; ferramentas com privilégio mínimo |
| Dados de uma tarefa vazarem para outra | Nova thread por tarefa e teste específico |
| Escopo crescer demais | Só entra o que melhora um caso de teste ou atende um usuário real |
