# Confiança em agentes de IA

**Em resumo:** mostre o que foi calculado, de onde veio e o que não pôde ser conferido. Deixe corrigir com um toque e diga o que a correção muda. Peça aprovação só para o irreversível, o financeiro e o que sai para terceiros.

As diretrizes lidas (Microsoft [HAX](https://www.microsoft.com/en-us/haxtoolkit/library/), Google [PAIR](https://pair.withgoogle.com/chapter/explainability-trust/), Apple [HIG](https://developer.apple.com/tutorials/data/design/human-interface-guidelines/generative-ai.json), IBM [Carbon for AI](https://carbondesignsystem.com/guidelines/carbon-for-ai/) e NN/g) concordam em seis pontos: dizer o que o sistema faz e quão bem, marcar onde há IA, explicar aos poucos, traduzir confiança em ação, facilitar correção e mostrar o efeito do retorno.

## Separe o fato calculado do texto escrito

O assistente seguia uma cadeia de quatro passos:

1. **O código calcula** dinheiro, prazos, prioridades e veredito.
2. **O modelo escreve** em cima desses fatos prontos.
3. **O código confere** o que voltou: tamanhos, datas, tarefas que existem, quantias.
4. **A tela mostra** a exceção com destaque e assina o texto com modelo e hora.

O guia de dados do Banco Mundial (rascunho 0.1, outubro de 2026) tem o mesmo desenho: nunca exibir número não conferido como número comum ([lido](https://worldbank.github.io/ai4data/cookbook/ai-ready-dissemination/trust)).

A conferência de quantias tolerava 1% de diferença, ou 5% quando o texto arredondava, com mínimo de uma unidade. O que não batia virava aviso com o valor escrito.

**Limites conhecidos:**

- O valor certo no contexto errado passa. A conferência olha o número, sem saber a que ele se refere.
- Soma ou diferença feita pelo modelo é marcada mesmo quando está correta. A saída é o código calcular os derivados.
- No assistente, pareceres, respostas e avaliações passavam pela conferência de quantias. O texto principal do dia não passava.

### O sinal precisa aparecer com o bloco fechado

O defeito mais instrutivo: o aviso ficava dentro de um bloco recolhido, e quem lia só a tela principal não via nada. Depois da pesquisa, o cabeçalho fechado passou a mostrar "Valor a conferir" e "Regras fixas, sem IA". O segundo selo indica que o modelo falhou e um texto de reserva entrou.

Um selo genérico de "Verificado" perde o sentido; praticantes recomendam nomear quem conferiu ([resumo](https://blog.logrocket.com/ux-design/designing-ai-quality-signals/)). Não foi encontrado estudo controlado sobre selo por número.

## Incerteza: o que os estudos dizem

| Achado | Evidência | Força para esta decisão |
|---|---|---|
| Mostrar confiança ajuda a calibrar, mas sozinho não melhora a decisão | [Zhang, Liao e Bellamy](https://arxiv.org/abs/2001.02114), resumo | Média |
| Explicação aumenta a aceitação, certa ou errada | [Bansal et al.](https://arxiv.org/abs/2006.14779), resumo | Média |
| Explicação mais longa aumenta a confiança sem aumentar o acerto | [Steyvers et al.](https://arxiv.org/abs/2401.13835), resumo | Média |
| Aviso simples melhorou a dependência apropriada em raciocínio (1,62 contra 1,17; p = 0,04); em estimativa numérica, nada ajudou; destaque colorido foi o pior avaliado | [Bo, Wan e Anderson](https://arxiv.org/html/2412.15584v1), 400 pessoas, lido | Média |
| Hesitação em primeira pessoa reduziu a concordância com resposta errada | [Kim et al.](https://www.arxiv.org/abs/2405.00623), 404 pessoas, resumo | Média, em conflito com a NN/g |

Todos medem decisões pontuais com participantes recrutados. Nenhum acompanha semanas de uso pessoal.

O PAIR chama o indicador numérico de arriscado, porque supõe que a pessoa interpreta probabilidade. A Apple pede traduzir confiança em sugestão acionável ([lido](https://developer.apple.com/tutorials/data/design/human-interface-guidelines/machine-learning.json)). Prefira:

- "faltam os lançamentos de novembro; a projeção usa só outubro";
- "não tenho como saber isso com os seus números; confira numa fonte oficial".

A segunda forma existia no assistente. A primeira ficou como recomendação: a tela manteve o selo "Confiança alta, média ou baixa", que é a opinião do modelo sobre si mesmo.

## Mostre de onde veio

- **Quem escreveu e quando.** Panorama, resumos e respostas traziam o modelo e a hora.
- **Que fatos entraram.** A resposta listava os registros que o modelo disse usar. O código descartava os que não tinham sido entregues a ele.
- **Quem pediu.** A tarefa sugerida mostrava autor e hora da mensagem citada. Esses campos saíam da mensagem, sem passar pela redação do modelo.
- **Fontes da web.** No chat, links e passos (buscas feitas, páginas lidas) apareciam junto da resposta.

A NN/g alerta que citação que não sustenta a frase dá falsa segurança, e que aviso no rodapé é ignorado. O mesmo artigo desaconselha exibir o raciocínio passo a passo, porque é uma justificativa produzida depois ([lido](https://www.nngroup.com/articles/explainable-ai/)). A Microsoft Design pede o contrário, raciocínio visível ([lido](https://microsoft.design/articles/ux-design-for-agents/)). A conciliação adotada no assistente foi mostrar fatos e regras. O chat manteve o raciocínio do modelo, recolhido.

## Deixe corrigir, e diga o que muda

- **Desfazer no lugar de confirmar** quando a ação é local e reversível.
- **Editar antes de aceitar.** O Copilot aprova o lote e edita um item ([lido](https://help.copilot.money/en/articles/6045480-dashboard-tab-overview)). O Sunsama lista o que o agente fez, com desfazer por ação, e separa os casos incertos ([lido](https://help.sunsama.com/docs/usage-guides/daily-planning)).
- **Resposta que vira objeto.** Em estudo da NN/g com 8 pessoas, em 2023, o atrito do chat era não conseguir mudar só um pedaço da resposta ([lido](https://www.nngroup.com/articles/accordion-editing-apple-picking/)).
- **Efeito da nota por escrito.** O PAIR recomenda dizer o que muda e quando ([lido](https://pair.withgoogle.com/chapter/feedback-controls/)). O assistente escrevia: a partir da próxima pergunta desta área, a resposta vai junto como exemplo do que não repetir, com o seu motivo.

Nota explícita é rara: num chatbot em produção, menos de 5% das respostas recebiam alguma ([resumo](https://assets.amazon.science/32/ce/33b9c3994947814c39da3995151c/scipub-approval152129-45631012-from-metrics-to-meaning-estimating-user-feedback-using-llmbased-evaluation.pdf)). Aceitar, descartar e editar dizem mais, embora descartar também possa ser "já fiz".

## Quando pedir aprovação

Peça para o que é irreversível, financeiro, sai para terceiros ou apaga em lote. No resto, use aceitar, editar, dispensar e desfazer. A NN/g observou que a pausa para aprovar mantém a pessoa no controle e, ao mesmo tempo, corrói o valor do agente ([lido](https://www.nngroup.com/articles/impressions-chatgpt-agent/)).

No assistente, o portão era o envio a um modelo na nuvem. A folha dizia o que saía do computador e que havia custo, sem estimar o valor.

Um artigo de opinião propõe quatro níveis de autonomia por tipo de tarefa ([lido](https://smashingmagazine.com/2026/02/designing-agentic-ai-practical-ux-patterns/)). Agir sem pedido é o assunto de [ia-local-agentes-proativos](https://github.com/JoaoPedroASeco/ia-local-agentes-proativos).

## Uma voz, com a área de origem à vista

O assistente tinha quatro especialistas e um orquestrador, o passo que lê os pareceres e fecha o texto do dia. A escolha foi uma voz no topo e pareceres recolhidos, com nome de função em vez de personagem. A evidência é fraca: um pré-print de 2024 achou preferência por agente único que distribui por trás ([resumo](https://arxiv.org/abs/2401.07123)), e um estudo de 2018, mais confusão com vários chatbots ([resumo](https://dl.acm.org/doi/10.1145/3173574.3173765)).

Dois cuidados: nomeie a divergência em vez de tirar média, como faz o modo Council do Copilot Researcher ([lido, fornecedor](https://techcommunity.microsoft.com/blog/Microsoft365CopilotBlog/introducing-multi-model-intelligence-in-researcher/4506011)), e mostre a falha de cada parte.

## Espera longa

Acima de 10 segundos, a regra clássica pede progresso, cancelar e ajuda para a pessoa se reorientar na volta ([lido](https://www.nngroup.com/articles/response-times-3-important-limits/)). Artigos de prática preferem lista de etapas à barra ([lido](https://smashingmagazine.com/2026/05/practical-interface-patterns-ai-transparency/)). O Gemini informa a estimativa, deixa sair e avisa no fim ([lido](https://support.google.com/gemini/answer/15719111)).

Os quatro pareceres e o texto final levavam 108 s, medidos em 11/12/2026 com o modelo `qwen3.5:9b` numa RTX 3060 de 8 GB; a fonte não diz quantas rodadas.

Foi feito: tempo decorrido no botão depois de 3 s e aviso de conclusão para quem mudou de tela. Não foi feito: etapas, cancelar, responder na hora com o texto chegando depois. Como as etapas são conhecidas, a lista seria o formato natural. Melhor ainda é gerar antes, por agenda, o que o assistente também fazia.

## O que os produtos de referência ensinam

O Gemini Daily Brief mostra a origem do dado por item ([lido](https://gemini.google/us/overview/daily-brief/?hl=en)). A página de tarefas agendadas do ChatGPT lista cada rotina com a próxima execução e deixa pausar ou editar; ela substituiu o Pulse, um feed matinal de cartões ([secundária](https://engadget.com/2196844/chatgpt-now-has-a-hub-for-scheduled-tasks)). O que ficou de pé prende a IA a algo que a pessoa vê e controla. Não foi encontrado teste independente dessas telas.
