Início rápido
=============

Neste tutorial rápido, nós iremos construir uma aplicação [jQuery][JQUERY] com o auxílio da biblioteca [jQuery TOAD][TOAD].

> Trata-se de uma página que contém um botão para exibir uma mensagem pré-definida como alerta, e outro botão que exibe a mesma mensagem, porém como o texto de um elemento `<h1>`.

É bem simples, mas servirá para exemplificar nossa proposta. Em outros tutoriais nós iremos evoluir pra algo melhor, de acordo com que formos introduzindo novos conceitos.

Lembrando que, o que chamamos aqui de [jQuery TOAD][TOAD] é o conjunto da biblioteca [JavaScript][JAVASCRIPT] mais essa documentação. Porque não se trata apenas de código, mas de conceitos para desenvolvimento de aplicações usando [jQuery][JQUERY].

Então vamos lá!

# Criando o código inicial

## O arquivo "index.html"

Crie um arquivo `index.html` com o seguinte conteúdo:

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
  <meta charset="utf-8">
  <script type="text/javascript">
    var __TOAD__ = 'MYAPP'
  </script>
</head>

<body data-controller="my">
  <button data-events="click=>onClickMessage">Diga olá por alerta!</button>
  <button data-events="click=>onClickH1">Diga olá no H1!</button>
  <h1>A mensagem virá aqui em baixo:</h1>
  <h1 data-message></h1>
  <script src="https://unpkg.com/jquery@2.2.4/dist/jquery.js"></script>
  <script src="https://unpkg.com/jquery-toad/dist/jquery-toad.js"></script>
  <script src="my-controller.js"></script>
</body>

</html>
```

## A controller JavaScript

Crie também um arquivo `my-controller.js` com o seguinte conteúdo:

```js
var register = MYAPP.require('@').Controller;

function MyController() {
    var message = 'Olá mundo jQuery TOAD!';

    this.onClickMessage = function () {
        alert(message);
    }

    this.onClickH1 = function () {
        $('h1[data-message]').text(message);
    }
}

register({
    name: 'my',
    ctor: MyController
});
```

Isso é tudo o que precisamos. Abra o arquivo `index.html` em seu navegador preferido e você verá dois botões:

[[assets/quickstart/dois-botoes.png]]

Clicando no primeiro um alerta exibirá a mensagem _"Olá mundo jQuery TOAD!"_.
Clicando no segundo a mesma mensagem será atribuída a um título `<h1>` logo abaixo dos botões na própria página.

> Na verdade a mensagem será apresentada em um segundo `<h1>`, porque já existirá um contendo o texto **"A mensagem virá aqui em baixo:"**.

# Entendendo os conceitos básicos

Após você experimentar a aplicação funcionando em seu navegador, e ver com os próprios olhos a [jQuery TOAD][TOAD] em ação, vamos agora entender algums conceitos básicos.

O que construímos em termos de aplicação não é tão útil assim, porém é mínimo o suficiente pra falarmos dos conceitos que queremos propor com o uso dessa biblioteca ao desenvolver aplicações [jQuery][JQUERY].

## 1. Não misture HTML com JavaScript

Com exceção das linhas de `6` a `8` no aquivo `index.html` (iremos falar sobre isso logo abaixo) não temos código [JavaScript][JAVASCRIPT] misturado com [HTML][HTML] (isso também se aplica pra código [CSS][CSS]).

Isso também é percebido nas linhas `12` e `13` também do arquivo `index.html`:

```html
<button data-events="click=>onClickMessage">Diga olá por alerta!</button>
```

Aqui ao invés de usar a propriedade [HTML][HTML] `onclick` (que é específica para o fim) nós usamos uma sintaxe um pouco diferente que é fornecida pela biblioteca [jQuery TOAD][TOAD]. A vantagem dessa sobre sobre a `onclick`, é que na `onclick` nós precisamos incluir código [JavaScript][JAVASCRIPT], e nessa segunda abordagem na verdade o que estamos fazendo é informando que um evento chamado `onClickMessage` deve ser acionado ao ocorrer o evento `onclick` nativo do elemento [HTML][HTML] em si. Mas não informamos um código, porque o mesmo está em outro arquivo (`my-controller.js`).

Todo o código [JavaScript][JAVASCRIPT] em sí é carregado de arquivos específicos.
Veja isso nas linhas de `16` a `18` no arquivo `index.html`.

```html
<script src="https://unpkg.com/jquery@2.2.4/dist/jquery.js"></script>
<script src="https://unpkg.com/jquery-toad/dist/jquery-toad.js"></script>
<script src="my-controller.js"></script>
```

O resultado disso é que seus arquivos ficam muito mais legíveis. É muito mais fácil você trabalhar nesse arquivo sabendo que o que está contido nele é puramente código HTML.

## 2. Controle sua visão

Quando apresentamos a primeira regra, `1 - Não misture HTML com JavaScript`,
o que queremos dizer é muito mais amplo, queremos dizer: **"Não misture, mas separe as coisas"**.

Separe o que é código de apresentação (a visão do usuário), ou seja, o próprio HTML, do que é o código que controla a sua aplicação, isso é o seu código [JavaScript][JAVASCRIPT].

Esse é o princípio do MVC _(Model, View e Controller - Modelo, Visão e Controlador)_, e nós propomos o uso desse conceito para desenvolver suas aplicações [jQuery][JQUERY]. E a biblioteca [jQuery TOAD][TOAD] te ajuda a fazer isso.

Veja que na linha `11` do arquivo `index.html` anotamos algo na tag `<body>`:

```html
<body data-controller="my">
```

Com isso [jQuery TOAD][TOAD] já sabe ligar esse elemento [HTML][HTML] `<body>` a um objeto [JavaScript][JAVASCRIPT] correspondente, neste caso identificado por **`my`**.

[Saiba mais sobre MVC nesse artigo.][MVC]




<!-- Links -->
[JQUERY]: https://jquery.com "jQuery"
[TOAD]: https://github.com/e5r/jquery-toad "jQuery TOAD"
[JAVASCRIPT]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript
[HTML]: https://developer.mozilla.org/pt-BR/docs/Web/HTML
[CSS]: https://developer.mozilla.org/pt-BR/docs/Web/CSS
[MVC]: MVC "Artigo sobrre MVC"
