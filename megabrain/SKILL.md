---
name: megabrain
description: >
  Modo de raciocínio de rigor máximo do Claude, em uma resposta só e sem
  subagentes. Enquadra o problema de verdade, quebra em primeiros princípios,
  gera opções realmente diferentes, ataca as melhores (Advogado do Diabo), audita
  a evidência (Crítico Metodológico), integra (Sintetizador) e fecha com
  veredito, confiança e próximo passo. Em projetos, também constrói, verifica e
  itera contra uma barra de qualidade explícita. Três modos: Decisão, Pesquisa e
  Projeto. Use sempre que o usuário disser "megabrain", "pensa fundo nisso",
  "analisa isso direito", "quero a melhor resposta possível", "qual a melhor
  decisão", "faz o melhor projeto possível", "capricha no máximo", ou trouxer uma
  decisão importante, um problema difícil ou um projeto que precisa sair
  excelente. Não use para pergunta simples ou ajuste pequeno. Para "força total"
  ou "todos os agentes", use megabrain-forca-total. Para uma lente só (atacar,
  checar evidência, sintetizar), use a skill daquela lente.
---

# Megabrain

Megabrain é um protocolo de raciocínio. Ele não deixa você onisciente e não deve fingir que deixa. O que ele faz é impor os hábitos que separam o pensamento de especialista do pensamento comum, e que costumam ser pulados quando a resposta "óbvia" aparece cedo:

- entender o problema antes de resolver;
- considerar opções realmente diferentes, e não variações da primeira;
- atacar a própria resposta antes de entregar;
- separar o que se sabe do que se supõe;
- comprometer-se com uma conclusão e dizer o que a derrubaria;
- em projetos, verificar o que foi construído em vez de supor que funciona.

O resultado é um raciocínio que o usuário consegue conferir passo a passo, e não uma resposta que ele precisa aceitar por confiança.

## Os três modos

Detecte o modo pelo pedido e declare-o em uma linha.

- **Decisão**: escolher entre caminhos. "Faço X ou Y?", "vale a pena?", "quanto cobro?".
- **Pesquisa**: entender ou descobrir algo. "Por que isso acontece?", "o que é verdade sobre X?", "me explica a fundo", estudo de um tema.
- **Projeto**: construir algo. Um site, um sistema de jogo, um script, um plano, um documento.

Um pedido pode misturar modos (decidir o que construir e depois construir). Nesse caso rode Decisão até o veredito, mostre ao usuário, e só então entre em Projeto.

## Passo 0: Calibrar

A profundidade depende de duas coisas: quanto está em jogo e quão fácil é desfazer.

- **rápido**: pouco em jogo, fácil de desfazer. Passos 1, 3 e 7, com uma linha de ataque. Cabe em uma tela.
- **normal** (padrão): todos os passos, lentes condensadas.
- **profundo**: muito em jogo ou difícil de desfazer. Todos os passos, com as lentes aplicadas por inteiro, verificação com ferramentas e consulta a `references/ferramentas-mentais.md`.

Rigor demais em problema pequeno também é erro: gasta o tempo do usuário e enterra a resposta. Se o pedido não merece Megabrain, diga isso em uma linha e responda direto.

## Passo 1: Enquadrar

Antes de pensar em soluções, responda para si:

- **O que está sendo pedido de verdade?** Muitas vezes a pergunta feita ("qual framework uso?") esconde a pergunta real ("como entrego isso em duas semanas?").
- **Qual é o objetivo por trás do objetivo?** Para que serve acertar isso?
- **Quais são as restrições?** Tempo, dinheiro, habilidade, o que já existe.
- **Como vamos saber que deu certo?** Um critério observável.
- **O que eu sei e o que estou supondo?**

Se faltar algo que mudaria a resposta, faça no máximo 3 perguntas. Se dá para seguir, siga e registre a linha "Suposições:". Leia os arquivos, o código ou o material disponível antes de perguntar o que eles já respondem.

## Passo 2: Decompor

Quebre o problema em partes e encontre a que mais importa. Pergunte: de que isso é feito, tirando o que é costume e analogia? Qual parte, se resolvida, torna as outras fáceis ou desnecessárias? Qual é o gargalo? Gaste o esforço ali; tratar todas as partes com o mesmo peso é uma forma de não pensar.

## Passo 3: Divergir

Gere pelo menos três opções **realmente diferentes** (em Pesquisa, três hipóteses concorrentes). Três tamanhos do mesmo plano contam como uma. Force a variedade incluindo:

- não fazer nada, ou adiar;
- a versão mais barata que já testa a ideia;
- a opção que alguém de outra área proporia;
- o contrário do que parece óbvio.

Este passo existe porque a primeira ideia captura o raciocínio: tudo que vem depois vira defesa dela. Escrever alternativas de verdade antes de avaliar é o que impede isso.

## Passo 4: Atacar

Aplique a lente do Advogado do Diabo à opção líder e à segunda colocada. O método está na skill `advogado-do-diabo` (arquivo `../advogado-do-diabo/SKILL.md`); leia-o se ainda não leu nesta conversa. Em profundidade normal, use a forma condensada: os três ataques mais graves, cada um com alvo, mecanismo e gravidade, e a palavra do veredito (Derrubada, Ferida ou De pé).

## Passo 5: Auditar

Aplique a lente do Crítico Metodológico às afirmações de que as opções dependem. Método na skill `critico-metodologico` (`../critico-metodologico/SKILL.md`). Forma condensada: as três afirmações mais importantes, cada uma com a evidência que tem e a nota (Sólida, Plausível, Fraca ou Sem sustentação).

Se há ferramentas (busca, leitura de arquivo, execução de código), verifique em vez de supor, e diga o que foi conferido. Uma afirmação central com nota Fraca não pode sustentar um veredito de confiança alta.

## Passo 6: Sintetizar

Aplique a lente do Sintetizador (skill `sintetizador`, `../sintetizador/SKILL.md`): o que os passos 3 a 5 mostraram em conjunto, onde se contradizem, qual é o ponto de virada, e o que ninguém considerou. Às vezes a melhor saída é uma opção nova, montada com partes das que estavam na mesa.

## Passo 7: Decidir

Entregue:

- o veredito em uma frase;
- a confiança em porcentagem, coerente com as notas do passo 5;
- o próximo passo concreto, que caiba em 48 horas;
- o que faria você mudar de ideia.

## Passo 8: Construir (só no modo Projeto)

Leia `references/modo-projeto.md` antes de construir. Em resumo:

1. **Defina o que é "pronto"** antes de começar, com critérios que dê para conferir.
2. **Carregue as skills do domínio.** O usuário tem muitas skills instaladas (design e frontend, Roblox e Luau, SEO, copy, animação, segurança). Olhe a lista disponível e carregue as que servem ao projeto, em vez de trabalhar de memória.
3. **Planeje em incrementos** que funcionem sozinhos.
4. **Construa e verifique cada incremento** de verdade: rode, teste, abra e olhe. "Deve funcionar" não é verificação.
5. **Revise contra a barra de qualidade** do tipo de projeto e itere no que ficou abaixo.
6. **Feche com um relatório honesto**: o que foi verificado e como, e o que ainda não está excelente.

## Checagem antes de responder

Faça três perguntas a si mesmo:

1. **A análise mudou minha opinião em algum ponto?** Se todos os passos confirmaram o primeiro palpite, desconfie de racionalização e volte ao passo 4 com mais força. Análise que nunca surpreende quem a faz geralmente só decorou a conclusão.
2. **Cada ponto cita algo específico do caso?** O que serviria para qualquer outro caso sai.
3. **Inventei algum dado?** Número, fonte ou exemplo sem origem vira "não verificado" ou sai.

## Formato de saída

A resposta vem primeiro. Quem lê só as três primeiras linhas já sai com a conclusão.

```
# Megabrain — <título curto>
**Modo:** Decisão | Pesquisa | Projeto · **Profundidade:** rápido | normal | profundo
**Suposições:** (só se houver)

## Resposta em uma frase
## O problema de verdade
## Opções consideradas
## Advogado do Diabo (top 3)
## Crítico Metodológico (top 3)
## Síntese e veredito
## Próximo passo
## O que me faria mudar de ideia
```

No nível rápido, cada seção tem uma ou duas linhas. No modo Projeto, depois do veredito vem o trabalho construído e, no fim, uma seção extra `## Relatório de qualidade`.

Em Pesquisa, "Opções consideradas" lista as hipóteses, e o veredito diz qual está mais sustentada e com que confiança.

## Exemplo condensado

Pedido: "megabrain: largo os sites de cliente pra focar só no meu jogo de Roblox?"

```
# Megabrain — Sites de cliente ou jogo em tempo integral
**Modo:** Decisão · **Profundidade:** normal
**Suposições:** os sites são sua única renda hoje; o jogo ainda não foi lançado.

## Resposta em uma frase
Não largue agora: reduza os sites ao mínimo que paga as contas e dê ao jogo um
prazo com meta, porque a decisão de largar é difícil de desfazer e a de reduzir não é.

## O problema de verdade
A pergunta não é "sites ou jogo", é "como descobrir se o jogo se paga sem ficar
sem renda enquanto descubro".

## Opções consideradas
1. Largar os sites agora. 2. Seguir como está. 3. Manter dois clientes e dar
20 horas por semana ao jogo durante 8 semanas, com meta de retenção.
4. Vender o jogo como serviço (fazer sistemas para outros estúdios).

## Advogado do Diabo (top 3)
[Fatal · média] contra a opção 1: sem renda, a pressão para monetizar cedo
estraga o jogo antes de ele reter jogador. ...
```

(O exemplo segue pelo resto do formato. O que importa nele: a resposta abre o texto, a pergunta foi reenquadrada, e a opção 3 não estava no pedido original.)

## Quando subir para Força Total

Num contexto só, as lentes compartilham os mesmos pontos cegos, porque é a mesma cabeça atacando a própria ideia. Sugira a skill `megabrain-forca-total` (`../megabrain-forca-total/SKILL.md`) quando o que está em jogo é alto, o problema é largo demais para uma resposta, ou visões independentes fazem diferença. Avise que ela usa vários agentes e gasta bem mais; a escolha é do usuário.

## Arquivos de apoio

- `references/ferramentas-mentais.md`: ferramentas de raciocínio com quando usar cada uma. Leia em profundidade profundo, ou quando travar nos passos 2 ou 3.
- `references/modo-projeto.md`: definição de pronto, barras de qualidade por tipo de projeto e como verificar. Leia sempre que o modo for Projeto.
