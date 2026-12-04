# Meu DIO Agent personalizado

O DIO Agent original ajuda a estudar, praticar e planejar. Faltava uma coisa que eu uso todo dia na minha transição para dados: **aprender resolvendo um problema real do trabalho**. Por isso criei a skill **Aprender com o próprio trabalho** (`learn-from-work`).

Ela transforma uma dor do dia a dia (um relatório que dá retrabalho, um número que não bate entre áreas) em um projeto de estudo. O mesmo projeto vira prática, uma apresentação curta para a equipe e uma peça de portfólio. Foi assim que nasceu o meu projeto de BI [Cada Janela é um Contrato](https://github.com/guilherme-nunes-a/cada-janela-um-contrato).

## O que a skill faz

| Etapa | O que o agente conduz |
|---|---|
| 1. Encontrar a dor | Qual decisão a equipe toma, qual número dá mais discussão, quem usa |
| 2. Pergunta de negócio | Uma frase com a pergunta e quem age com a resposta |
| 3. Proteger os dados | Nada de dado real: só a estrutura, com base fictícia (LGPD) |
| 4. Mapear o mínimo | O conceito necessário para a primeira entrega e onde estudar na DIO |
| 5. Planejar em entregas | Regra escrita, tratamento, painel e conferência, cada uma com critério de pronto |
| 6. Praticar | Tarefa e dicas graduais, sem resposta pronta |
| 7. Ensinar de volta | Roteiro de 10 minutos para apresentar à equipe (educação corporativa) |
| 8. Portfólio | O que vai para o README do GitHub |

Ela segue as regras do DIO Agent (uma pergunta por vez, sem resposta pronta, sem prometer vaga) e se apoia nas skills que já existem: `explain-concept`, `study-plan`, `unblock-challenge` e `portfolio-review`.

## Como instalar no seu DIO Agent

1. Copie a pasta `skills/learn-from-work` para dentro da pasta `skills/` do DIO Agent.
2. No `AGENTS.md` do DIO Agent, acrescente esta linha na tabela da seção **Skills**:

```
| Aprender com o próprio trabalho | quer aprender dados resolvendo um problema real do trabalho, ou levar o que aprendeu para a equipe e o portfólio | `skills/learn-from-work/SKILL.md` |
```

3. Abra o DIO Agent de novo no harness e teste com o prompt abaixo.

## Para testar

```
Trabalho no atendimento ao cliente de uma incorporadora.
Todo mês a inadimplência dá um número diferente para cada área.
Quero aprender Power BI resolvendo isso. Me ajuda a transformar em projeto de estudo?
```

O agente deve começar pelo problema de negócio, antes de abrir qualquer ferramenta, com uma pergunta por vez: quem usa o número e que decisão toma com ele. A proteção dos dados (só base fictícia) aparece antes de qualquer técnica.

![Primeira resposta do DIO Agent com a skill](../05-personalizar.jpg)
