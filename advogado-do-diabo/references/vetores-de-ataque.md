# Vetores de ataque por domínio

Use como lista de lugares onde procurar, não como formulário. Para cada vetor há uma pergunta de ataque. Se a resposta do plano for fraca, ali há um ataque; se for forte, siga adiante sem escrever nada. Um vetor que não se aplica ao caso não entra na resposta.

## Negócio

**Demanda.** Quem exatamente compra, e o que essa pessoa faz hoje para resolver o problema? Se a resposta é "nada", ou o problema não dói ou ela não sabe que tem. Alguém já pagou por isso, ou só disse que pagaria?

**Distribuição.** Como o cliente número 1, o 10 e o 100 ficam sabendo que você existe? Quanto custa cada um em tempo ou dinheiro? Na maioria dos planos que falham o produto era bom e ninguém chegou até ele.

**Conta por unidade.** Quanto entra por venda, quanto sai (ferramentas, taxa, anúncio, seu tempo valorado), e quantas vendas por mês são necessárias para valer a pena? Faça a conta com os números do usuário e veja se fecha.

**Concorrência e substitutos.** Qual é a alternativa que o cliente já conhece e confia? Por que ele trocaria? "Somos melhores" não conta; o custo de trocar conta.

**Tempo e capacidade de quem executa.** O plano cabe nas horas que a pessoa realmente tem? O que para quando ela fica doente, tem prova ou pega outro cliente? Plano de uma pessoa só quebra primeiro aqui.

**Momento.** Por que agora? O que mudou que torna isso possível hoje, ou o que vai mudar que torna isso inútil em um ano?

**Dependência de plataforma.** O negócio depende das regras, do algoritmo ou da boa vontade de uma empresa? O que acontece se a conta for bloqueada, a taxa subir ou a regra mudar?

**Legal e reputação.** Usa marca, imagem, música ou conteúdo de terceiros? Faz promessa de resultado, saúde ou renda? Coleta dado de menor de idade ou dado pessoal sem base?

**Depois que der certo.** Se funcionar, o que quebra: suporte, entrega, qualidade, cópia por concorrente maior?

## Pesquisa e conclusões

**Explicação alternativa.** Que outra história explicaria exatamente os mesmos dados? Se existe uma tão boa quanto, a conclusão ainda não está ganha.

**Escolha do que mostrar.** Quais casos ficaram de fora? Só há exemplos que deram certo? O período foi escolhido depois de olhar o resultado?

**Generalização.** A conclusão vale para o caso do usuário, ou veio de gente, lugar, época ou tamanho muito diferentes?

**Direção da causa.** Pode ser o contrário (B causa A)? Pode haver um terceiro fator causando os dois?

**O que a conclusão prevê.** Se ela é verdadeira, o que mais deveria ser observável? Isso foi checado? Uma conclusão que não proíbe nada não diz nada.

## Código, site e jogo

**Escala.** Funciona com 1 usuário; e com 100 simultâneos, 10 mil registros, um mapa dez vezes maior? Em que número quebra e por quê?

**Casos de borda.** Entrada vazia, enorme, repetida, fora de ordem, maliciosa. O jogador que desconecta no meio da operação. A rede que cai entre dois passos.

**Confiança no cliente.** Alguma regra importante (dinheiro, dano, inventário, permissão) é decidida no lado do cliente? Tudo que roda na máquina do usuário pode ser alterado por ele.

**Segurança e dados.** Segredo no código, entrada não validada, permissão ampla demais, dado sensível em log.

**Perda de dados.** O que acontece se falhar entre a leitura e a escrita? Existe cópia, nova tentativa, forma de desfazer?

**Manutenção.** Daqui a três meses, quem entende isso? O que está acoplado a quê? Mudar uma coisa obriga a mudar quantas?

**Crescimento de escopo.** O que foi prometido além do necessário para a primeira versão funcionar? Qual é a menor versão que já prova a ideia?

**Dependências.** Biblioteca, serviço ou API de terceiro: quem mantém, quanto custa ao crescer, o que acontece se sumir ou mudar de versão.

**"Funciona na demonstração".** O teste foi feito no caminho feliz, com dados bonitos, na máquina de quem fez? O que nunca foi executado de verdade?

**Desempenho percebido.** Em celular fraco, internet ruim, tela pequena. Em jogo: quadros por segundo com todos os efeitos ligados e servidor cheio.

**Propriedade intelectual e regras da loja.** Personagens, nomes, músicas e imagens de terceiros; regras de monetização e de conteúdo da plataforma. Remoção costuma vir quando o projeto cresce.

**Para sites de cliente.** Quem atualiza o conteúdo depois? O que o cliente espera que não está escrito? Quem paga hospedagem e domínio, e o que acontece quando vence?

## Ferramentas que valem em qualquer domínio

- **Inversão.** Liste o que garantiria o fracasso e compare com o plano.
- **Pré-mortem.** Conte a história do fracasso como sequência de eventos.
- **Taxa-base.** De cada dez parecidos, quantos funcionam? Comece dali e ajuste pelo que este caso tem de diferente.
- **Segunda ordem.** "E depois?" perguntado duas vezes.
- **Elo mais fraco.** Em uma cadeia de passos que precisam todos dar certo, multiplique as chances: cinco passos com 70% cada dão cerca de 17%.
- **Custo de oportunidade.** O que a pessoa deixa de fazer com o mesmo tempo e dinheiro, e por que isto é melhor que aquilo.
- **Porta de mão única.** O que neste plano não dá para desfazer? É ali que o erro custa mais e onde vale ser mais duro.
