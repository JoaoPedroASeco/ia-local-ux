# Lições

## Do projeto

**A tela estava atrás da arquitetura.** O sistema já conferia quantias e já entregava os compromissos antigos, o histórico das avaliações e o campo de motivo. A interface escondia ou ignorava isso. Antes de pedir recurso novo, liste o que o servidor já manda.

**Sinal de alerta recolhido não existe.** Se o aviso mora dentro de um bloco fechado, suba um resumo dele para o cabeçalho.

**Correção local não volta sozinha para a fonte.** O contraste foi consertado no assistente e continuou errado na biblioteca. Quando um aplicativo sobrescreve um token, isso é um defeito aberto na biblioteca.

**Copiar uma linguagem visual copia os defeitos dela.** Os cinzas do iOS sobre branco ficam abaixo de 4,5:1. Calcule contraste antes de adotar uma paleta.

**O texto da tela é uma afirmação e pode estar errado.** Uma faixa dizia que o juiz automático era generoso; a medição mostrava um juiz severo demais. Revise a frase quando o comportamento for medido.

**Botão deve dizer o alcance.** "Atualizar" num parecer refazia o texto do dia inteiro e trocava compromissos. O rótulo passou a dizer "Refazer o panorama do dia".

**O que fica para "quando mexer no servidor" fica.** Da terceira onda, só uma recomendação foi concluída: a página do que o sistema sabe. As etapas da espera, mais importantes, deviam ter vindo primeiro.

**Sem medida antes, não há "melhorou".** O sistema contava aceites, conclusões e notas. Não há registro dos valores de antes da mudança.

## Armadilhas do navegador

| Armadilha | O que acontece | Saída usada |
|---|---|---|
| `Element.append(null)` | Escreve "null" na tela; lista vira "[object ...]" | Filtrar vazios e achatar listas antes |
| Atributo `hidden` | Perde para qualquer classe com `display` | `[hidden] { display: none !important }` |
| Coluna `1fr` na grade | Texto comprido estoura a largura | `minmax(0, 1fr)` |
| Arrastar nativo do HTML | Costuma não funcionar no toque | Botões "Mover para" ao lado do gesto |
| Campo com menos de 16 px | O iPhone costuma ampliar a página | 16 px ou mais no celular |
| `100dvh` com teclado aberto | No iPhone a altura não muda | Ler `visualViewport` |
| Foco antes de inserir na página | `focus()` não faz nada | Focar depois que a tela entra |
| Redesenho automático | Apaga texto digitado, foco e gravação em curso | Adiar se há algo em andamento; melhor é atualizar por cartão |
| Página fecha durante o prazo do Desfazer | A exclusão pendente se perde | `pagehide` com `fetch` e `keepalive` |
| Tema escuro e QR code | A câmera não lê fundo escuro | Fundo branco fixo no código |
| Aplicativo aberto por dois caminhos | Endereço absoluto quebra num deles | Endereços relativos em telas, manifesto e *service worker* |
| Texto vindo de fora | Pode virar código na página | Inserir como texto, nunca como HTML |

Deslizar uma linha da lista pede decidir a direção nos primeiros pixels. O chat espera 8 px e só assume o gesto se o movimento horizontal for 1,2 vez maior que o vertical.

## Da pesquisa

**Diretriz não é experimento.** Quase tudo sobre agentes em 2025 e 2026 é opinião de quem projeta. Ainda serve, desde que a força esteja escrita ao lado.

**Leitura de código não vê a tela.** A revisão achou muitos defeitos, mas alturas e distâncias eram estimativas.
