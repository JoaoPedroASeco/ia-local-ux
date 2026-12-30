# Pedir dados e avisar

**Em resumo:** um toque obrigatório, hora fixa e retorno à vista. Uma pergunta de cada vez, com o motivo. Um aviso previsível por dia, e nenhum que só chame a pessoa de volta.

## Registro diário em poucos toques

Os aplicativos elogiados convergem: uma resposta obrigatória em escala curta, etiquetas opcionais, texto opcional. O Daylio se vende pela entrada em dois toques ([lido](https://daylio.net/)). O How We Feel pede o estado, depois o que pode estar influenciando ([lido](https://medicine.yale.edu/news-article/the-how-we-feel-app-helping-emotions-work-for-us-not-against-us/)). Nenhum publica taxa de preenchimento.

O que sustenta a pesquisa de amostragem de experiência, que faz as mesmas perguntas várias vezes ao dia:

| Pergunta de projeto | Resposta | Fonte |
|---|---|---|
| Quanto esperar de adesão? | 79% em média, mas em estudos curtos, com mediana de 7 dias, em que pagar aumenta a adesão | [477 artigos](https://pmc.ncbi.nlm.nih.gov/articles/PMC9999286), lido |
| E fora do estudo? | Mediana de 3,3% de retenção em 30 dias em 93 aplicativos de saúde mental | [Baumel et al.](https://www.jmir.org/2019/9/e14567), resumo |
| O que pesa mais, tamanho ou frequência? | Questionário longo aumentou o peso percebido e piorou os dados | [Eisele et al.](https://cris.maastrichtuniversity.nl/en/publications/the-effects-of-sampling-frequency-and-questionnaire-length-on-per/), resumo |
| Hora fixa ou sorteada? | Fixa: começou em 86%, contra 58% da aleatória | [Tonkin et al.](https://www.jmir.org/2023/1/e43826), resumo |
| Onde perguntar? | Num gesto que já acontece: 15,0 registros por dia ao desbloquear o celular, contra 9,8 por notificação | [Zhang et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC5553980/), 24 pessoas, lido |

A evidência para em cerca de nove semanas.

O assistente usava duas escalas de cinco botões e dois campos opcionais. Faltou devolver histórico e tendência.

## Perguntar aos poucos, com motivo

A NN/g recomenda pedir no primeiro uso só o dado sem o qual o aplicativo não funciona, explicar por quê e deixar pular ([lido](https://www.nngroup.com/articles/mobile-app-onboarding/)). O desenho adotado no assistente:

- **uma pergunta por tela,** com barra de progresso por área;
- três saídas de mesmo valor: **continuar, responder depois, não se aplica;**
- **campo do tipo certo** (data, opção, lista de pessoas), com "outra resposta" aberta;
- **um cartão curto na tela do dia** com até quatro pendências, cada uma com atalho para o lugar de preencher;
- **página com tudo o que o sistema sabe,** editável. A resposta nova troca o fato e o antigo fica no histórico;
- **a frase guardada é montada por código,** sem o modelo reescrever o que a pessoa disse.

Ficou de fora um campo para responder às perguntas que o modelo fazia no texto do dia. Pergunta sem campo é ruído.

Conversa ou formulário? Um estudo de aplicação única favoreceu o chat ([resumo](https://soominkim.github.io/project/CHI2019_KIM_Comparing.pdf)); uma comparação pré-registrada de 14 dias favoreceu o formulário ([resumo](https://informahealthcare.com/doi/abs/10.1080/19312458.2022.2156489)). Use linguagem natural para o que é raro e depende do contexto, e toque para o que se repete.

## Captura rápida e voz

Things e Todoist usam um campo só, aberto por atalho. O ditado do Todoist mostra as tarefas enquanto a pessoa fala e não grava nada antes de confirmar ([lido](https://www.todoist.com/help/articles/dictate-to-add-tasks-with-ramble-P1Raq7vVF)).

Em laboratório, com 32 pessoas, ditar foi cerca de 3 vezes mais rápido que digitar no celular, com um pouco mais de erro no texto final: 1,30% contra 0,79% ([resumo](https://www.arxiv.org/pdf/1608.07323)). O estudo é de 2016, anterior à transcrição atual. A regra que ficou: dinheiro e compromisso pedem confirmação; nota simples grava direto, com desfazer.

No assistente, o ditado caía no campo de texto para revisão, e o sistema decidia se era tarefa, compra, gasto ou nota. O retorno "Entendi assim" vinha depois de gravar e não podia ser corrigido ali.

## Quando avisar

| Estudo | Desenho | Resultado |
|---|---|---|
| [Drink Less](https://pmc.ncbi.nlm.nih.gov/articles/PMC10337295), 566 pessoas, lido | Uma notificação por dia, à noite | 3,5 vezes mais chance de abrir na hora seguinte, sem perda mensurável em 30 dias; trocar o texto não mudou nada |
| [HeartSteps](https://pubmed.ncbi.nlm.nih.gov/30192907/), 44 pessoas, resumo | Até cinco sugestões por dia | Efeito inicial de 66%, média de 14% em 42 dias |

Os dois são de saúde, e nenhum mede quem desligou tudo. Regras de desenho:

- **Um aviso diário previsível,** com valor no próprio texto.
- **Urgência honesta.** A Apple reserva o nível sensível ao tempo para o que acontece agora ou na próxima hora ([lido](https://developer.apple.com/design/human-interface-guidelines/managing-notifications)).
- **Canais separados,** para a pessoa silenciar um tipo sem perder os outros. O Android permite até três ações no aviso e trata como mau uso o que só chama de volta ou pede avaliação ([lido](https://developer.android.com/design/ui/mobile/guides/home-screen/notifications)).
- **Conteúdo sensível fora da tela de bloqueio.**
- **Recibo.** Um aviso sem registro de entrega não permite distinguir "não chegou" de "não interessou".

O assistente tinha uma chave geral. Separação por assunto não foi feita.

## Sequência de dias: cuidado com a quebra

Afrouxar a regra da sequência melhorou a retenção do Duolingo em 3,3% no 14º dia ([lido, dado da empresa](https://blog.duolingo.com/improving-the-streak)). Em sete estudos, ver a sequência quebrada reduziu o engajamento, menos quando havia conserto ([secundária](https://www.colorado.edu/business/faculty-research/2023/04/19/or-track-how-broken-streaks-affect-consumer-decisions)).

Para um painel pessoal, a recomendação foi contar dias na semana e nunca destacar a falha. É hipótese, sem experimento que compare as alternativas. O curso de inglês do mesmo projeto manteve a sequência, com um "dia leve" como folga.

## Privacidade no momento da pergunta

Dizer a consequência funciona melhor que explicar o mecanismo ([secundária, atribuição provável](https://arxiv.org/pdf/2003.13922)). Escreva "este texto vai para o serviço X" ao lado do botão. Nenhum estudo encontrado testou o rótulo "local".
