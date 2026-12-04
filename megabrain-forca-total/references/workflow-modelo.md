# Modelo de script para a ferramenta Workflow

Use só quando a ferramenta Workflow existir na sessão. Antes de rodar, carregue a skill `workflow-authoring` e confira este modelo contra a referência dela: a API pode ter mudado desde que este arquivo foi escrito.

## O que o script precisa respeitar

- JavaScript puro, sem TypeScript.
- Começa com `export const meta = {...}` escrito como literal puro (sem variáveis nem interpolação), com `name`, `description` e `phases`.
- `agent(prompt, { label, phase })` devolve o texto final do agente, ou `null` se ele falhar.
- `parallel([...funções])` espera todos e devolve `null` para os que falharam; filtre com `.filter(Boolean)`.
- `Date.now()`, `Math.random()` e `new Date()` sem argumento não estão disponíveis.
- O script não lê nem escreve arquivos; quem faz isso são os agentes.
- Os dados entram por `args`, passado na chamada da ferramenta como objeto.

## Chamada

Passe em `args`:

```json
{
  "dossie": "<texto completo do Dossiê>",
  "pastaSkills": "<caminho absoluto da pasta que contém as skills da família>",
  "temIdeia": true
}
```

## Script (escala padrão)

```js
export const meta = {
  name: 'megabrain-forca-total',
  description: 'Propostas independentes, interrogatorio cruzado e sintese sobre um dossie',
  phases: [
    { title: 'Rodada 1', detail: 'geradores e lentes, cada um em seu contexto' },
    { title: 'Rodada 2', detail: 'ataque e auditoria de cada proposta' },
    { title: 'Sintese', detail: 'sintetizador e critico de completude' },
  ],
}

const { dossie, pastaSkills, temIdeia } = args

const seguir = (skill) =>
  `Leia o arquivo ${pastaSkills}/${skill}/SKILL.md e siga o metodo e o formato de saida dele.`

const CINCO_ITENS = `Entregue: 1) a proposta em uma frase; 2) o raciocinio; 3) as premissas,
cada uma marcada como verificada, plausivel ou aposta; 4) o primeiro passo concreto;
5) o ponto mais fraco da sua propria proposta. Marque como "nao verificado" o que nao
conferiu e nao invente dados. Sua resposta final e o material que sera usado.`

const RODADA1 = [
  {
    chave: 'gerador-a',
    prompt: `Proponha a melhor resposta para o problema abaixo, construindo do zero, a partir
do que e realmente necessario.\n\nDOSSIE\n${dossie}\n\n${CINCO_ITENS}`,
  },
  {
    chave: 'gerador-b',
    prompt: `Diga em uma linha qual e a resposta obvia para o problema abaixo. Depois proponha a
melhor opcao seria que NAO e essa.\n\nDOSSIE\n${dossie}\n\n${CINCO_ITENS}`,
  },
  {
    chave: 'gerador-c',
    prompt: `Proponha o que funciona de verdade para o problema abaixo, dadas as restricoes reais.
Pesquise com as ferramentas que tiver e diga o que encontrou e onde.\n\nDOSSIE\n${dossie}\n\n${CINCO_ITENS}`,
  },
  {
    chave: 'critico',
    prompt: `${seguir('critico-metodologico')}\n\nAudite as afirmacoes e evidencias do dossie abaixo.\n\nDOSSIE\n${dossie}`,
  },
]
if (temIdeia) {
  RODADA1.push({
    chave: 'advogado',
    prompt: `${seguir('advogado-do-diabo')}\n\nAtaque a ideia descrita no dossie abaixo.\n\nDOSSIE\n${dossie}`,
  })
}

phase('Rodada 1')
const r1 = (await parallel(RODADA1.map(p => () =>
  agent(p.prompt, { label: p.chave, phase: 'Rodada 1' })
    .then(texto => texto && { chave: p.chave, texto })
))).filter(Boolean)
log(`Rodada 1: ${r1.length} de ${RODADA1.length} agentes responderam`)

// As propostas seguem anonimas daqui em diante.
const propostas = r1
  .filter(r => r.chave.startsWith('gerador'))
  .map((r, i) => ({ nome: `Proposta ${i + 1}`, texto: r.texto }))

phase('Rodada 2')
const r2 = (await parallel(propostas.flatMap(p => [
  () => agent(
    `${seguir('advogado-do-diabo')}\n\nAtaque a proposta abaixo, que responde ao problema do dossie.\n\nDOSSIE\n${dossie}\n\n${p.nome}\n${p.texto}`,
    { label: `ataque: ${p.nome}`, phase: 'Rodada 2' }
  ).then(texto => texto && { alvo: p.nome, tipo: 'ATAQUE', texto }),
  () => agent(
    `${seguir('critico-metodologico')}\n\nAudite as afirmacoes em que a proposta abaixo se apoia.\n\nDOSSIE\n${dossie}\n\n${p.nome}\n${p.texto}`,
    { label: `auditoria: ${p.nome}`, phase: 'Rodada 2' }
  ).then(texto => texto && { alvo: p.nome, tipo: 'AUDITORIA', texto }),
]))).filter(Boolean)
log(`Rodada 2: ${r2.length} de ${propostas.length * 2} agentes responderam`)

const lentesIniciais = r1
  .filter(r => !r.chave.startsWith('gerador'))
  .map(r => `===== ${r.chave.toUpperCase()} SOBRE O DOSSIE =====\n${r.texto}`)
const blocos = propostas.map(p => {
  const sobre = r2.filter(x => x.alvo === p.nome).map(x => `--- ${x.tipo} ---\n${x.texto}`).join('\n\n')
  return `===== ${p.nome} =====\n${p.texto}\n\n${sobre}`
})
const material = [...lentesIniciais, ...blocos].join('\n\n')

phase('Sintese')
const sintese = await agent(
  `${seguir('sintetizador')} Use a profundidade profundo.\n\nAbaixo estao o dossie, propostas independentes e anonimas, e os ataques e auditorias de cada uma. Produza a sintese.\n\nDOSSIE\n${dossie}\n\n${material}`,
  { label: 'sintetizador', phase: 'Sintese' }
)

const faltas = sintese && await agent(
  `Leia o dossie e a sintese abaixo e responda so a isto: o que esta faltando que poderia mudar a decisao? Fato decisivo nao verificado, opcao que ninguem propos, pessoa afetada esquecida, custo ou prazo ignorado. No maximo cinco itens, do mais importante ao menos, com a forma de resolver cada um. Se nada relevante falta, responda "nada relevante".\n\nDOSSIE\n${dossie}\n\nSINTESE\n${sintese}`,
  { label: 'completude', phase: 'Sintese' }
)

return {
  agentesLancados: RODADA1.length + propostas.length * 2 + 2,
  rodada1: r1,
  propostas,
  rodada2: r2,
  sintese,
  faltas,
}
```

## Adaptações

- **Econômico**: tire o `gerador-c` e a Rodada 2 inteira; passe as saídas da Rodada 1 direto ao sintetizador e faça você mesmo o interrogatório cruzado.
- **Máximo**: acrescente pesquisadores à Rodada 1 (um por ângulo) e, antes da síntese, uma fase de refutação com três agentes por fato decisivo.
- **Rodada extra**: se `faltas` trouxer algo relevante, rode um segundo script curto só com agentes dirigidos àquelas faltas, e depois o sintetizador de novo com o material acrescido.

## Depois que o script voltar

- Confira `rodada1.length` e `rodada2.length`: agente que falhou não é concordância.
- Se `sintese` vier vazia, não invente a síntese; relance só essa parte ou faça você mesmo seguindo a skill `sintetizador`, e diga qual dos dois fez.
- Leia a síntese com espírito crítico antes de apresentá-la.
