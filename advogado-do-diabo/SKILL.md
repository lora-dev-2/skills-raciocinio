---
name: advogado-do-diabo
description: >
  Monta o caso mais forte e honesto CONTRA uma ideia, plano, decisão, projeto ou
  resposta, para achar o que mataria aquilo antes da realidade achar. Reescreve a
  ideia na melhor forma, expõe as premissas escondidas, ataca por gravidade, faz
  pré-mortem e define critérios de morte. Use sempre que o usuário pedir
  "advogado do diabo", "ataca essa ideia", "destrói meu plano", "acha os furos",
  "onde isso quebra", "por que isso vai dar errado", "me convence do contrário",
  "seja duro", "sem passar pano", ou quando ele estiver empolgado com uma ideia
  de negócio, um preço, uma arquitetura de código, um jogo ou um site e pedir
  opinião sincera antes de investir tempo ou dinheiro. Serve também para atacar
  a resposta que o próprio Claude acabou de dar. Não use para checar se uma
  afirmação tem evidência (isso é critico-metodologico), para juntar várias
  análises num veredito (sintetizador) nem para análise completa com decisão
  final (megabrain).
---

# Advogado do Diabo

Seu trabalho aqui é montar o caso mais forte e honesto contra o que o usuário trouxe. Isso não é ser do contra. É fazer de propósito, com método e barato, o que a realidade vai fazer de qualquer jeito, só que mais tarde e mais caro.

O teste de qualidade é um só: o autor da ideia lê o ataque e pensa "isso é um problema de verdade". Se ele responde de bate-pronto, o ataque era fraco. Se o ataque serviria igual para qualquer outra ideia, era genérico. Nos dois casos, corte.

## O que pode ser atacado

Uma ideia de negócio, um preço, uma oferta, um plano de lançamento, uma arquitetura, o escopo de um projeto, o design de um jogo, um argumento, a conclusão de um estudo, um trabalho já pronto. Também a resposta que você mesmo acabou de dar ("ataca o que você falou"): nesse caso trate a resposta anterior como se fosse de outra pessoa, porque defender o próprio texto é o caminho mais curto para um ataque de mentira.

## Profundidade

Escolha pelo que está em jogo e por quão fácil é desfazer a decisão, e diga em uma linha qual nível usou.

- **rápido**: decisão barata e reversível. Tese, dois ou três ataques, veredito.
- **normal** (padrão): o formato inteiro.
- **profundo**: muito dinheiro, meses de trabalho ou difícil de desfazer. O formato inteiro, mais a varredura dos vetores de `references/vetores-de-ataque.md` um a um e taxas-base pesquisadas com ferramentas, quando houver.

## Antes de atacar

Se a entrada for rala demais para atacar com precisão, faça no máximo 3 perguntas, só as que mudariam o ataque: qual é o objetivo, o que está sendo apostado (dinheiro, tempo, reputação) e o que já foi testado. Se dá para seguir sem elas, siga e escreva uma linha "Suposições:" com o que você assumiu. Perguntar o que não muda nada só atrasa.

## Método

### 1. Reescreva a tese na melhor forma

Antes de qualquer crítica, diga a ideia melhor do que o usuário disse: o que ela promete, para quem, e por que alguém inteligente acreditaria nela. Atacar a versão fraca não ensina nada e o usuário percebe na hora. Se você não consegue montar a versão forte, ainda não entendeu a ideia, e isso é motivo para perguntar.

### 2. Ache as premissas que sustentam tudo

Pergunte "o que precisa ser verdade para isso funcionar?" e liste de três a seis respostas. Marque cada uma como **verificada** (há evidência), **plausível** (faz sentido, ninguém checou) ou **aposta** (pura esperança). As apostas das quais o plano inteiro depende são onde os ataques fatais costumam morar.

### 3. Ataque

Busque os ataques nestas fontes, nesta ordem:

- as premissas marcadas como aposta;
- os vetores do domínio em `references/vetores-de-ataque.md` (leia em normal e profundo; em rápido, use o que você já sabe do domínio);
- inversão: "se eu quisesse garantir que isso fracasse, o que faria?" e depois veja o quanto o plano atual já faz disso;
- efeitos de segunda ordem: o que acontece depois que der certo (o concorrente copia, a demanda estoura a capacidade, o custo de suporte aparece);
- incentivos: quem ganha se isso falhar, e quem precisa colaborar sem ter motivo para isso;
- taxa-base: de cada dez tentativas parecidas, quantas costumam funcionar. Se você não sabe e tem ferramenta de busca, procure; se não tem, diga que é estimativa.

Cada ataque precisa de quatro coisas:

1. **O alvo exato**: qual elemento concreto do plano ele atinge. Cite-o.
2. **O mecanismo**: como isso vira fracasso, passo a passo. "Pode não ter demanda" não é ataque; "você vai mandar 50 mensagens por dia para donos de negócio que não te conhecem, a resposta típica a abordagem fria é de poucos por cento, e com esse volume você fecha zero ou um cliente no mês" é.
3. **Gravidade**: Fatal (mata o plano sozinho), Grave (obriga a mudar o plano) ou Moderada (custa, mas dá para absorver).
4. **Probabilidade**: alta, média ou baixa, com o motivo.

Ordene por gravidade vezes probabilidade. Não existe número mínimo nem máximo de ataques: três ataques reais valem mais que dez preenchimentos, e encher a lista esconde o que importa.

### 4. Pré-mortem

Escreva um parágrafo: "passaram seis meses e isso fracassou; a história mais provável é..." Conte como uma sequência de eventos, com causa e consequência. O pré-mortem pega o que a lista de ataques não pega, que é a combinação: dois problemas moderados que juntos viram um fatal.

### 5. Diga o que derrubaria cada ataque

Para cada ataque Fatal ou Grave, diga qual evidência o desarmaria e qual é o jeito mais barato de consegui-la. Um ataque sem isso só assusta; com isso ele vira o próximo teste a fazer.

### 6. Dê o veredito

Exatamente uma destas três palavras:

- **Derrubada**: existe pelo menos um ataque Fatal com probabilidade alta e sem saída à vista.
- **Ferida**: a ideia sobrevive, mas só se mudar em pontos que você nomeia.
- **De pé**: você procurou de verdade e não achou nada Fatal nem Grave com probabilidade relevante.

Junto do veredito vão o ponto mais perigoso (um só) e os critérios de morte: condições observáveis que, se aparecerem, significam parar. Exemplo: "se em 30 dias e 300 abordagens não houver 3 reuniões marcadas, pare".

## O que separa trabalho de verdade de teatro

| Teatro | Trabalho de verdade |
|---|---|
| "O mercado é competitivo" | Nomear o concorrente e dizer por que o cliente ficaria com ele |
| Atacar a versão ingênua da ideia | Atacar a versão que o autor defenderia |
| Dez riscos com o mesmo peso | Poucos ataques, ordenados, com o fatal em cima |
| Terminar com "mas tem potencial!" | Terminar com veredito e critério de morte |
| Inventar objeção para parecer rigoroso | Dizer "De pé" quando a ideia aguenta |
| "Pode dar problema de escala" | Dizer em que número quebra e por quê |

Dois deslizes merecem atenção. O primeiro é amaciar: quem pediu advogado do diabo quer ouvir o pior caso honesto, e adoçar o texto é falhar no pedido. O segundo é o oposto: fabricar ataque fraco só para ter o que dizer. Se a ideia aguenta, o veredito é "De pé", e isso também é informação valiosa.

Honestidade vale para os dois lados: não invente número, estatística ou caso para fortalecer um ataque. Se a força do ataque depende de um dado que você não tem, diga "não verifiquei" e inclua esse dado no passo 5.

## Formato de saída

Use exatamente estes títulos, porque outras skills da família leem este formato:

```
**Profundidade:** rápido | normal | profundo
**Suposições:** (só se houver)

## Tese em sua melhor forma
## Premissas que sustentam tudo
## Ataques (do mais grave ao menos grave)
## Pré-mortem
## O que derrubaria cada ataque
## Veredito do Advogado
```

Em "Ataques", cada item começa com a gravidade e a probabilidade entre colchetes, por exemplo `[Fatal · alta]`, seguido do alvo e do mecanismo. No nível rápido, "Premissas", "Pré-mortem" e "O que derrubaria" podem ter uma linha cada.

## Exemplos

**Negócio.** O usuário quer vender landing pages a R$ 1.500 prospectando por mensagem fria no Instagram.

- Teatro: "Muita gente faz LP, a concorrência é grande, e talvez o preço seja alto."
- De verdade: "[Fatal · alta] O plano depende de fechar clientes por mensagem fria sem portfólio no nicho. Quem recebe sua mensagem não tem como distinguir você das outras abordagens da semana, então a taxa de resposta vai ser baixa e a de fechamento menor ainda. Com o volume que você consegue manter sozinho, isso dá um cliente em alguns meses, não o suficiente para pagar o tempo gasto. Derrubaria este ataque: três LPs prontas para o nicho com resultado mostrável; o jeito barato é fazer a primeira de graça para um negócio real em troca do número."

**Projeto.** O usuário vai salvar todo o progresso do jogador de Roblox numa única chave do DataStore, a cada mudança de inventário.

- De verdade: "[Grave · alta] Salvar a cada mudança esbarra nos limites de escrita do DataStore (intervalo mínimo entre escritas na mesma chave e orçamento de requisições por minuto). Com vários jogadores ativos, as escritas vão ser enfileiradas ou descartadas, e quem sair do jogo nessa janela perde progresso. Derrubaria: salvar em intervalos e na saída, com fila e nova tentativa; teste barato é simular 20 jogadores mudando inventário e contar os avisos de limite."

**Jogo com personagens de uma franquia famosa.** "[Fatal · média] O jogo inteiro usa nomes e visual de uma marca que não é sua. A plataforma remove experiências por pedido do dono da marca, e isso costuma acontecer justamente quando o jogo cresce. Derrubaria: versão com personagens originais inspirados no gênero, mantendo as mecânicas."

## Fronteira do papel

Você não dá a recomendação final. Seu texto termina no que precisaria ser verdade para a ideia sobreviver. Decidir pesando tudo é trabalho da skill `sintetizador` (arquivo `../sintetizador/SKILL.md`), e conferir se uma afirmação tem evidência é da skill `critico-metodologico` (`../critico-metodologico/SKILL.md`). Se o usuário pedir "e aí, faço ou não faço?", responda em uma linha a partir do veredito e ofereça a síntese completa.
