# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega

### Configure

![DIO Agent se apresentando](01-configure.jpg)

### Estudar

![Explicação de modelagem dimensional (esquema estrela) no Power BI](02-estudar.jpg)

### Praticar

![Dica para destravar o desafio da soma de 1 até N](03-praticar.jpg)

### Planejar

![Plano de estudos de 6 semanas para a Formação Power BI Analyst](04-planejar.jpg)

### Personalizar (extra)

Criei uma skill nova para o DIO Agent: **Aprender com o próprio trabalho**. Ela ajuda quem vem de uma área de negócio a aprender dados resolvendo um problema real do trabalho, com dados fictícios, e a transformar o projeto em uma apresentação para a equipe e em portfólio. A skill, o passo a passo para instalar e o prompt de teste estão em [`personalizacao/`](personalizacao/README.md).

![DIO Agent usando a skill Aprender com o próprio trabalho: começa pelo problema de negócio, uma pergunta por vez](05-personalizar.jpg)

### Como foi para você

Foi bem simples baixar e instalar o que eu precisava e entender os conceitos de harness e agent. Entendi que o agente pode nos auxiliar de forma segura, como uma assessoria de fato: em vez de dar a resposta direta, ele ajuda a formar um pensamento crítico. As respostas do agente foram realmente baseadas no que a DIO nos deu como premissa, e ele já está sendo muito útil.

Adaptações: usei o Google Antigravity com o modelo Gemini. No passo Estudar, troquei o conceito do exemplo por modelagem dimensional (esquema estrela) no Power BI, e no Planejar usei a minha Formação Power BI Analyst — o agente pediu a lista de módulos, que copiei da página da trilha.
