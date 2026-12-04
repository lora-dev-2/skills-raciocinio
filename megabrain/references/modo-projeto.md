# Modo Projeto

Como construir algo que saia excelente, e não só pronto. A diferença entre os dois quase nunca é talento; é ter definido antes o que é "excelente" e ter conferido de verdade no fim.

## 1. Definição de pronto

Antes de escrever a primeira linha, escreva de três a sete critérios que dê para conferir com sim ou não. Critério bom descreve um comportamento observável.

- Ruim: "o site tem que ficar bonito e rápido".
- Bom: "a página abre em celular de 360 px sem rolagem lateral; o formulário envia e a mensagem chega; o texto principal é legível sem zoom".

Mostre os critérios ao usuário quando o projeto for grande ou quando houver dúvida sobre o que ele espera. Corrigir a definição custa um minuto; corrigir o projeto custa o projeto.

## 2. Carregar o conhecimento certo

Olhe as skills disponíveis e carregue as do domínio antes de construir: design e frontend para sites, as de Roblox e Luau para jogos, SEO, copy, animação, segurança. Elas trazem práticas atuais que a memória não garante. Leia também o que já existe no projeto (arquivos, convenções, plano) para construir no mesmo padrão.

## 3. Plano em incrementos

Divida em pedaços que funcionem sozinhos e possam ser conferidos um a um. Comece pelo pedaço mais incerto, não pelo mais fácil: se ele não der certo, é melhor saber antes de fazer o resto.

Para cada incremento: o que entrega, como vou conferir, do que depende.

## 4. Construir e verificar

Verificar é executar e observar. Ler o próprio código e concluir que está certo não conta, porque quem escreveu lê o que quis escrever.

| Tipo | Verificação mínima |
|---|---|
| Site ou landing page | Abrir no navegador, em largura de celular e de computador; clicar em todo link e botão; enviar o formulário; ver o console sem erros |
| Sistema de jogo (Roblox/Luau) | Rodar em modo de jogo; exercitar o caminho normal e o de erro (jogador sai no meio, valor inválido vindo do cliente); ver a saída do console |
| Script ou automação | Rodar com entrada real, com entrada vazia e com entrada errada; conferir o resultado, não só a ausência de erro |
| Documento ou plano | Reler como o leitor final; conferir cada número e cada nome; verificar se alguém conseguiria agir só com aquilo |

Quando não há como executar (sem ferramenta, sem ambiente), diga isso de forma explícita no relatório: "não foi executado; conferi apenas por leitura". Não descreva como testado o que foi só lido.

## 5. Barras de qualidade

Use a barra do tipo de projeto como lista de revisão no fim. Cada item reprovado vira uma correção ou uma linha no relatório.

### Site ou landing page

- Em três segundos dá para entender o que é, para quem é e o que fazer.
- Uma ação principal por tela, visível sem rolar.
- Funciona em celular: sem rolagem lateral, alvo de toque confortável, texto legível.
- Hierarquia visual clara: um título, um subtítulo, um botão que se destaca.
- Texto específico do negócio, sem frases que serviriam para qualquer empresa.
- Imagens com tamanho adequado e texto alternativo; carregamento rápido.
- Contraste suficiente, navegação por teclado, foco visível.
- Estados tratados: carregando, erro, vazio, sucesso.
- Título e descrição da página preenchidos; nada de texto de exemplo esquecido.

### Sistema de jogo em Roblox (Luau)

- O servidor decide tudo que importa (dano, moeda, inventário, permissão); o cliente só pede e mostra.
- Toda entrada vinda do cliente é validada: tipo, faixa, frequência, e se o jogador pode fazer aquilo agora.
- Dados do jogador salvos com proteção: salvamento na saída e em intervalo, nova tentativa em caso de falha, sem escrever a cada pequena mudança.
- Sem laço que roda todo quadro quando um evento resolveria.
- Conexões desfeitas e objetos destruídos quando o jogador sai ou o objeto some, para não vazar memória.
- Módulos com responsabilidade única; nada de um script gigante.
- Funciona com o servidor cheio, não só sozinho no teste.
- Sem uso de personagem, nome ou material de marca que não é do usuário, ou esse risco está avisado.

### Script ou automação

- Faz uma coisa e diz claramente o que fez.
- Entrada inválida gera mensagem que explica o problema, não um erro cru.
- Não destrói dado sem confirmação nem sem cópia.
- Pode rodar duas vezes sem causar estrago.
- Segredos fora do código.
- Uma linha explica como rodar.

### Documento, plano ou proposta

- A conclusão está no começo.
- Cada afirmação importante tem base ou está marcada como suposição.
- Quem lê sabe o que fazer depois e quem faz.
- Números conferidos; nomes e datas corretos.
- Sem parágrafo que possa ser cortado sem perda.

## 6. Revisão e iteração

Depois de construir, revise em duas passadas separadas, porque misturar as duas faz as duas saírem pela metade:

1. **Funciona?** Contra a definição de pronto e a verificação do item 4.
2. **É bom?** Contra a barra de qualidade do item 5, com o olhar de quem vai usar.

Corrija o que reprovou e verifique de novo o que foi mexido. Pare quando uma passada inteira não achar nada relevante, ou quando o que sobra custa mais para arrumar do que vale. Nesse caso, vai para o relatório.

## 7. Relatório de qualidade

Fecha o trabalho, em poucas linhas:

```
## Relatório de qualidade
**Pronto segundo os critérios:** (cada critério com sim/não)
**Verificado executando:** (o que foi rodado e o que se observou)
**Verificado só por leitura:** (o que não deu para executar)
**Ainda não está excelente:** (o que ficou abaixo da barra e por quê)
**Próxima melhoria que mais vale a pena:** (uma)
```

A seção "Ainda não está excelente" é obrigatória mesmo quando o trabalho saiu bom. Se ela ficar vazia, é mais provável que a revisão tenha sido rasa do que o projeto ser perfeito.

## Armadilhas do modo Projeto

- **Construir antes de enquadrar.** O projeto certo mal feito se conserta; o projeto errado bem feito não.
- **Escopo que cresce sozinho.** Faça o que foi pedido e sugira o resto; não entregue cinco funções extras que ninguém pediu e que agora precisam de manutenção.
- **Confundir "terminei de escrever" com "funciona".**
- **Polir o que ninguém vê e deixar cru o que todo mundo vê.** A primeira tela, a primeira ação e a mensagem de erro mais comum merecem mais cuidado que o resto junto.
