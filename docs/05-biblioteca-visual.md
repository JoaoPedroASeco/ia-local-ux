# Biblioteca visual compartilhada

**Em resumo:** quatro arquivos, 47 KB sem compressão, nenhuma dependência e nenhuma etapa de compilação. Cada aplicativo carregava a sua cópia, e os dois mostravam a mesma barra de navegação. O código está na pasta `ui` de [ia-local](https://github.com/JoaoPedroASeco/ia-local).

| Arquivo | Conteúdo |
|---|---|
| `tokens.css` | Variáveis `--ui-`: cores, tipografia, raios, alturas de toque, áreas seguras, animação |
| `componentes.css` | Classes `ui-`: navegação, listas, botões, campos, folhas, avisos |
| `ui.js` | Navegação, avisos, folhas, menus, 59 ícones, teclado |
| `marca.svg` | Ícone dos dois aplicativos |

*Token* é uma decisão visual guardada em variável: a tela pede "cor de destaque" e o valor muda num lugar só.

## Linguagem visual

A referência foi o iOS: fundo cinza com células brancas, listas agrupadas como as dos Ajustes, barras translúcidas, folhas que sobem de baixo. O uso previsto era no celular, e as convenções já são conhecidas. A cor de destaque, verde-azulada, é própria.

- **Tipografia:** onze estilos, de 11 a 34 px. O texto corrido tem 17 px no celular e 15 px a partir de 900 px.
- **Fonte:** a do sistema, sem download.
- **Movimento:** 160, 280 e 420 ms, com uma curva comum. Com a preferência por menos movimento, tudo cai para 1 ms.
- **Tema escuro:** definido junto com o claro, pela preferência do sistema. A cor da barra do navegador também muda.

## Uma navegação só

A barra tinha cinco destinos: Chat, Assistente, Estúdio, Aprender e Mais. Cinco é o teto da diretriz do Android, que também manda trocar a barra inferior por trilho lateral em tela grande ([lido](https://developer.android.com/design/ui/mobile/guides/layout-and-content/layout-and-nav-patterns)). As diretrizes da Apple para barras não foram lidas na pesquisa.

| Largura | Navegação entre aplicativos | Dentro do assistente |
|---|---|---|
| Até 899 px | Abas embaixo, 50 px mais a área segura | Controle segmentado com cinco seções |
| 900 px ou mais | Trilho de 76 px à esquerda | Barra lateral com todas as telas |

Dois níveis exigem nomes diferentes. A barra global já usava "Mais", então a seção equivalente do assistente virou "Recursos".

O mesmo assistente abria em dois endereços: direto na porta dele ou por um caminho dentro do chat. Por isso a função de navegação recebe os prefixos de fora, e as telas, o manifesto e o *service worker* (o script que permite abrir o aplicativo sem rede) usam endereços relativos.

## Componentes que resolvem problemas de celular

**Folha.** Usa o elemento `<dialog>` nativo, que prende o foco e fecha com Esc. Sobe de baixo no celular e aparece no centro no computador. Arrastar a alça mais de 90 px para baixo fecha. No assistente, folha com texto digitado não fecha com toque fora: um aviso manda usar Cancelar.

**Aviso com Desfazer.** O aviso comum fica 3,2 s. Com ação, fica pelo menos 8 s e não some enquanto o ponteiro está nele. O assistente tinha versão própria, de 10 s, com um recurso a mais: ao limpar uma lista, os itens somem da tela na hora e só são apagados quando o prazo acaba. Se a página fecha antes, o pedido sai mesmo assim.

**Teclado do celular.** Segundo o comentário do código, no iPhone o teclado cobre a parte de baixo sem mudar a altura de `100dvh`. A biblioteca lê `window.visualViewport`, grava a altura livre em `--ui-altura-visivel` e esconde as abas enquanto se digita. Campo de seleção fica de fora, porque abre uma roda em vez do teclado.

**Área segura.** É a margem que o aparelho reserva para o recorte da câmera e o traço inferior. Exige `viewport-fit=cover` na página e `env(safe-area-inset-*)` nas barras, folhas e avisos.

**Toque.** Altura mínima de 44 px no celular e 36 px a partir de 900 px. Campos com 16 px ou mais, porque abaixo disso o iPhone costuma ampliar a página ao focar. As duas regras entraram como conhecimento geral de plataforma, sem verificação própria. Exceções na biblioteca: busca (36 px), segmentos e botão do aviso (32 px), botão pequeno (30 px). O assistente ampliou a área de toque de botões pequenos com um pseudoelemento invisível de 44 px, sem mudar o desenho.

## Contraste: o erro herdado

O limite usual da WCAG para texto comum é 4,5:1. A tabela aplica a fórmula da norma aos valores dos tokens. É cálculo de 30/12/2026, sem medição na tela.

| Cor | Claro, sobre branco | Claro, sobre cinza | Escuro, sobre preto | Escuro, sobre célula |
|---|---|---|---|---|
| Destaque | 5,02 | 4,50 | 10,14 | 8,21 |
| Texto secundário da biblioteca | **3,62** | **3,46** | 7,18 | 6,59 |
| Texto terciário da biblioteca | **2,39** | **2,33** | **3,50** | **3,61** |
| Rótulo de aba inativa (10 px) | **3,26** | **2,92** | 7,31 | 5,93 |
| Texto secundário no assistente | 6,65 | 5,96 | 7,18 | 6,59 |
| Texto terciário no assistente | 5,22 | 4,68 | 5,44 | 5,22 |

Em negrito, o que fica abaixo de 4,5; o destaque sobre cinza dá 4,497, no limite. A pesquisa já tinha apontado 3,1 a 3,6:1 no texto de apoio da tela antiga do assistente, justamente onde ficam autoria e ressalvas. A biblioteca copiou os cinzas do iOS e repetiu a falha. O assistente sobrescreveu as duas cores na folha de estilo dele. O chat herdou os valores da fonte.

Os campos trocaram o contorno por fundo cinza, que difere do branco em 1,15:1. O pedido para limites de componentes é 3:1.

## Por que cópia sincronizada

Eram dois aplicativos em repositórios separados, servidos direto do disco. Um pacote npm criaria publicação, versão e instalação para quatro arquivos. Servir a biblioteca de um aplicativo para o outro faria o assistente perder o visual se o chat caísse. Essa comparação é leitura nossa; as fontes registram só a escolha.

O script copia da fonte para a pasta `ui` do aplicativo e grava num arquivo a impressão digital de cada item (início do sha256):

```
node ui/sincronizar.mjs --para <pasta web>
node ui/sincronizar.mjs --conferir <pasta web>
```

O segundo comando termina com erro se alguma cópia difere. Regra: ninguém edita a cópia.

**O que a cópia não resolve:** avisar que ficou velha. No desmonte, o chat estava na versão 1.1 e o assistente na 1. Faltavam doze ícones, sem quebrar nada, mas o teste automático cobria apenas o chat.
