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
            new Post{ Id=2, Titulo="Cassino Royale", Categoria="Filmes"},
            new Post{ Id=3, Titulo="Inferno", Categoria="Livros"},
            new Post{ Id=4, Titulo="Fear of the Dark", Categoria="Músicas"},
            new Post{ Id=5, Titulo="Ciranda, Cirandinha", Categoria="Músicas"},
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

## A solução Web Form

Historicamente, a primeira tentativa da Microsoft de criar aplicações Web foi através dos Web Forms, que era, a grosso modo, uma migração do Windows Forms para a Web, com todo aquele modelo de eventos e controles visuais. Como é essa maneira? Olhem aqui. Vou pegar o mesmo arquivo `HTML`, renomeá-lo para a extensão `ASPX`. E vou separar o código HTML do código C# delimitando esse último com os símbolos `<%` e `%>`. Por último vou precisar incluir uma tag no início do arquivo indicando que a linguagem a ser executada no servidor é `C#`, assim:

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
        var lista = new List<Post>
        {
            new Post{ Id=1, Titulo="Highway to Hell", Categoria="Músicas"},
            new Post{ Id=2, Titulo="Cassino Royale", Categoria="Filmes"},
            new Post{ Id=3, Titulo="Inferno", Categoria="Livros"},
            new Post{ Id=4, Titulo="Fear of the Dark", Categoria="Músicas"},
            new Post{ Id=5, Titulo="Ciranda, Cirandinha", Categoria="Músicas"},
        };
        var artigos = "";
        foreach(var post in lista)
        {
            artigos += $"<li>{post.Titulo} - {post.Categoria}</li>";
        }
        %>
        <%=artigos%>
    </ul>
</body>
</html>
```

O problema é que ainda não temos uma classe chamada `Post`. Vamos criá-la dentro de uma pasta chamada `Negocio`. É nessa pasta que vamos colocar todas as classes que representam algum conceito do negócio que queremos solucionar.

```csharp
namespace Caelum.Fn23.Blog.Negocio
{
    public class Post
    {
	public int Id { get; set; }
	public string Titulo { get; set; }
	public string Resumo { get; set; }
	public string Categoria { get; set; }
    }
}
```

Além disso, para que a página `index.aspx` reconheça essa classe é preciso incluir como segunda linha o código abaixo:
```
<%@ Import Namespace="Caelum.Fn23.Blog.Negocio" %>
```

Pronto, agora nossa aplicação está executando código dentro de uma página web. Só que esse tipo de desenvolvimento se mostrou bastante ruim, por que ele estimula uma mistura muito promíscua do código HTML com o código C#. E quando uma página ficava mais complicada, isso tornava a manutenção bastante frágil. 

O fato era que esse tipo de solução já existia com o ASP, PHP e JSP, por exemplo, e ela havia se mostrado insuficiente. Que alternativas existem para esse tipo de desenvolvimento? Uma delas foi usar os tipos definidos no ASP.NET. Como?

## Solução via HttpApplication

Repare o que desejo fazer: a cada chamada do navegador quero responder com a execução de um código, e depois montar o HTML específico. Então existe um fluxo aqui: o navegador faz uma solicitação e o nosso programa responde. E esse ciclo se repete sempre que o usuário quiser nova requisição. Quem é responsável por dar seguimento nesse fluxo?

Mostrei que quem recebe as solicitações do navegador é o IIS Express, certo? Em seguida ele as repassa para nossa aplicação. Como? O ASP.NET na implementação _.NET Framework_ as repassa através de **eventos**, da mesma maneira que uma aplicação Windows Forms. Portanto, para tratar uma requisição (e conseguir implementar minha funcionalidade) preciso vincular meu código a algum desses eventos.

Mas quais eventos são esses? E onde vou conseguir capturá-los? A resposta está numa classe do ASP.NET chamada [HttpApplication](https://docs.microsoft.com/dotnet/api/system.web.httpapplication). Essa classe posssui vários eventos que são disparados pelo IIS durante o fluxo de uma requisição. Ótimo, e como pego uma instância dessa classe? No modelo ASP.NET eu tenho que usar um arquivo `Global.asax`, que vai representar nossa aplicação HTTP.

Então adiciono um item no projeto, escolho `Global Application Class` e nomeio com `Global`. Será gerada uma classe chamada `Global` que herda de `HttpApplication`.

O evento que vou escolher é o `BeginRequest`, que acontece quando uma requisição vai começar a ser tratada. O método que vou usar é o `Application_BeginRequest()`. Primeiro vou copiar o código da página ASPX pra cá. E agora, como faço para disponibilizar essa lista no navegador?

Agora é que começamos a aprofundar nosso conhecimento na API do ASP.NET. Porque vou precisar saber as classes que representam o [modelo HTTP](https://tools.ietf.org/html/rfc2616) aqui. E a primeira classe será aquela que representa a resposta HTTP, chamada `HttpResponse`. Onde uma instância dela está disponível? Na requisição! E ela fica disponível como uma propriedade estática de `HttpContext`.

Assim eu escrevo na resposta através de um método `Write()`, passando como argumento a string `artigos`. Mas ainda preciso dizer que já terminei de tratar a requisição, finalizando com o método `End()`. E o código final do método fica desse jeito:

```csharp
protected void Application_BeginRequest(object sender, EventArgs e)
{
	var lista = new List<Post>
	{
            new Post{ Id=1, Titulo="Highway to Hell", Categoria="Músicas"},
            new Post{ Id=2, Titulo="Cassino Royale", Categoria="Filmes"},
            new Post{ Id=3, Titulo="Inferno", Categoria="Livros"},
            new Post{ Id=4, Titulo="Fear of the Dark", Categoria="Músicas"},
            new Post{ Id=5, Titulo="Ciranda, Cirandinha", Categoria="Músicas"},
	};
	var artigos = "";
	foreach (var post in lista)
	{
		artigos += $"<li>{post}</li>";
	}
	//mas como disponibilizar essa lista no navegador?
	HttpContext.Current.Response.Write(artigos);
	HttpContext.Current.Response.End();
}
```

> ### Mas a resposta ficou feia!
> Pra indicar ao navegador que queremos exibir uma resposta HTML, precisamos envolver a resposta em tags `<html>` e `<ul>`. Isso é feito colocando o código abaixo.
>
> ```
> HttpContext.Current.Response.Write("<html>");
> HttpContext.Current.Response.Write("<ul>");
> HttpContext.Current.Response.Write(artigos);
> HttpContext.Current.Response.Write("</ul>");
> HttpContext.Current.Response.Write("</html>");
> ```

## Onde foi parar o index.aspx?

Contudo, um problema que inseri com a solução HttpApplication é que agora TODA requisição é respondida pelo código do evento BeginRequest. Péssimo, né? Quero ser capaz de responder requisições de maneiras diferentes, dependendo do que o usuário queira fazer. E agora?

Podemos criar uma condição no método `Application_BeginRequest()` para só responder a lista de posts se o endereço não tiver nenhum caminho (por exemplo `/index.aspx`). Onde consigo visualizar o caminho associado à requisição?

Já vimos que existe uma classe para representar uma resposta HTTP (`HttpResponse`). A outra parte (a requisição em si) está representada pela classe `HttpRequest` e fica na propriedade `Current.Request`. Dentro da classe HttpRequest existe uma propriedade do tipo string chamada `Path` que contém o valor do caminho solicitado na requisição. Observe que toda requisição possui um endereço (ou URI) vinculado a ela. 

> Por exemplo a URL abaixo...
>
>```
>https://www.alura.com.br/carreira/desenvolvedor-net-erudito
>```
>
>... é identificada através das seguintes partes:
>
>* o protocolo utilizado é a parte `https://`
>* o nome do servidor é `www.alura.com.br`; algumas vezes essa parte também vem com a identificação da porta acessada
>* o caminho é o que fica após a definição do servidor; no caso `/carreira/desenvolvedor-net-erudito`
>
> Portanto, nesse exemplo a propriedade `Current.Request.Path` irá conter o valor `/carreira/desenvolvedor-net-erudito`.

Então vamos usar essa propriedade na condição assim:

```csharp
protected void Application_BeginRequest(object sender, EventArgs e)
{
	if (HttpContext.Current.Request.Path == "/")
	{
		var lista = new List<Post>
		{
			new Post{ Id=1, Titulo="Highway to Hell", Categoria="Músicas"},
                        new Post{ Id=2, Titulo="Cassino Royale", Categoria="Filmes"},
                        new Post{ Id=3, Titulo="Inferno", Categoria="Livros"},
                        new Post{ Id=4, Titulo="Fear of the Dark", Categoria="Músicas"},
                        new Post{ Id=5, Titulo="Ciranda, Cirandinha", Categoria="Músicas"},
		};
		var artigos = "";
		foreach (var post in lista)
		{
			artigos += $"<li>{post}</li>";
		}
		//mas como disponibilizar essa lista no navegador?
		HttpContext.Current.Response.Write(artigos);
		HttpContext.Current.Response.End();
	}
}
```

Pronto! Desse jeito temos as duas funcionalidades atendidas pela aplicação. Posso até criar uma terceira. Por exemplo vou criar uma novo item Web Form chamado `musicas.aspx` onde quero listar apenas os artigos cujo categoria é música.

Quando crio esse item eu recebo duas partes:

1. a página aspx onde devo colocar o HTML e o código dinâmico (como já fizemos em index.aspx)
1. uma classe que herda de `System.Web.UI.Page` com o mesmo nome do item para o que é chamado **code behind**

Opa! Então posso colocar meu código que vai filtrar a lista de artigos por música no _code behind_...

```csharp
public partial class musicas : System.Web.UI.Page
{
	protected List<Post> Posts { get; private set; }

	protected void Page_Load(object sender, EventArgs e)
	{
		Posts = new List<Post>
		{
			new Post{ Id=1, Titulo="Highway to Hell", Categoria="Músicas"},
			new Post{ Id=2, Titulo="Cassino Royale", Categoria="Filmes"},
			new Post{ Id=3, Titulo="Inferno", Categoria="Livros"},
			new Post{ Id=4, Titulo="Fear of the Dark", Categoria="Músicas"},
			new Post{ Id=5, Titulo="Ciranda, Cirandinha", Categoria="Músicas"},
		};
		//imagina que a lista vêm do banco de dados!!
		Posts = Posts.Where(p => p.Categoria == "Músicas").ToList();
	}
}
```
...e depois acessar sua propriedade na página aspx.

```html
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="musicas.aspx.cs" Inherits="Caelum.Fn23.WebAppZerada.musicas" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <h1>Blog</h1>
    <p>Artigos disponíveis na categoria Música</p>
    <ul>
    <% 
        foreach (var post in Posts)
        {
            Response.Write($"<li>{post.Titulo} - {post.Categoria}</li>");
        }
                
    %>
    </ul>
</body>
</html>
```

Legal! Assim obtenho a separação que gostaria, além do fato de poder implementar quantas funcionalidades quiser. Essa é a abordagem das aplicações web baseadas em Web Forms.

Massss..... porque então essa abordagem não foi reforçada pela Microsoft com o passar dos anos?

## Problemas arquiteturais do Web Forms

A abordagem de Web Forms possui alguns problemas em sua origem. São eles:

### 1º - Web Forms nasceu para ser uma solução baseada em... formulários!
Por formulários queremos dizer janelas, os famosos forms do Windows. Nesses formulários colocamos controles visuais como botões, campos, painéis, etc., e depois escrevemos código para tratar os diversos eventos desejados. O único problema é que uma aplicação web deve implementar o modelo HTTP e por definição esse modelo é baseado em ações que o usuário solicita que se materializam em requisições do navegador e o servidor as responde. Nem todas essas ações exigem a atuação de um formulário. Contudo, numa aplicação Web Forms **toda requisição precisa passar por um formulário**!

Uma página Web Form tem um acoplamento fortíssimo entre o formulário visual (aspx) e o código por trás dele (code behind). Isso faz com que o desenvolvedor precise entortar a aplicação para lidar com/preencher esse gap. Ou criar serviços com itens ashx. Mesmo assim mantém-se o fato de que o propósito original de uma arquitetura Web Form é uma solução baseada em views/formulários para atender um modelo requisição/resposta. Isso gera alguns efeitos colaterais...

### 2º - Segundo a especificação HTTP, HTML não é a única resposta possível
Segundo a especificação HTTP, é possível retornar [formatos diferentes](https://tools.ietf.org/html/rfc2616#section-14.17), como JSON, XML, etc., ou apenas códigos de status diferentes, como 303 e 500, por exemplo.

### 3º - Não há possibilidade de mudar a view ou os dados sem grandes mudanças
Uma requisição pode determinar que, dependendo das regras de negócio, irá usar dados/views diferentes.

### 4º - Dificuldade de testar automaticamente o formulário
É muito complicado instanciar uma página ASPX, pois ela herda de `System.Web.UI.Page` e um cenário de testes vai precisar carregar todas as dependências com essa classe.

Vistos todos esses problemas o que fazer? Queremos seguir dois princípios em uma aplicação web:

- Por ser uma **aplicação**, a solução deve implementar diversas funcionalidades
- Por ser **web**, a solução deve estar o mais aderente possível ao modelo HTTP, que como vimos acima, começa com uma requisição e espera uma resposta. Nas palavras da [especificação HTTP](https://tools.ietf.org/html/rfc2616):

> "The HTTP protocol is a request/response protocol. A client sends a
   request to the server in the form of a request method, URI, and
   protocol version, followed by a MIME-like message containing request
   modifiers, client information, and possible body content over a
   connection with a server. The server responds with a status line,
   including the message's protocol version and a success or error code,
   followed by a MIME-like message containing server information, entity
   metainformation, and possible entity-body content."

Vamos explorar [uma solução](O+Modelo+MVC) com base nesses dois princípios em seguida.

