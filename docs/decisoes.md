# Decisões

Cada item traz a escolha, o motivo, a alternativa, a evidência e o que faria mudar. Onde as fontes não registram a alternativa, "no lugar de" diz o que a escolha exclui.

## 1. O código calcula e confere; o modelo escreve

- **Por quê:** o modelo local citou, em teste com dados fictícios, economia de juros que não existia nos fatos.
- **No lugar de:** deixar o modelo fazer as contas.
- **Evidência:** a conferência marcou os valores inventados. O mesmo desenho aparece no [guia do Banco Mundial](https://worldbank.github.io/ai4data/cookbook/ai-ready-dissemination/trust).
- **Mudaria se:** nada previsto; vale também para modelo maior.

## 2. Decisão antes da prosa, no celular

- **Por quê:** o texto longo empurrava as sugestões para várias telas abaixo.
- **No lugar de:** reescrever a tela. Bastou reordenar com CSS.
- **Evidência:** convergência de produtos; a distância era estimativa.
- **Custo:** a ordem visual difere da ordem do HTML. Leitor de tela e tecla Tab seguem a segunda.
- **Mudaria se:** um teste com teclado mostrasse confusão.

## 3. Desfazer em vez de confirmar

- **Por quê:** quase tudo era local e reversível, e pedir confirmação para tudo cansa.
- **No lugar de:** diálogo em cada ação. Ele ficou para excluir e para enviar dados à nuvem.
- **Evidência:** diretrizes HAX e Apple; sem estudo do prazo ideal.
- **Mudaria se:** ações com efeito externo entrassem no fluxo.

## 4. Uma voz, especialistas recolhidos

- **Por quê:** ninguém quer administrar um comitê.
- **No lugar de:** conversa entre agentes à vista; personagens com nome.
- **Evidência:** fraca, um pré-print e um estudo de 2018.
- **Mudaria se:** o uso mostrasse que a pessoa vai direto ao especialista.

## 5. Uma pergunta por tela no roteiro inicial

- **Por quê:** formulário longo aumenta o peso percebido.
- **No lugar de:** página única de perfil; entrevista só em chat.
- **Evidência:** média, vinda de amostragem de experiência e prática de produto.
- **Mudaria se:** fosse preciso revisar muitas respostas de uma vez.

## 6. HTML, CSS e JavaScript sem framework

- **Por quê:** um comando subia tudo, sem compilação, e o código servido era o código lido.
- **No lugar de:** framework com componentes.
- **Custo:** a tela inteira se redesenhava a cada ação. Foco, texto digitado e blocos abertos se perdiam. É a raiz comum de quatro defeitos graves apontados na revisão.
- **Mudaria se:** a atualização por cartão não resolvesse a perda de estado.

## 7. Visual do iOS

- **Por quê:** convenção conhecida, celular primeiro.
- **No lugar de:** identidade própria, que pediria decidir escala e densidade do zero.
- **Evidência:** decisão de projeto. A pesquisa não achou fonte primária sobre escala tipográfica dos produtos.
- **Mudaria se:** o público fosse outro. O contraste dos cinzas deve mudar de todo jeito.

## 8. A mesma barra nos dois aplicativos

- **Por quê:** quem entrava no assistente não tinha caminho de volta ao chat.
- **No lugar de:** um link solto; fundir os dois códigos.
- **Evidência:** teto de cinco destinos na [diretriz do Android](https://developer.android.com/design/ui/mobile/guides/layout-and-content/layout-and-nav-patterns).
- **Mudaria se:** surgisse um sexto destino. Ele iria para "Mais".

## 9. Biblioteca por cópia sincronizada

- **Por quê:** quatro arquivos, dois repositórios, nenhuma compilação.
- **No lugar de:** pacote; servir de um aplicativo para o outro.
- **Evidência:** funcionou, e uma cópia ficou uma versão atrás sem alarme.
- **Mudaria se:** houvesse um terceiro aplicativo ou mais de uma pessoa editando.

## 10. Rede primeiro, sem guardar dados

- **Por quê:** a tela mudava com frequência, e número velho de dinheiro ou tarefa é pior que tela vazia.
- **No lugar de:** cache primeiro, que abre mais rápido.
- **Evidência:** decisão registrada no código.
- **Mudaria se:** o uso sem rede virasse requisito.
