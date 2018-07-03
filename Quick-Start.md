Início rápido
=============

Neste tutorial rápido, nós iremos criar uma simples página que contém um botão para exibir uma mensagem pré-definida como alerta, e outro botão que exibe a mesma mensagem, porém como o texto de um elemento `<h1>`.

É bem simples, mas servirá para exemplificar nossa proposta. Em outros tutoriais nós iremos evoluir pra algo melhor, de acordo com que formos introduzindo novos conceitos.

Então vamos lá!

## O arquivo "index.html"

Crie um arquivo `index.html` com o seguinte conteúdo:

```html
<!DOCTYPE html>
<html>
<head>
  <script type="text/javascript">
    __TOAD__ = 'MYAPP'
  </script>
</head>
<body data-controller="my">
  <button data-events="click=>onClickMessage">Diga olá por alerta!</button>
  <button data-events="click=>onClickH1">Diga olá no H1!</button>
  <h1></h1>

  <script src="https://unpkg.com/jquery@2.2.4/dist/jquery.js"></script>
  <script src="https://unpkg.com/jquery-toad/dist/jquery-toad.js"></script>

  <script src="my-controller.js"></script>
</body>
</html>
```

## A controller JavaScript

Crie também um arquivo `my-controller.js` com o seguinte conteúdo:

```js
MYAPP.namespace('myapp', function () {
    var $ = MYAPP.$jq,
        Controller = MYAPP.require('@').Controller;

    function MyController() {
        this.message = 'Olá mundo jQuery TOAD!'
    };

    MyController.prototype.onClickMessage = function () {
        var ctrl = $(this).controller();

        alert(ctrl.message);
    }

    MyController.prototype.onClickH1 = function () {
        var ctrl = $(this).controller();

        $('h1').text(ctrl.message);
    }

    Controller({
        name: 'my',
        ctor: MyController
    });
});
```

Abra o arquivo `index.html` em seu navegador preferido, e verá dois botões:

[[assets/quickstart/dois-botoes.png]]

Clicando em cada um deles você verá que será exibida uma mensagem _"Olá mundo jQuery TOAD!"_ de duas formas diferentes,
a primeira em um alerta, e outra em um `<h1>` na própria página.

<!-- Links -->
[JQUERY]: https://jquery.com "jQuery"
[TOAD]: https://github.com/e5r/jquery-toad "jQuery TOAD"
[MANUTENIBILIDADE]: https://pt.wikipedia.org/wiki/Manutenibilidade
[FRONTBACKEND]: https://pt.wikipedia.org/wiki/Front-end_e_back-end
[JAVASCRIPT]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript
[SPA]: https://pt.wikipedia.org/wiki/Aplicativo_de_p%C3%A1gina_%C3%BAnica
[ANGULAR]: https://angular.io
[ANGULARJS]: https://angularjs.org/
[EMBER]: https://www.emberjs.com/
[VUEJS]: https://vuejs.org/
