# Introdução

Veja o código da _action_ `Sobre()` no controlador `BlogController`:

```csharp
public void Sobre()
{
	var context = this.HttpContext;
	context.Response.Write("<html>");
	context.Response.Write("<body>");
	context.Response.Write("Este é um blog de resenhas culturais.");
	context.Response.Write("</body>");
	context.Response.Write("</html>");
	context.Response.End();
}
```

Esse método é um exemplo do problema que queremos resolver agora: a  mistura promíscua entre HTML e código C#. Mas porquê essa mistura não é desejada? Você consegue pensar em algumas razões? Reflita um pouco antes de passar para o próximo tópico.

## Motivos para separar HTML do C#

Aqui eu fiz uma compilação de alguns motivos importantes para separar seu HTML do código C#.

- uma página em um site tem um código bem mais elaborado que o que fizemos até agora. Para podermos focar no resultado, ignoramos uma série de coisas fundamentais na montagem do HTML. Veja por exemplo o código fonte desta [página](https://www.alura.com.br/cursos-online-programacao) da Alura. Olha quanta coisa tem aqui nesse HTML!! (_abra o código fonte da página e role o código fonte pra ver a qtde de coisas..._). Imagina se tivéssemos que colocar esse código todo dentro de um método?
- atualmente o fluxo de trabalho de um site ou aplicação web envolve vários profissionais. Tem o profissional de UX que faz o levantamento junto do usuário e define como o site vai ser disponibilizado. Depois aparece o profissional de design, que traduz essas necessidades em um desenho em alto nível e depois monta um wireframe (protótipo) a partir destes desenho. Em seguida tem o profissional de front-end que gera o HTML e suas tecnologias relacionadas para implementar esse desenho. Em paralelo o profissional de backend (você) vai implementando o código necessário para tornar as páginas dinâmicas. Repare que na maioria das vezes não é você quem vai mexer no HTML! Você vai pegar um arquivo e usá-lo para sua funcionalidade! Do jeito que está o cara que fez o HTML vai ter que abrir seu código e jogar lá dentro o HTML. Muito bizarro!
- Outro problema que posso citar é o da geração do HTML e sua sintaxe. Imagina se eu esqueço algum caracter ou coloco algo em locais diferentes? Como o código está dentro de uma string, eu não tenho qualquer auxílio do editor para ajudar a gerar uma sintaxe válida, ou pelo menos com poucos problemas.

Todos esses problemas existem justamente porque o código está misturado! Não sei se convenci vocês, mas vamos buscar essa separação usando o framework ASP.NET MVC.

## Isolando o HTML em seu próprio arquivo

De imediato vou criar uma página HTML aqui no projeto chamada `sobre.html` para separar os dois. Como vão surgir muitos arquivos HTML, vou colocar todos esses arquivos em uma pasta. Vou chamá-la de `Views` para ficar com o nome completo do padrão MVC.

Agora preciso chamar dentro do método `Sobre()` esse arquivo. Aqui se torna útil nosso conhecimento da API `System.IO`. Vamos aproveitar para revisar essa API. Como faço para abrir um arquivo e lê-lo? Veja o código abaixo e repare que abro um arquivo e leio seu conteúdo até o fim.

```csharp
public string Sobre()
{
	var caminhoArquivo = Server.MapPath("~/Views/sobre.html");
	using (var file = System.IO.File.OpenRead(caminhoArquivo))
	using(var leitor = new StreamReader(file))
	{
		return leitor.ReadToEnd();
	}
}
```

Algumas observações legais:

1. precisei modificar o retorno do método para `string` para retornar a resposta desejada. Depois voltaremos nesse assunto.
1. para pegar o caminho onde a aplicação está executando usamos o método estático `MapPath()` disponível na classe `Server`.
1. agora toda modificação no HTML fica isolada nesse arquivo. Posso inclusive fazer isso com a aplicação no ar! Teste isso!
1. enquanto escrevia o HTML, o próprio VS me ajudou a completar as tags e mostrar erros

Testo e ok, tudo certo. Vamos continuar a separação.

## Como tratar páginas dinâmicas

Agora vamos atacar a outra página HTML que está embutida no método `Lista()` do controlador `PostController`. Lembrando o código:

```csharp
[Route("posts/{categoria?}")]
public void Lista(string categoria)
{
	var lista = new List<Post>
		{
			new Post{ Id=1, Titulo="007 - O Espião que me avama", Categoria="Filmes"},
			new Post{ Id=2, Titulo="Cassino Royale", Categoria="Filmes"},
			new Post{ Id=3, Titulo="Inferno", Categoria="Livros"},
			new Post{ Id=4, Titulo="Fear of the Dark", Categoria="Músicas"},
			new Post{ Id=5, Titulo="Ciranda, Cirandinha", Categoria="Músicas"},
		};
	if (!string.IsNullOrEmpty(categoria))
	{
		//filtra por categoria
		lista = lista.Where(p => p.Categoria.ToUpper() == categoria.ToUpper()).ToList();
	}

	//A PARTIR DAQUI PRECISAMOS COLOCAR NO HTML!
	var context = this.HttpContext;
	context.Response.Write("<html>");
	context.Response.Write("<ul>");
	foreach (var post in lista)
	{
		context.Response.Write($"<li>{post.Titulo} - {post.Categoria}</li>");
	}
	context.Response.Write("</ul>");
	context.Response.Write("</html>");
	context.Response.End();
}
```

Até separei a parte em que o método se utiliza de classes do modelo, manipulando-as para gerar as informações necessárias para montar a resposta para a requisição. Esse processo será muito comum em seu desenvolvimento com aplicações ASP.NET MVC: O controlador obtém objetos do modelo, os manipula e executa regras de negócio específicas à requisição, e em seguida monta a resposta adequada.

Porém, ATENÇÃO! Olhe que na parte que separei para ser o HTML ainda tem um loop sendo executado para iterar na lista de posts. Opa, isso não dá pra fazer em HTML! Quem fazia isso eram os web forms, lembra? Mas já discutimos aqui que não queremos voltar a eles.

Então o framework nos trouxe uma outra maneira de separar o HTML em arquivos específico E poder executar código. O nome desse arquivo é **Razor View Page**. Vamos criar uma e comentar depois.

Abaixo a anatomia de uma Razor view page:

```html
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title></title>
</head>
<body>
    <div>
    
    </div>
</body>
</html>
```

Calma, não me bate! Não estou te enganando. Esse código foi gerado pelo VS quando criei um novo item. É praticamente todo HTML. Com apenas uma coisinha no começo, tá vendo? Um bloco de código delimitado por `@{ }`. É justamente esse símbolo `@` (arroba) que vai informar que o que estiver lá dentro das chaves deve ser tratado como um código a ser executado.

Então vou transferir a parte de baixo da divisão para o arquivo. Assim:

```html
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Resenha Cultural - Blog</title>
</head>
<body>
    <h1>Lista de posts</h1>
    <ul>
        @foreach (Caelum.Fn23.WebAppZerada.Negocio.Post post in ViewBag.Posts)
        {
            <li>{post.Titulo} - {post.Categoria}</li>
        }
    </ul>
</body>
</html>
```

Repare que o VS não reconhece `ViewBag`. O problema que está acontecendo é porque o VS precisa importar alguns namespaces do Razor para ajudar na compilação. Fazemos isso no arquivo de configuração `web.config` que deve ficar dentro da pasta `Views`.

```xml
<?xml version="1.0"?>

<configuration>
  <configSections>
    <sectionGroup name="system.web.webPages.razor" type="System.Web.WebPages.Razor.Configuration.RazorWebSectionGroup, System.Web.WebPages.Razor, Version=3.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35">
      <section name="host" type="System.Web.WebPages.Razor.Configuration.HostSection, System.Web.WebPages.Razor, Version=3.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" requirePermission="false" />
      <section name="pages" type="System.Web.WebPages.Razor.Configuration.RazorPagesSection, System.Web.WebPages.Razor, Version=3.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" requirePermission="false" />
    </sectionGroup>
  </configSections>

  <system.web.webPages.razor>
    <host factoryType="System.Web.Mvc.MvcWebRazorHostFactory, System.Web.Mvc, Version=5.2.3.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" />
    <pages pageBaseType="System.Web.Mvc.WebViewPage">
      <namespaces>
        <add namespace="System.Web.Mvc" />
        <add namespace="System.Web.Mvc.Ajax" />
        <add namespace="System.Web.Mvc.Html" />
        <add namespace="System.Web.Routing" />
      </namespaces>
    </pages>
  </system.web.webPages.razor>

  <appSettings>
    <add key="webpages:Enabled" value="false" />
  </appSettings>

  <system.webServer>
    <handlers>
      <remove name="BlockViewHandler"/>
      <add name="BlockViewHandler" path="*" verb="*" preCondition="integratedMode" type="System.Web.HttpNotFoundHandler" />
    </handlers>
  </system.webServer>

  <system.web>
    <compilation>
      <assemblies>
        <add assembly="System.Web.Mvc, Version=5.2.3.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" />
      </assemblies>
    </compilation>
  </system.web>
</configuration>
```

> ### ATENÇÃO!
>
> Repare que agora temos 2 arquivos `Web.config`! Um para a configuração da aplicação como um todo. Outro para a configuração das views. É comum haver erros em sua aplicação porque está colocando a configuração de uma coisa em outra. Portanto, fique atento ao mexer nesses arquivos!

Por fim coloco o mesmo código de carregamento de arquivo no final do método `Lista()`, mudando seu retorno para string. Vamos testar!

Ops, não era isso o que eu queria! O foreach não está sendo executado. Porquê? Porque estamos retornando uma string! Então o que eu devo retornar afinal?

Vamos usar o próprio framework para escolher um tipo que representa o resultado da action. E esse tipo é o `ActionResult`. Mas essa é uma classe abstrata. Então tenho que usar algum filho desta. Cada filho representa um tipo específico de resposta, e o filho que vamos usar é o `ViewResult`. Essa classe representa **toda resposta HTML**. Então vamos lá! Retorno o tipo ViewResult no método e no `return` crio uma instância dela. A única propriedade que preciso informar é qual a view. No nosso caso `lista`. Assim:

```csharp
[Route("posts/{categoria?}")]
public ViewResult Lista(string categoria)
{
	var lista = new List<Post>
		{
			new Post{ Id=1, Titulo="007 - O Espião que me amava", Categoria="Filmes"},
			new Post{ Id=2, Titulo="Cassino Royale", Categoria="Filmes"},
			new Post{ Id=3, Titulo="Inferno", Categoria="Livros"},
			new Post{ Id=4, Titulo="Fear of the Dark", Categoria="Músicas"},
			new Post{ Id=5, Titulo="Ciranda, Cirandinha", Categoria="Músicas"},
		};
	if (!string.IsNullOrEmpty(categoria))
	{
		//filtra por categoria
		lista = lista.Where(p => p.Categoria.ToUpper() == categoria.ToUpper()).ToList();
	}

	ViewBag.Posts = lista;
	return new ViewResult { ViewName = "lista.cshtml" };
}
```

Ao rodar a aplicação temos o seguinte erro:

```
The view 'lista.cshtml' or its master was not found or no view engine supports the searched locations. The following locations were searched:
~/Views/Posts/lista.cshtml.aspx
~/Views/Posts/lista.cshtml.ascx
~/Views/Shared/lista.cshtml.aspx
~/Views/Shared/lista.cshtml.ascx
~/Views/Posts/lista.cshtml.cshtml
~/Views/Posts/lista.cshtml.vbhtml
~/Views/Shared/lista.cshtml.cshtml
~/Views/Shared/lista.cshtml.vbhtml
```

Repare em duas coisas:
- o arquivo já está sendo pesquisado com a extensão `cshtml`; então não precisamos informá-la
- o arquivo está sendo pesquisado em locais embaixo de `Views/Posts` ou `Views/Shared`

Vamos fazer essas duas modificações (criar uma pasta chamada `Posts` embaixo de `Views` e remover a extensão `cshtml`)! Mas ao testar novamente a aplicação, outro erro aparece. Só que agora um erro que indica que o foreach está sendo executado! Uhú! Não se esqueça: novos erros são indicação de progresso!

O erro está dizendo que `ViewBag` não foi inicializado. Ué, mas nós não criamos? Hmmm, na verdade não. Olha só. O ViewBag que usamos é da classe `Controller` e o ViewBag que está sendo usado na view é da instância que construímos. Temos que transferir o ViewBag de um pro outro. Isso já é realizado pelo método `View()`, disponível na classe `Controller`. Então vamos usá-lo!!

O código final do método `Lista()` fica assim:

```csharp
[Route("posts/{categoria?}")]
public ViewResult Lista(string categoria)
{
	var lista = new List<Post>
		{
			new Post{ Id=1, Titulo="007 - O Espião que me amava", Categoria="Filmes"},
			new Post{ Id=2, Titulo="Cassino Royale", Categoria="Filmes"},
			new Post{ Id=3, Titulo="Inferno", Categoria="Livros"},
			new Post{ Id=4, Titulo="Fear of the Dark", Categoria="Músicas"},
			new Post{ Id=5, Titulo="Ciranda, Cirandinha", Categoria="Músicas"},
		};
	if (!string.IsNullOrEmpty(categoria))
	{
		//filtra por categoria
		lista = lista.Where(p => p.Categoria.ToUpper() == categoria.ToUpper()).ToList();
	}

	ViewBag.Posts = lista;
	return View("lista");
}
```

Agora já funciona a view! Mas está mostrando uma lista com textos fixos. É porque precisamos usar `@` também nas tags `<li>` assim:

```html
<li>@post.Titulo - @post.Categoria</li>
```

## Conclusão

Nessa série saímos de uma aplicação web sem nada e fomos evoluindo aos pouquinhos até chegar a uma aplicação ASP.NET MVC5 com quase os mesmos artefatos que o template utilizado pelo Visual Studio. Com uma diferença: agora você sabe na prática para que serve cada elemento, cada arquivo, cada pasta!
