# Interface de um assistente pessoal com IA e biblioteca visual compartilhada

Documentação de projeto de interface: como desenhar o painel de um assistente pessoal e as telas de agentes de IA, e como dois aplicativos locais passaram a usar a mesma biblioteca visual.

**In English.** This repository documents interface design for a personal assistant and for AI agent screens: what the research says about daily dashboards, trust, data collection and notifications, with the strength of each piece of evidence. It also describes the small CSS and JavaScript library that two local web apps came to share, what was built, what stayed as a recommendation, and what was never tested on a real phone. The system was shut down on 30 December 2026; the text is in Brazilian Portuguese.

## O contexto em um parágrafo

Em dezembro de 2026 foi construído, num PC de mesa comum, um conjunto de programas de IA local. Dois deles tinham tela própria: um **chat**, que também abrigava estúdio de imagem, estudos e painel de operação, e um **assistente pessoal**, com tarefas, resumos de conversa, finanças, metas e pareceres escritos por um modelo de linguagem. Uma pesquisa de interface de 11/12/2026 comparou o assistente com produtos e diretrizes. Parte das recomendações virou código, e os dois ganharam a mesma aparência. Em 30/12/2026 o ambiente foi desmontado.

## O que importa

1. **A tela do dia deve ser curta e ter ordem fixa:** uma linha de estado, o que pede decisão, a lista do dia, o que fica para depois. É convergência de produtos; nenhum estudo encontrado diz quantos itens cabem.
2. **O código calcula, o modelo explica e o código confere.** Nos pareceres e respostas, a quantia que não está nos fatos calculados aparece marcada, inclusive com o texto recolhido. O número certo no contexto errado passa.
3. **Incerteza se diz com frase e consequência.** Diretrizes desaconselham a porcentagem. Num experimento com 400 pessoas, só um aviso simples ajudou, e apenas na tarefa de raciocínio.
4. **Um aviso diário previsível tem apoio de ensaio; vários por dia perdem efeito.** O diário multiplicou por 3,5 a abertura do aplicativo na hora seguinte.
5. **A espera longa ficou sem solução completa.** Cinco textos levavam 108 s no modelo local. A tela mostrava o tempo decorrido e avisava no fim, sem etapas nem cancelar.
6. **Das 59 recomendações acompanhadas, 17 foram feitas, 15 ficaram pela metade e 27 não saíram do papel.** A lista está em [recomendações por tela](docs/04-recomendacoes-por-tela.md).
7. **A paleta copiada do iOS trouxe de volta um defeito já apontado:** o texto secundário da biblioteca tem contraste de 3,6:1 sobre branco. O assistente corrigiu na cópia dele; a fonte e o chat ficaram com o valor antigo.
8. **Teclado, área segura e gestos não têm prova registrada em aparelho de verdade.** As conferências foram no navegador, em tamanho de celular.

## Como ler

| Documento | Assunto |
|---|---|
| [01 Painel de decisão](docs/01-painel-de-decisao.md) | O que mostrar primeiro, quanto e com que comparação |
| [02 Confiança em agentes](docs/02-confianca-em-agentes.md) | Origem, incerteza, correção, aprovação e espera |
| [03 Coleta e avisos](docs/03-coleta-e-avisos.md) | Pedir dados sem virar formulário e avisar sem cansar |
| [04 Recomendações por tela](docs/04-recomendacoes-por-tela.md) | Prioridade, força da evidência e situação de cada item |
| [05 Biblioteca visual](docs/05-biblioteca-visual.md) | Componentes, navegação, contraste e sincronização |
| [06 Testes e limites](docs/06-testes-e-limites.md) | O que se testou e o que não |
| [Decisões](docs/decisoes.md) | Cada escolha, a alternativa e o que faria mudar |
| [Lições](docs/licoes.md) | Erros e armadilhas do navegador |
| [Fontes](docs/fontes.md) | Links externos, agrupados |

**Marcas de procedência.** Junto de cada link: *lido* quer dizer que a página foi aberta na pesquisa, às vezes por ferramenta que devolve resumo com trechos; *resumo*, que só o resumo ou o trecho do buscador foi visto, e vale como indício; *secundária*, que é imprensa, blog ou alguém citando outro. O que se afirma sobre as telas vem da leitura do código em 30/12/2026.

## Onde está o resto

- Código da biblioteca (pasta `ui`) e do chat: [ia-local](https://github.com/JoaoPedroASeco/ia-local)
- Código do assistente: [ia-local-assistente](https://github.com/JoaoPedroASeco/ia-local-assistente)
- Mapa e linha do tempo: [ia-local-decisoes](https://github.com/JoaoPedroASeco/ia-local-decisoes)
- Quando um agente deve agir sozinho: [ia-local-agentes-proativos](https://github.com/JoaoPedroASeco/ia-local-agentes-proativos)
- Painel de operação e acesso remoto: [ia-local-servicos-e-seguranca](https://github.com/JoaoPedroASeco/ia-local-servicos-e-seguranca)
