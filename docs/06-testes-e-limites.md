# Testes e limites

**Em resumo:** testes baratos pegam elemento ausente e cópia velha. Eles não veem layout, contraste, teclado nem gesto. Essa parte dependeu de conferência no navegador, e o aparelho de verdade ficou sem prova registrada.

## O que os testes automáticos cobriam

O arquivo `chat/teste/interface.test.mjs` roda sem navegador, só lendo os arquivos. São cinco conferências:

1. Todo identificador que os scripts principais procuram existe na página.
2. Cada tela registrada tem sua seção.
3. Tokens, componentes e scripts carregam na ordem certa.
4. A cópia da biblioteca no chat é igual à fonte.
5. As abas levam a rotas que o chat trata.

Sem framework nem compilação, renomear um elemento não gera erro. O primeiro teste cobre esse buraco.

Na pasta de testes do assistente não há teste de tela. Os que existem cobrem cálculo, conferência de texto, banco e serviço.

## O que foi conferido no navegador

As telas foram abertas em tamanho de computador e de celular. A largura de referência era 375 px, nos dois temas. Gestos de arrastar foram exercitados com eventos de toque simulados.

Como a pasta de telas do chat era servida ao vivo, editar ali mudava o que estava em uso. O desenvolvimento passou a acontecer numa cópia, publicada só no fim.

## O que não foi testado

| Item | Por que importa |
|---|---|
| Teclado, área segura e deslizar com o dedo num iPhone | O gesto só foi exercitado com eventos simulados |
| Teclado e barra de abas num Android | O código prevê o caso, sem prova |
| Notificação em celular, ponta a ponta | O registro de arquitetura lista push em celular como não testado |
| Leitor de tela e navegação só por teclado | Nenhum teste encontrado |
| Contraste na tela renderizada | Só cálculo sobre as cores; barras translúcidas mudam com o fundo |
| Efeito das mudanças no uso | Não houve medida antes e depois |

## Falhas visíveis na leitura do código

Encontradas ao preparar este texto e não corrigidas:

- A folha da biblioteca não tem nome acessível. A do assistente tem.
- O menu de ações fecha com Esc e recebe foco, mas não anda com as setas, como o papel `menu` pede.
- Abas internas do assistente usam `role="tab"` sem painel associado e sem setas.
- Erros são anunciados com a mesma prioridade baixa dos avisos comuns e somem em 7 s, sem botão de fechar.
- O corte em 900 px é por largura. Um tablet largo recebe alvos de 36 px e campos de 15 px, embora seja de toque. Faltou combinar largura com `pointer: coarse`.
- Avisos comuns descem do topo e os de Desfazer do assistente sobem de baixo.

## O que fazer da próxima vez

Um iPhone e um Android na mão antes de publicar. Contraste calculado como teste sobre os tokens. Conferência de cópia nos dois aplicativos. Um percurso inteiro só com teclado.
