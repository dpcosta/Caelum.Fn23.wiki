## Introdução
Primeira coisa: criar um projeto Web usando o template `ASP.NET Web Application (.NET Framework)` **sem selecionar qualquer outra opção!**. 

VS irá criar um projeto web _zerado_: apenas com 2 arquivos:

* `Web.config`
* `packages.config`

Ao executar a aplicação, aproveitar a oportunidade para falar do container do app: IIS Express.

Porém, essa aplicação não faz nada. Queremos inicialmente mostrar uma lista com os artigos do blog. Na maioria das vezes o navegador mostra em suas abas e janelas código HTML. Então vamos criar uma página HTML com essa lista de artigos.

Pronto! Mas peraí, toda vez que eu chamar essa aplicação vai apresentar essa lista. Pra que vou aprender C# e ASP.NET se não vou usar esses benefícios? Quero que minhas páginas sejam dinâmicas, ou seja, que mudem seu conteúdo com o tempo sem precisar de intervenção humana.

Por exemplo quero que os artigos venham de um código C#. Assim:
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Resenha Cultural - Blog</title>
</head>
<body>
    <h1>Página principal do blog</h1>
    <p>Artigos disponíveis</p>
    <ul>
        var lista = new List<Post>
        {
            new Post{ Id=1, Titulo="Highway to Hell", Categoria="Músicas"},
            new Post{ Id=2, Titulo="If You Want Blood", Categoria="Músicas"},
            new Post{ Id=3, Titulo="TNT", Categoria="Músicas"},
            new Post{ Id=4, Titulo="The Jack", Categoria="Músicas"},
        };
        foreach(var post in lista)
        {
            <li>post.Titulo - post.Categoria</li>
        }
    </ul>
</body>
</html>
```
O problema é que se eu mostrar isso no navegador, o código não será executado. Ele será mostrado como um texto puro. Preciso executar esse código! Mas pra isso tenho que colocá-lo dentro de um lugar onde isso possa acontecer. Ou seja, uma classe! Vamos explorar essa idéia.

## A solução dos Web Forms

Historicamente, a primeira tentativa da Microsoft de criar aplicações Web foi através dos Web Forms, que era, a grosso modo, uma migração do Windows Forms para a Web, com todo aquele modelo de eventos e controles visuais. Como é essa maneira? Olhem aqui. Vou pegar o mesmo arquivo `HTML`, renomeá-lo para a extensão `ASPX`. E vou separar o código HTML do código C# delimitando esse último com os símbolos `<%` e `%>`. E também vou precisar incluir uma tag no início do arquivo indicando que a linguagem a ser executada no servidor é `C#`, assim:

```html
<%@ Page Language="C#"%>
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Resenha Cultural - Blog</title>
</head>
<body>
    <h1>Página principal do blog</h1>
    <p>Artigos disponíveis</p>
    <ul>
        <%
        var lista = new List<string>
        {
            "Highway to Hell",
            "If You Want Blood",
            "TNT",
            "Thunderstruck",
        };
        var artigos = "";
        foreach(var post in lista)
        {
            artigos += $"<li>{post}</li>";
        }
        %>
        <%=artigos%>
    </ul>
</body>
</html>
```

Só que esse tipo de desenvolvimento se mostrou bastante ruim, por que ele estimula uma mistura muito promíscua do código HTML com o código C#. E quando uma página ficava mais complicada, isso tornava a manutenção bastante frágil. 

O fato era que esse tipo de solução já existia com o ASP, PHP e JSP, por exemplo, e ela havia se mostrado incompleta. Que alternativas existem para esse tipo de desenvolvimento? Uma delas foi usar os tipos definidos no ASP.NET. Como?

## HttpApplication

Repare o que desejo fazer: a cada chamada do navegador quero responder com a execução de um código, e depois montar o HTML específico. Então existe um fluxo aqui: o navegador faz uma solicitação e o nosso programa responde. E esse ciclo se repete sempre que o usuário quiser nova requisição. Quem é responsável por dar seguimento nesse fluxo?

Mostrei que quem recebe as solicitações do navegador é o IIS Express, que em seguida as repassa para nossa aplicação. Como ele repassa? O ASP.NET na implementação _.NET Framework_ repassa através de **eventos**, da mesma maneira que uma aplicação Windows Forms. Portanto, para tratar uma requisição (e conseguir implementar minha funcionalidade) preciso vincular meu código a algum desses eventos.

Mas quais eventos são esses? E onde vou conseguir capturá-los? A resposta está numa classe do ASP.NET chamada [HttpApplication](https://docs.microsoft.com/dotnet/api/system.web.httpapplication). Essa classe posssui vários eventos que são disparados pelo IIS durante o fluxo de uma requisição. Ótimo, e como pego uma instância dessa classe? No modelo ASP.NET eu tenho que usar um arquivo `Global.asax`, que vai representar nossa aplicação HTTP.

Então adiciono um item no projeto e escolho `Global Application Class` 
