# Ameaças à validade

Catálogo de consulta. Para cada falha: o que é, como reconhecer, e exemplos. Use para procurar; só entra na resposta a falha que, corrigida, mudaria a conclusão.

## Sumário

1. Falhas de seleção: sobrevivência, seleção, janela escolhida a dedo
2. Falhas de causa: confusão, causa invertida, regressão à média, sem linha de base
3. Falhas de medição: medida errada, lei de Goodhart, amostra pequena, múltiplas tentativas
4. Falhas de alcance: generalização, taxa-base ignorada, não reprodutível
5. Falhas de fonte: conflito de interesse, fonte que não diz o que citam
6. Evidência por domínio: negócio, estudos, código
7. Contas de sanidade

## 1. Falhas de seleção

**Sobrevivência.** Só vemos quem deu certo; os que tentaram igual e falharam não aparecem.
*Reconhecer:* a evidência são casos de sucesso, e ninguém informa quantos tentaram.
*Exemplos:* depoimentos de alunos de um curso; "todos os jogos de sucesso fizeram X" (os fracassados também fizeram?).

**Seleção.** O grupo observado já era diferente antes de qualquer intervenção.
*Reconhecer:* as pessoas escolheram entrar no grupo.
*Exemplos:* "quem usa a ferramenta fatura mais" (quem fatura mais é quem pode pagar a ferramenta); usuários que responderam à pesquisa são os mais engajados.

**Janela escolhida a dedo.** O período ou recorte foi definido depois de olhar os dados.
*Reconhecer:* datas quebradas e convenientes ("de março a maio"), gráfico que começa num vale.
*Exemplos:* "crescemos 200% no trimestre" partindo do pior mês; benchmark só no caso em que a biblioteca ganha.

## 2. Falhas de causa

**Confusão.** Um terceiro fator causa os dois fenômenos, ou causa o resultado no lugar do fator apontado.
*Reconhecer:* pergunte "o que mais mudou ao mesmo tempo?".
*Exemplos:* vendas subiram depois do novo site, e também era dezembro; o jogo ganhou jogadores depois da atualização, e um canal grande fez vídeo na mesma semana.

**Causa invertida.** B causa A, não o contrário.
*Exemplos:* "quem posta todo dia cresce" (quem está crescendo se anima a postar); "empresas com escritório bonito lucram mais".

**Regressão à média.** Depois de um resultado extremo, o seguinte tende a ser mais normal, com ou sem intervenção.
*Reconhecer:* a intervenção foi feita justamente no pior (ou melhor) momento.
*Exemplos:* "mudei o anúncio na pior semana e melhorou"; "troquei a estratégia depois do mês recorde e caiu".

**Sem linha de base.** Um número isolado, sem comparação.
*Reconhecer:* porcentagem sem o valor inicial; resultado sem o "quanto era antes" ou "quanto dá sem fazer nada".
*Exemplos:* "conversão de 3%" (a anterior era quanto? a do setor?); "a função leva 40 ms" (levava quanto?).

## 3. Falhas de medição

**Medida errada.** O número medido não é a coisa que interessa.
*Exemplos:* cliques em vez de vendas; curtidas em vez de clientes; linhas de código em vez de funcionalidade; tempo médio escondendo que 5% dos usuários esperam dez segundos.

**Lei de Goodhart.** Quando um número vira meta, as pessoas passam a otimizar o número e ele deixa de medir o que media.
*Exemplos:* cobertura de testes alta com testes que não verificam nada; visitas infladas por tráfego que não compra.

**Amostra pequena.** Com poucos casos, o acaso produz diferenças grandes.
*Reconhecer:* faça a conta em números absolutos. "Dobrou" de 3 para 6 é quase nada.
*Exemplos:* teste A/B com dezenas de visitas; "testei com 4 amigos e todos gostaram".

**Múltiplas tentativas.** Quem testa vinte coisas acha uma que "funciona" por acaso.
*Reconhecer:* muitas variações testadas e só a vencedora reportada; a hipótese apareceu depois dos dados.
*Exemplos:* dez criativos, um "ganhou"; olhar os dados por idade, cidade, horário e aparelho até achar um corte que dá diferença.

## 4. Falhas de alcance

**Generalização.** O resultado vale onde foi observado, não necessariamente no caso do usuário.
*Reconhecer:* compare público, país, época, tamanho, preço.
*Exemplos:* estratégia de empresa com milhões em anúncio aplicada a quem tem 50 reais por dia; estudo com universitários aplicado a crianças; desempenho num computador potente aplicado a celular de entrada.

**Taxa-base ignorada.** Julgar um caso sem perguntar com que frequência coisas daquele tipo acontecem.
*Exemplos:* "este jogo vai estourar porque é bom" (quantos jogos bons estouram?); "o sinal é típico de quem tem o problema" sem considerar quantos têm o sinal sem ter o problema.

**Não reprodutível.** Ninguém mais consegue obter o mesmo resultado, ou não há informação para tentar.
*Exemplos:* benchmark sem código nem configuração; "método" cujos passos concretos nunca são descritos; bug "corrigido" que nunca foi reproduzido antes da correção.

## 5. Falhas de fonte

**Conflito de interesse.** Quem afirma ganha se você acreditar. Não invalida a afirmação, mas pede evidência mais forte e de fora.
*Exemplos:* estudo pago pelo fabricante; comparação de ferramentas publicada por uma delas; afiliado recomendando produto.

**A fonte não diz o que citam.** O estudo existe, mas conclui outra coisa, ou algo mais fraco.
*Reconhecer:* sempre que possível, abra a fonte. Desconfie de "estudos mostram" sem link, de manchete mais forte que o resumo e de número arredondado demais.

## 6. Evidência por domínio

### Negócio e marketing

- Print de faturamento mostra receita, não lucro, e é de um dia ou mês escolhido.
- "Clientes satisfeitos" sem quantos são nem quantos saíram.
- Pesquisa de intenção ("você compraria?") superestima a compra real; evidência boa é pré-venda, lista de espera com pagamento ou venda de fato.
- Estudo de caso de terceiro: veja se o contexto (verba, público, época) se parece com o do usuário.
- A evidência mais forte que um negócio pequeno consegue barato: vender uma unidade antes de construir.

### Estudos e conteúdo

- Pergunte: é um estudo ou vários? Quantas pessoas? Havia grupo de comparação? Quem pagou?
- Resultado surpreendente e único merece menos confiança do que resultado sem graça e repetido.
- Vídeo ou thread que resume estudo costuma ser mais forte que o estudo. A unidade de análise é o estudo, não o resumo.
- Livro de negócios ou de hábito: os exemplos são escolhidos para caber na tese.

### Código e engenharia

- "Funciona na minha máquina" é um caso, num ambiente.
- Benchmark sério: várias execuções, descarta o aquecimento, reporta mediana e variação, usa entrada de tamanho real, compara no mesmo equipamento.
- Teste passando prova que aquele caso funciona, não que o código está certo. Pergunte o que os testes não cobrem.
- "Sem erro no log" não é "funcionando": o erro pode estar sendo engolido, ou o caminho nem foi executado.
- Correção de bug só está demonstrada quando o bug foi reproduzido antes, e deixou de acontecer depois, pelo mesmo procedimento.
- "É mais rápido/mais seguro/mais escalável" sem número e sem cenário é opinião.

## 7. Contas de sanidade

- **Unidades.** Por mês ou por ano? Receita ou lucro? Usuários ou sessões?
- **Ordem de grandeza.** Divida o resultado pelo que o gerou: faturamento por seguidor, venda por visita, tempo por item. O valor é possível?
- **Estimativa de baixo para cima.** Quantas pessoas veem, quantas clicam, quantas compram, a que preço. Multiplique e compare com o número afirmado.
- **Extremos.** O que a afirmação implica se levada ao limite? "Dobra todo mês" dá quanto em um ano?
- **Porcentagem sobre o quê.** "Aumento de 50%" de 2 para 3 e de 2 mil para 3 mil são notícias diferentes.
