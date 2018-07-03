Início rápido
=============

Neste tutorial rápido, você vai aprender a criar uma aplicação [jQuery][JQUERY] com o auxílio da biblioteca [jQuery TOAD][TOAD].

# A estrutura de pastas

A forma como você organiza seu código não importará muito no funcionamento da aplicação, desde que você referencie os arquivos corretamente. Por outro lado, a forma como você organiza seu código influencia muito na leitura e entendimento da aplicação para o desenvolvedor, e por isso influencia muito na [manutenibilidade][MANUTENIBILIDADE] da mesma.

Dessa forma nós sugerimos organizar seu código da seguinte forma:

```
[root]/
  components/
  controllers/
  utils/
  index.html
  index.js
```

## A pasta "[root]"

Essa é sua pasta raiz onde ficarão os arquivos de sua aplicação [Front-End][FRONTBACKEND] (ex: `assets`, ou `public`). Considerando que seu projeto envolva uma parte [Back-End][FRONTBACKEND] e outra [Front-End][FRONTBACKEND], você terá uma pasta específica para o [Front-End][FRONTBACKEND], em outros casos pode ser a própria pasta rais do projeto.

## A pasta "components"

Aqui FICARÃO nossos componentes de interface.

## A pasta "controllers"

Aqui ficarão nossos controladores de páginas.

> **PS**: *Fica esquisito em português né? Mas são nossas controllers*.

## A pasta "utils"

Aqui ficarão nossos utilitários.

## O arquivo "index.html"

É o HTML de sua página.

> Aqui não tratamos de desenvolver aplicações [SPA][SPA] (como [Angular][ANGULAR], [AngularJS][ANGULARJS], [Ember][EMBER] ou [Vue.js][VUEJS]). Portanto, consideramos que cada página de sua aplicação utilizará a estrutura proposta.

## O arquivo "index.js"

O arquivo [JavaScript][JAVASCRIPT] de inicialização de sua aplicação. Mais à frente você verá que isso não é obrigatório, mas é sempre bom ter um ponto de inicialização, e se você precisar, esse será o recomendado.

# Um exmplo

Neste exemplo nós iremos criar uma simples página que contém um botão para exibir uma mensagem pré-definida como alerta, e outro botão que exibe a mesma mensagem, porém como o texto de um elemento `<h1>`.

É bem simples, mas servirá para exemplificar nossa proposta. Em outros tutoriais nós iremos evoluir pra algo melhor, de acordo com que formos introduzindo novos conceitos.

Então vamos lá!

1. Crie o arquivo `index.html` com o seguinte conteúdo:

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

  <!-- [APP SCRIPTS] -->
  <script src="controllers/my-controller.js"></script>

</body>
</html>
```

2. Crie também o arquivo `controllers/my-controller.js` com o seguinte conteúdo:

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

Se você abrir seu arquivo `index.html` no navegador, verá dois botões:

[[assets/quickstart/dois-botoes.png]]

Clique em cada um e veja que está funcionando.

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
