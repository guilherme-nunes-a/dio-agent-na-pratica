# DIO Agent na Prática

Minha entrega do desafio da formação "IA na Prática", da [DIO](https://dio.me). Fiz as quatro etapas e, no Estudar e no Planejar, usei dúvidas reais dos meus estudos de Power BI. Como extra, criei uma skill para o agente: **Aprender com o próprio trabalho** ([`personalizacao/`](personalizacao/README.md)), que monta o estudo a partir de um problema do dia a dia.

## Minha entrega

### Configure

![Primeira conversa: o DIO Agent se apresenta e pergunta o que estou estudando](01-configure.jpg)

### Estudar

![Explicação do esquema estrela no Power BI com o exemplo de uma planilha de vendas](02-estudar.jpg)

### Praticar

![O agente aponta a linha do erro no desafio da soma de 1 até N e devolve uma pergunta](03-praticar.jpg)

### Planejar

![Plano de estudos para a Formação Power BI Analyst, com 2 horas por dia](04-planejar.jpg)

### Personalizar (extra)

Quis ir um pouco além do desafio e deixar o agente mais útil para a minha rotina. Criei uma skill nova, a **Aprender com o próprio trabalho**. Ela parte de um problema do trabalho (no meu teste, a inadimplência que cada área fechava com um número diferente) e vai montando o estudo em cima dele. Contei como fiz e como instalar em [`personalizacao/`](personalizacao/README.md).

![Primeira resposta do DIO Agent usando a skill Aprender com o próprio trabalho](05-personalizar.jpg)

### Como foi para você

Comecei sem saber direito o que era um harness. Instalei o Google Antigravity, usei o Gemini, abri a pasta do DIO Agent e mandei um oi. Ele se apresentou como mentor e já quis saber qual desafio eu estava fazendo e o que eu sabia do assunto. Foi simples de instalar, e deu para entender na prática a diferença entre o harness, que é o programa, e o agente, que são as instruções que ele segue.

No Estudar, troquei o exemplo por uma dúvida que eu tinha de verdade: o esquema estrela no Power BI. O exemplo da planilha de vendas, com o nome do cliente se repetindo 50 vezes, foi o que me fez entender por que separar fato e dimensão.

No Praticar, colei o código do jeito que estava no editor. Ele não me deu a correção: mostrou a linha do problema, simulou as voltas do laço e me devolveu uma pergunta. Tive que pensar no erro em vez de copiar a resposta.

No Planejar, contei o meu prazo e quanto tempo tenho por dia. Ele mesmo abriu a página da Formação Power BI Analyst na DIO para ver os módulos e montou um cronograma de 6 a 7 semanas, já contando os feriados de fim de ano.

Depois quis ir além e criei uma skill para usar o agente no meu dia a dia, partindo de um problema do trabalho. Contei como fiz em [`personalizacao/`](personalizacao/README.md).

O que levo disso: o agente funciona como uma assessoria de verdade. Ele ajuda a pensar em vez de entregar tudo pronto, e as respostas seguiram o que a DIO propõe para o desafio.

---

## Sobre o desafio

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

### Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção Minha entrega e entregue o link da sua cópia na DIO.

### 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

### 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

### 3. Praticar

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

### 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

### Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```
