# WatchMe Concierge

Um app que registra a vida da sua coleção e usa esse histórico para recomendar relógios, responder perguntas e mostrar como você usa o que tem.

> **Status:** planejamento. Nada implementado ainda.

## O ciclo do produto

**registrar → entender → recomendar → usar → registrar de novo**

No centro fica o **diário de eventos**: compra, uso, manutenção e venda.

## O que ele vai fazer

- **Registrar por texto:** "Usei o Speedmaster no jantar ontem."
- **Recomendar por foto, texto ou ambos:** foto do terno e "quero algo discreto". Devolve até 3 opções, com o motivo de cada uma.
- **Refinar a conversa:** "E se chover?"
- **Perguntar, como um analytics em linguagem natural:** "Com qual relógio recebi elogio?", "Quantas vezes usei o Seiko este ano?"
- **Gerar insights:** estatísticas, perfil da coleção, perfil de uso e dicas.

## Princípios

1. Nunca dizer que o usuário tem um relógio que não está na coleção.
2. O SQL calcula; o LLM só escreve. Todo número de um texto precisa existir nos dados.
3. Toda recomendação explica o motivo e reconhece quando é questão de gosto.
4. A foto é descartada depois da análise, salvo autorização do usuário.
5. Nenhuma mudança entra sem passar pela avaliação.

## Documentos

- [Projeto](docs/PROJETO.md): escopo, arquitetura, dados e avaliação
- [Roteiro](docs/ROADMAP.md): entregas por ciclo

## Tecnologias previstas

Python com `uv`, FastAPI, Postgres com pgvector, LangGraph, Langfuse, Docker e modelos por API e locais.
