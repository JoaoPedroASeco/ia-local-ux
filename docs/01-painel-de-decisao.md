# Painel de decisão pessoal

**Em resumo:** uma tela curta, de ordem fixa, que abre pelo que pede decisão. Cada número aparece com uma palavra de estado, uma comparação e uma ação.

## O que mostrar primeiro

Os produtos cuja tela foi lida repetem quatro blocos, de cima para baixo:

1. **Estado em uma linha.** Um número ou uma frase.
2. **O que pede decisão agora.** Itens atrasados, itens a revisar.
3. **A lista do dia.**
4. **O que fica para depois,** com link para a tela completa.

| Produto | Como aplica | Procedência |
|---|---|---|
| Todoist | Atrasadas acima das tarefas de hoje, com um botão que reagenda todas | [lido](https://www.todoist.com/help/todoist/get-started/plan-your-day-with-the-today-view-UVUXaiSs) |
| Things 3 | Agenda no topo da lista do dia; a noite numa lista separada | [lido](https://culturedcode.com/things/features/) |
| Copilot Money | Cinco blocos fixos, do valor livre no mês ao saldo do período; cada bloco termina num link | [lido](https://help.copilot.money/en/articles/6045480-dashboard-tab-overview) |
| Oura | Notas no topo e um destaque que muda com a hora | [lido](https://ouraring.com/blog/new-oura-app-experience/) |
| Gemini Daily Brief | Três faixas: agir agora, saber, olhar adiante | [secundária](https://9to5google.com/2026/09/08/gemini-daily-brief-free/) |

A Oura justificou o redesenho dizendo que as pessoas precisavam garimpar o que importava.

O assistente fazia o contrário no celular. O texto longo do dia ocupava de 3,5 a 4 telas, e as sugestões de tarefa ficavam a 4 ou 5 telas de rolagem. São estimativas sobre o código, sem medição na tela. A correção usou só CSS: as duas colunas viram uma, e a propriedade `order` põe registro do dia e sugestões antes do texto. Dentro dele, veredito, prioridades e compromissos sobem para antes da prosa.

## Quantas coisas por vez

Nenhuma fonte primária fixa um número. O único explícito é a sugestão do Todoist de escolher três tarefas como as mais importantes. Trate "três prioridades" como convenção útil.

Vale também um sinal de parada: o Sunsama avisa quando não cabe mais nada no dia e oferece planejar o seguinte ([lido](https://help.sunsama.com/docs/usage-guides/daily-planning)).

## Um número, uma palavra, um verbo

O YNAB, aplicativo de orçamento, abre pelo dinheiro ainda sem destino. Há três estados, e cada um traz uma instrução: distribuir, nada a fazer, cobrir a falta ([lido](https://support.ynab.com/en_us/getting-started-ynab-basics-and-key-terms-BJCaIHaTZe)). O Copilot escreve a palavra do estado ao lado do valor ([lido](https://copilot.money/)).

Regras que saíram daí:

- **Abra pelo valor que já desconta os compromissos,** antes de saldo e total.
- **Escreva a direção:** "sobram" ou "faltam", em vez de sinal e cor.
- **Prenda um verbo a cada estado.** O assistente usou quatro: cadastre, mantenha, ajuste, priorize.
- **Nunca dependa só da cor.** É exigência de nível A da WCAG 2.2, a norma de acessibilidade da web ([lido](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)).
- **Use algarismos de largura igual** para os valores alinharem ([lido](https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-numeric)).

## Número sem comparação diz pouco

Stephen Few descreve o monitoramento em três passos: visão geral, o que pede atenção, detalhe com ação. Todo número deve responder "comparado com quê?". Ele troca mostradores por barra com marca de meta e minigráfico, numa tela em cinza com um único destaque ([lido](https://blogs.ischool.berkeley.edu/i247s13/files/2013/02/WhyMostDashboardsFail.pdf)). Comprimento e posição são lidos com mais precisão que área, ângulo ou cor ([NN/g](https://www.nngroup.com/articles/dashboards-preattentive/), lido). O título do gráfico deve dizer a conclusão ([Apple](https://developer.apple.com/design/human-interface-guidelines/charting-data), lido).

## Veredito: faixa, fatores e o que falta

Para resumir muitos sinais num veredito, como "dia leve", a Oura dá um desenho aproveitável: quatro faixas com nome, fatores agrupados e aviso sobre dado ausente ([lido](https://support.ouraring.com/hc/en-us/articles/360025589793-Readiness-Score)). Num estudo de três meses com 39 adultos, porém, o estresse relatado não teve ligação relevante com a variabilidade cardíaca noturna; os autores defendem incluir a percepção da pessoa ([lido](https://pmc.ncbi.nlm.nih.gov/articles/PMC12944331)).

A receita: veredito em palavras, três a cinco fatores dizendo para que lado puxaram, e o que falta saber. No assistente o veredito vinha de regra em código, com a hora dos dados e sem os fatores.

## Mostrar incerteza no painel

- **Faixa larga no começo, estreita com o histórico.** O assistente desenhava a chance de cumprir um compromisso como barra de faixa, com a evidência escrita embaixo.
- **Formatos de frequência** ("14 de 20") levaram a decisões melhores que texto num experimento com incentivo ([resumo](https://mucollective.northwestern.edu/project/uncertainty-bus)).
- **Diga a cobertura dos dados,** que o código conhece sem perguntar ao modelo.

## Notícia ruim precisa chegar com saída

As pessoas olham menos as finanças quando elas vão mal. O padrão apareceu em [investidores em mercado em queda](https://link.springer.com/article/10.1007/s11166-009-9060-6) e em [usuários de um agregador financeiro](https://www.nber.org/papers/w23945) (os dois, resumo). Nenhum experimento encontrado testou desenho de painel contra essa fuga. O que segue é inferência:

- leve o resumo até a pessoa em hora fixa;
- comece pelo que dá para fazer e pelo tamanho do primeiro passo;
- mostre o número ruim com trajetória e data;
- guarde a cor de alerta para o item que tem ação.

## Expectativa realista

Tela muda pouco o comportamento. Em 126 ensaios de duas unidades de governo, o efeito médio foi de 1,4 ponto percentual, contra 8,7 em artigos acadêmicos ([resumo](https://www.nber.org/papers/w27594)). Numa meta-análise de empurrões comportamentais, finanças foi o domínio mais fraco e a opção pré-preenchida, a técnica mais forte; com correção do viés de publicação, o efeito encolhe muito ([lido](https://pmc.ncbi.nlm.nih.gov/articles/PMC8740589)).

Gaste o esforço no valor padrão correto e no passo já preenchido. E confira o quadro inteiro antes de sugerir uma ação: lembretes de pagamento de cartão reduziram multas em 14% e aumentaram tarifas de cheque especial em 9% ([resumo](https://ideas.repec.org/a/oup/rfinst/v34y2021i5p2580-2607..html)).

Em metas, acompanhar o progresso melhora o resultado: d = 0,40 (diferença entre grupos, em desvios-padrão) em 138 estudos, a maioria de saúde ([resumo](https://eprints.whiterose.ac.uk/id/eprint/87431/)). Para peso entre metas não apareceu evidência.

Próximo: [confiança em agentes](02-confianca-em-agentes.md).
