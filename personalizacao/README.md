# Como deixei o DIO Agent com a minha cara

Depois de fazer os quatro passos do desafio, fiquei com vontade de usar o agente no que eu faço de verdade. Trabalhei alguns anos com contratos e atendimento ao cliente em incorporadoras e estou migrando para a área de dados. O jeito que mais funciona para mim é pegar um problema do trabalho e resolver com a ferramenta que estou aprendendo.

O DIO Agent já explica conceitos, ajuda a destravar desafios e monta plano de estudos. Faltava um caminho que começasse por um problema do dia a dia. Então criei uma skill para isso e chamei de **Aprender com o próprio trabalho**.

## Como ela funciona

A ideia é o agente conversar como um colega mais experiente conversaria:

1. Pergunta qual é o problema e quem usa aquele número no dia a dia.
2. Ajuda a escrever a pergunta que o projeto vai responder.
3. Lembra que dado real de cliente ou da empresa não entra no projeto. A gente monta uma base inventada, com as mesmas colunas.
4. Mostra só o que eu preciso estudar para dar o primeiro passo e onde encontrar isso na DIO.
5. Divide o projeto em entregas pequenas.
6. Dá dicas quando eu travo, sem entregar a resposta.
7. Ajuda a montar uma apresentação curta para eu explicar o que fiz para a equipe.
8. No fim, ajuda a transformar tudo em um projeto para o GitHub.

O passo 7 foi o que eu mais fiz questão de colocar. Na minha experiência, a gente só aprende de verdade quando consegue explicar para outra pessoa. E é assim que o conhecimento sai de uma pessoa e chega no time.

Foi esse o caminho que segui no meu projeto de BI sobre a carteira de clientes de uma incorporadora.

## Para usar no seu DIO Agent

1. Copie a pasta `skills/learn-from-work` para dentro da pasta `skills/` do seu DIO Agent.
2. No `AGENTS.md`, acrescente esta linha na tabela da seção **Skills**:

```
| Aprender com o próprio trabalho | quer aprender dados resolvendo um problema real do trabalho, ou levar o que aprendeu para a equipe e o portfólio | `skills/learn-from-work/SKILL.md` |
```

3. Abra o agente de novo e mande o prompt abaixo.

## O teste que eu fiz

```
Trabalhei anos no atendimento de uma incorporadora e todo fechamento era a mesma coisa: cada área chegava com um número diferente de inadimplência. Queria aprender Power BI resolvendo isso. Por onde eu começo?
```

Na primeira resposta, ele organizou o caminho em passos curtos, lembrou que dado real não entra no projeto e terminou com uma pergunta só, sobre quem usava aquele número no fechamento:

![Primeira resposta do DIO Agent usando a skill](../05-personalizar.jpg)
