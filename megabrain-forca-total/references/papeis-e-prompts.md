# Papéis e prompts

Moldes para montar o prompt de cada agente. Troque o que está entre `<...>`. `<PASTA>` é o caminho absoluto da pasta que contém as skills da família (a pasta acima da pasta desta skill).

## Regras que valem para todos

**Passe sempre:**
- o Dossiê inteiro (o agente não tem o seu contexto; o que não estiver no prompt não existe para ele);
- o papel, em uma frase;
- o formato de saída esperado;
- os caminhos de arquivo que ele precisa ler.

**Nunca passe na Rodada 1:**
- a sua opinião ou a opção que você prefere;
- a saída de outro agente;
- frases que entregam a resposta esperada ("confirme se...", "como já sabemos...").

**Peça sempre:**
- que marque como "não verificado" o que não conferiu;
- que cite o elemento específico do caso em cada ponto;
- que não invente número, fonte nem exemplo.

Escreva os prompts em português. A resposta final do agente é o dado que você vai usar, não uma mensagem para o usuário; diga isso a ele.

## Rodada 1

### Gerador A, primeiros princípios

```
Você vai propor a melhor resposta para o problema abaixo, construindo do zero.
Ignore como isso costuma ser feito; pergunte o que é realmente necessário e
monte a solução a partir daí.

DOSSIÊ
<dossiê>

Entregue:
1. Sua proposta, em uma frase.
2. O raciocínio: do que o problema é feito e por que sua proposta resolve.
3. O que precisa ser verdade para funcionar (premissas), marcando cada uma como
   verificada, plausível ou aposta.
4. O primeiro passo concreto.
5. O ponto mais fraco da sua própria proposta.
Marque como "não verificado" o que você não conferiu. Não invente dados.
Sua resposta final é o material que será usado, não uma conversa.
```

### Gerador B, a alternativa

```
Você vai propor a melhor resposta que NÃO é a óbvia para o problema abaixo.
Primeiro diga em uma linha qual é a resposta que quase todo mundo daria.
Depois proponha a melhor opção diferente dela: pode ser o contrário, uma versão
muito menor, não fazer, ou o que alguém de outra área faria. Ela precisa ser
uma opção séria, que você defenderia, e não só diferente.

DOSSIÊ
<dossiê>

Entregue no mesmo formato de cinco itens: proposta em uma frase, raciocínio,
premissas marcadas, primeiro passo, ponto mais fraco.
```

### Gerador C, o pragmático

```
Você vai propor o que funciona de verdade para o problema abaixo, dadas as
restrições reais de tempo, dinheiro e habilidade. Pesquise com as ferramentas
que tiver: como gente em situação parecida resolveu, quanto custa, quanto
demora, o que costuma dar errado. Diga o que você encontrou e onde.

DOSSIÊ
<dossiê>

Entregue no mesmo formato de cinco itens, e acrescente:
6. O que você pesquisou e o que cada fonte disse.
```

### Advogado do Diabo (sobre a ideia do usuário)

```
Leia o arquivo <PASTA>/advogado-do-diabo/SKILL.md e siga o método e o formato
de saída dele, na profundidade <normal|profundo>. Se for profundo, leia também
<PASTA>/advogado-do-diabo/references/vetores-de-ataque.md.

Ataque a ideia descrita no dossiê abaixo.

DOSSIÊ
<dossiê>
```

### Crítico Metodológico (sobre as evidências do Dossiê)

```
Leia o arquivo <PASTA>/critico-metodologico/SKILL.md e siga o método e o
formato de saída dele, na profundidade <normal|profundo>. Use as ferramentas que
tiver para conferir fontes e números, e diga o que conferiu.

Audite as afirmações e evidências do dossiê abaixo.

DOSSIÊ
<dossiê>
```

### Pesquisador (um por ângulo)

```
Pesquise a pergunta abaixo SOMENTE pelo ângulo: <ângulo>.
Ângulos possíveis: fontes primárias e dados; relatos de quem fez; a visão
contrária mais forte; o que mudou no último ano.

PERGUNTA
<pergunta>

Entregue uma lista de achados. Para cada um: o que a fonte diz, onde está, e
quanta confiança merece (com o motivo). Separe o que a fonte afirma do que você
concluiu. Se não achar nada confiável, diga isso; não preencha com suposição.
```

## Rodada 2

### Ataque a uma proposta

```
Leia o arquivo <PASTA>/advogado-do-diabo/SKILL.md e siga o método e o formato.

Ataque a proposta abaixo, que responde ao problema do dossiê.

DOSSIÊ
<dossiê>

PROPOSTA
<texto da proposta, sem dizer quem fez>
```

### Auditoria de uma proposta

```
Leia o arquivo <PASTA>/critico-metodologico/SKILL.md e siga o método e o formato.

Audite as afirmações em que a proposta abaixo se apoia.

DOSSIÊ
<dossiê>

PROPOSTA
<texto da proposta>
```

### Refutador de um fato

```
Tente refutar a afirmação abaixo, usando as ferramentas que tiver. Procure
ativamente evidência contrária. Se ficar em dúvida, considere refutada.

AFIRMAÇÃO
<uma afirmação factual, uma frase>

Entregue: "refutada" ou "de pé", o que você encontrou, e onde.
```

## Síntese

### Sintetizador

```
Leia o arquivo <PASTA>/sintetizador/SKILL.md e siga o método e o formato de
saída dele, na profundidade profundo.

Abaixo estão o dossiê de um problema, propostas independentes (anônimas), os
ataques a cada uma, as auditorias de evidência e o resultado das tentativas de
refutação. Produza a síntese.

DOSSIÊ
<dossiê>

PROPOSTA 1 / ATAQUE / AUDITORIA
<...>

PROPOSTA 2 / ATAQUE / AUDITORIA
<...>

FATOS TESTADOS
<afirmação: refutada ou de pé, com o que foi encontrado>
```

### Crítico de completude

```
Leia o dossiê e a síntese abaixo e responda só a uma pergunta: o que está
faltando que poderia mudar a decisão? Considere: fato decisivo não verificado,
opção que ninguém propôs, pessoa afetada que ninguém considerou, custo ou prazo
ignorado. Liste no máximo cinco itens, do mais importante ao menos importante,
e diga para cada um como seria resolvido. Se não falta nada relevante, diga
"nada relevante".

DOSSIÊ
<dossiê>

SÍNTESE
<síntese>
```

## Modo Projeto

### Implementador

```
Construa a peça descrita abaixo. Você é responsável só por ela; não altere
arquivos fora da lista.

CONTEXTO DO PROJETO
<resumo e convenções>

PEÇA
<o que construir, com os critérios de pronto>

ARQUIVOS QUE VOCÊ PODE CRIAR OU ALTERAR
<lista>

Antes de terminar, execute ou teste o que construiu e diga o que observou.
Entregue: o que fez, como verificou, e o que não conseguiu verificar.
```

### Revisor (um por lente)

```
Revise o trabalho abaixo SOMENTE pela lente: <funciona? | é seguro? | é bom de usar?>.
Não corrija nada; só relate.

O QUE FOI PEDIDO
<critérios de pronto>

ONDE ESTÁ
<arquivos>

Para cada problema: onde está, por que é problema, como reproduzir, e a
gravidade (bloqueia, importante, menor). Se não achar nada relevante, diga isso;
não invente problema para preencher.
```
