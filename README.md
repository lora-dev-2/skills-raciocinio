# Skills de raciocínio para o Claude

Seis skills em português para o Claude Code pensar melhor: atacar ideias, checar evidência, juntar análises e decidir. Também tem uma para modelar copy que já funciona.

| Skill | Para que serve | Como chamar |
|---|---|---|
| `megabrain` | Rigor máximo numa resposta só: enquadra, gera opções, ataca, audita a evidência e fecha com veredito. Modos Decisão, Pesquisa e Projeto. | "megabrain", "pensa fundo nisso" |
| `megabrain-forca-total` | Versão com vários agentes em paralelo e interrogatório cruzado. Gasta bem mais tokens. | "megabrain força total", "usa todos os agentes" |
| `advogado-do-diabo` | Monta o caso mais forte CONTRA uma ideia: premissas escondidas, pré-mortem, critérios de morte. | "advogado do diabo", "acha os furos" |
| `critico-metodologico` | Audita como se chegou a uma conclusão: evidência, método, medição e o teste mais barato. | "isso tem base?", "dá pra confiar nisso?" |
| `sintetizador` | Junta várias análises ou fontes num veredito só. | "junta tudo isso", "sintetiza", "fecha um veredito" |
| `copy-thief` | Engenharia reversa de uma copy que funciona e versão original para o seu produto. Rouba a estrutura, nunca as frases. | "copy thief", "modela essa copy" |

## Instalar

Copie as pastas que quiser para `~/.claude/skills/`:

```bash
git clone https://github.com/lora-dev-2/skills-raciocinio.git
cp -r skills-raciocinio/*/ ~/.claude/skills/
```

No Windows (PowerShell):

```powershell
git clone https://github.com/lora-dev-2/skills-raciocinio.git
Copy-Item -Recurse skills-raciocinio\* $HOME\.claude\skills\ -Exclude README.md
```

O `megabrain` e o `megabrain-forca-total` usam as lentes do `advogado-do-diabo`, do `critico-metodologico` e do `sintetizador`, então instale as quatro juntas.
