---
name: megabrain-forca-total
description: >
  Versão multiagente e pesada do Megabrain: vários agentes em paralelo, cada um
  em contexto separado (geradores de proposta, Advogado do Diabo, Crítico
  Metodológico), depois interrogatório cruzado, verificação dos fatos decisivos
  e um Sintetizador que fecha o veredito. Em projetos, também constrói com
  implementadores e revisores em paralelo. Gasta muito mais tokens e tempo que o
  megabrain comum. Use somente quando o usuário pedir de forma explícita:
  "megabrain força total", "força total", "forca total", "modo máximo", "usa
  todos os agentes", "solta os agentes nisso", "análise com vários agentes",
  "quero o megabrain completo". Não use por iniciativa própria, nem para
  pergunta simples, nem quando o usuário disse só "megabrain" (aí é a skill
  megabrain, em uma resposta só). Se o usuário pedir em inglês "council this" ou
  "pressure-test this", é a skill llm-council.
---

# Megabrain Força Total

O Megabrain comum roda as lentes num contexto só, e por isso elas compartilham pontos cegos: é a mesma cabeça propondo, atacando e julgando. Aqui cada papel roda em um agente separado, que não vê os outros nem a sua opinião. É dessa independência que vem o ganho; mais agentes olhando a mesma coisa do mesmo jeito não acrescentam nada.

Isso custa caro. Trate o limite de uso do usuário como dinheiro dele.

## Antes de rodar: escala e confirmação

| Escala | Agentes | O que roda |
|---|---|---|
| **econômico** | cerca de 5 | Dois geradores, Advogado, Crítico, Sintetizador. Você mesmo faz o interrogatório cruzado. |
| **padrão** | 8 a 12 | Rodada 1 completa, Rodada 2, Sintetizador e crítico de completude. |
| **máximo** | 20 a 30 | Padrão, mais pesquisadores, três refutadores por fato decisivo e rodada extra. |

Antes de lançar qualquer agente, diga em uma linha a escala, o número aproximado de agentes e que isso consome bastante do limite, e espere o "pode". Pule a confirmação só se o usuário já disse a escala no pedido ("força total máximo", "pode gastar"). Se ele não disse a escala, proponha **econômico** para decisões comuns e **padrão** quando há muito em jogo.

Se esta skill foi carregada sem o usuário ter pedido força total com clareza, pare e pergunte se ele quer isto ou o `megabrain` comum.

## Os três modos

Os mesmos do Megabrain: **Decisão**, **Pesquisa** e **Projeto**. As definições estão na skill `megabrain` (arquivo `../megabrain/SKILL.md`).

## Processo

### 1. Enquadrar (você, sem agentes)

Faça os passos 0 a 2 do Megabrain (calibrar, enquadrar, decompor). Faça no máximo 3 perguntas ao usuário se algo que mudaria a análise estiver faltando. Leia os arquivos e materiais citados.

Depois escreva o **Dossiê do problema**, que todos os agentes vão receber:

- a pergunta, em uma frase;
- o contexto e as restrições;
- a ideia do usuário, se ele chegou com uma, nas palavras dele;
- os materiais e os caminhos de arquivo relevantes;
- como vamos saber que deu certo;
- o que é fato e o que é suposição.

O Dossiê **não contém a sua opinião** nem a sua opção preferida. Se você escreve "acho que o melhor é X", todos os agentes partem de X e a independência acaba antes de começar. Esse é o erro mais fácil de cometer aqui.

### 2. Rodada 1: independentes, em paralelo

Cada agente recebe o Dossiê e o seu papel. Nenhum vê os outros. Os moldes de prompt estão em `references/papeis-e-prompts.md`; leia antes de lançar.

- **Gerador A, primeiros princípios**: a melhor resposta construída do zero.
- **Gerador B, a alternativa**: a melhor opção que não é a óbvia.
- **Gerador C, o pragmático** (padrão e máximo): o que funciona de verdade com as restrições dadas, pesquisando com ferramentas.
- **Advogado do Diabo**, quando o usuário chegou com uma ideia: segue a skill `advogado-do-diabo` (`../advogado-do-diabo/SKILL.md`).
- **Crítico Metodológico**, sobre as afirmações e evidências do Dossiê: segue a skill `critico-metodologico` (`../critico-metodologico/SKILL.md`).
- **Pesquisadores** (modo Pesquisa, ou escala máximo): cada um busca de um jeito diferente, por tipo de fonte, por período, pela visão contrária.

### 3. Rodada 2: interrogatório cruzado

Agora as propostas se encontram com as lentes:

- um Advogado ataca cada proposta dos geradores;
- um Crítico audita as afirmações em que as propostas se apoiam;
- para os fatos de que a decisão depende, um agente tenta **refutar** cada um, usando ferramentas. No máximo, três refutadores por fato, e o fato só fica de pé se a maioria não conseguir derrubá-lo.

No econômico, você faz esta rodada sozinho, lendo as saídas lado a lado.

### 4. Síntese

Um agente Sintetizador recebe tudo e segue a skill `sintetizador` (`../sintetizador/SKILL.md`). As propostas vão **anônimas** (Proposta 1, 2, 3), sem dizer qual gerador fez qual, para que ele pese o conteúdo e não a origem.

### 5. Checagem de completude (padrão e máximo)

Um último agente lê a síntese e responde só a isto: o que está faltando? Fato não verificado, opção não considerada, pessoa afetada esquecida. Se aparecer algo relevante para a decisão, rode mais uma rodada dirigida àquilo. No máximo duas rodadas extras; depois disso, o que faltar vai declarado no relatório.

### 6. Entrega

Você apresenta o resultado no formato abaixo, com a resposta primeiro. Leia a síntese com espírito crítico antes de repassar: você é responsável pelo que entrega, e um agente pode ter errado. Se discordar da síntese, diga onde e por quê.

Quando há sistema de arquivos, salve o relatório completo (Dossiê, saídas dos agentes e síntese) como `megabrain-relatorio-<assunto>.md` na pasta de trabalho, e diga onde ficou. Não salve se o usuário pediu para não criar arquivos.

### 7. Modo Projeto: construir

Só depois de o usuário aprovar o plano que saiu da síntese. Esse ponto de parada é de verdade: construir em paralelo a coisa errada é o jeito mais caro de errar.

1. Carregue as skills do domínio (design, Roblox e Luau, SEO, copy, segurança).
2. Divida o trabalho em peças que não tocam os mesmos arquivos e dê cada uma a um implementador. Peças que dependem uma da outra vão em sequência.
3. Revisores com lentes diferentes (funciona? é seguro? é bom de usar?) examinam o resultado. Cada achado é conferido antes de virar correção.
4. Corrija e revise de novo, até duas rodadas seguidas não acharem nada novo.
5. Verifique executando de verdade, conforme `../megabrain/references/modo-projeto.md`, e feche com o Relatório de qualidade descrito lá.

## Como executar os agentes

Use o primeiro mecanismo disponível, nesta ordem:

1. **Ferramenta Workflow.** Ser chamada pelo nome ("megabrain força total") é a autorização do usuário para orquestração multiagente. Carregue a skill `workflow-authoring` antes de escrever o script, porque é lá que está a referência real da API. Um modelo adaptável está em `references/workflow-modelo.md`.
2. **Ferramenta Agent (ou Task).** Lance todos os agentes de uma rodada em uma única mensagem, para rodarem em paralelo.
3. **Sem subagentes** (por exemplo, no Claude.ai). Rode os papéis um por vez. Escreva cada papel inteiro antes de começar o próximo e não deixe um citar o outro na Rodada 1. Diga ao usuário com clareza que a independência foi perdida e que o resultado equivale a um Megabrain profundo.

Em qualquer mecanismo, passe aos agentes o caminho absoluto das skills irmãs, montado a partir da pasta desta skill, porque eles não sabem onde elas estão.

## Honestidade no resultado

- Diga quantos agentes rodaram e quantos falharam. Agente que não respondeu não vira "consenso".
- Separe o que foi verificado com ferramenta do que é raciocínio.
- Concordância entre agentes vale menos do que parece: todos são o mesmo modelo, com os mesmos dados de origem. O que dá confiança é fato conferido e ataque que não conseguiu derrubar a proposta.
- Não esconda a discordância. Se os agentes ficaram divididos, o usuário precisa saber disso e do motivo.

## Formato de saída

```
# Megabrain Força Total — <título curto>
**Modo:** Decisão | Pesquisa | Projeto · **Escala:** econômico | padrão | máximo
**Suposições:** (só se houver)

## Resposta em uma frase
## Como chegamos aqui
## Propostas na mesa
## O que sobreviveu ao ataque
## O que foi verificado e o que não foi
## Veredito
## Voz discordante mais forte
## Próximo passo
## O que me faria mudar de ideia
```

"Como chegamos aqui" tem no máximo três linhas: quantos agentes, quais rodadas, o que falhou. "Veredito" traz a decisão e a confiança em porcentagem. No modo Projeto, depois do veredito e da aprovação vem o trabalho construído e o `## Relatório de qualidade`.

## Arquivos de apoio

- `references/papeis-e-prompts.md`: molde de prompt de cada papel, com o que passar e o que nunca passar. Leia antes de lançar a Rodada 1.
- `references/workflow-modelo.md`: script modelo para a ferramenta Workflow. Leia só se ela estiver disponível.
