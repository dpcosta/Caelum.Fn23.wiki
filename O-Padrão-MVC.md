# Introdução
Na [primeira parte dessa introdução](Início+do+desenvolvimento+web), mostramos a necessidade de criar aplicações web que estejam o mais aderentes ao protocolo HTTP possível. Lembre-se que o protocolo HTTP baseia-se no modelo requisição-resposta, e que toda requisição possui um endereço vinculado. Então a aplicação deve capturar esse endereço, tratá-lo através de códigos específicos e enviar uma resposta adequada (não necessariamente HTML, mas em sua maioria sim). Imagine esse processo como um fluxo de atendimento de requisições, ou como denominado na documentação ASP.NET _pipeline de requisição_.

A primeira atividade do pipeline de requisição é capturar os endereços das requisições e mapeá-los nos códigos específicos. Esse processo é chamado de **Roteamento**. Mas **como** mapear?

## Implementando o roteamento

Imagine que desejamos tratar os seguintes caminhos (que a partir de agora denominaremos rotas):

- `posts`: lista todos os posts 
- `posts/filmes`: lista os posts da categoria Filmes
- `blog/sobre`: mostra uma página com informações sobre o blog

O ASP.NET possui uma API para tratar do roteamento de uma aplicação web. Ela fica no namespace `System.Web.Routing`. Vamos usar a classe `Route` para representar uma rota e como ela é tratada dentro da aplicação.

```csharp
var todosPosts = new Route("posts", new PostsRouteHandler());
var postsMusica = new Route("posts/musica", new PostsRouteHandler());
var sobre = new Route("blog/sobre", new InfoBlogRouteHandler());
```

As classes `PostsRouteHandler` e `InfoBlogRouteHandler` implementam a interface `IRouteHandler`. Por exemplo veja o código da primeira:

```csharp
public class PostsRouteHandler : IRouteHandler
{
	public IHttpHandler GetHttpHandler(RequestContext requestContext)
	{
		var segmentos = requestContext.HttpContext.Request.Path.Split('/');
		var categoria = string.Empty;
		if (segmentos.Length == 3)
		{
			categoria = segmentos[2];
		}
		return new PostsHandler() { Categoria = categoria };
	}
}
```

Essa classe verifica se existe um terceiro segmento no caminho da requisição. Se houver, o interpreta como o valor da categoria e instancia o objeto `PostsHandler` com uma propriedade `Categoria`. É no código de `PostsHandler` que reside o tratamento das requisições relacionadas a posts. Esse agrupamento (todas requisições que começam com `posts`) foi decidido por mim.

```csharp
public class PostsHandler : IHttpHandler
{
	public string Categoria { get; set; }
	public bool IsReusable => true;

	public void ProcessRequest(HttpContext context)
	{
		var lista = new List<Post>
			{
				new Post{ Id=1, Titulo="007 - O Espião que me avama", Categoria="Filmes"},
				new Post{ Id=2, Titulo="Cassino Royale", Categoria="Filmes"},
				new Post{ Id=3, Titulo="Inferno", Categoria="Livros"},
				new Post{ Id=4, Titulo="Fear of the Dark", Categoria="Músicas"},
				new Post{ Id=5, Titulo="Ciranda, Cirandinha", Categoria="Músicas"},
			};
		if (!string.IsNullOrEmpty(this.Categoria))
		{
			//filtra por categoria
			lista = lista.Where(p => p.Categoria.ToUpper() == Categoria.ToUpper()).ToList();
		}
		
		//mas como disponibilizar essa lista no navegador?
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
}
```

O mesmo será feito para as classes `InfoBlogRouteHandler` e `InfoBlogHandler`. Para organizar melhor meu código, coloquei todas as classes relacionadas a roteamento e tratamento de requisições na pasta `RouteHandlers`, ok?

Mas onde essas rotas vão ser colocadas para que a aplicação passe a tratá-las? Toda aplicação ASP.NET possui uma coleção de rotas que ela atende. Essa coleção fica disponível na propriedade estática `Routes` dentro de `RouteTable`. Assim, basta adicionar as rotas criadas nessa coleção através do código abaixo...

```csharp
var rotas = RouteTable.Routes;
rotas.Add(new Route("posts", new PostsRouteHandler()));
rotas.Add(new Route("posts/filmes", new PostsRouteHandler()));
rotas.Add(new Route("blog/sobre", new InfoBlogRouteHandler()));
```

...que será colocado no evento de inicialização da aplicação, representado pelo método `Application_Start()`.

Pronto! Agora conseguimos configurar e customizar o pipeline de requisição de nossa aplicação! E como já vimos que a solução Web Forms traz mais problemas que soluções, vamos remover as páginas aspx de nosso projeto. Tchau, Web Forms!

## Avançando as melhorias

Mas nossa aplicação ainda tem vários problemas:

- se eu tiver que ver posts de outras categorias, meu _handler_ não vai atender
- quando tivermos que atender novas rotas, precisaremos criar novas classes que implementam `IRouteHandler` e `IHttpHandler`
- o código HTML voltou a residir dentro de classes C#. Isso é péssimo para o processo de criação de páginas HTML

Vamos tratar esses problemas um de cada vez.

## Posts de várias categorias

O ideal é que eu pudesse atender todas essas requisições:

- `posts/filmes`
- `posts/músicas`
- `posts/livros`

Isto é, conseguir mostrar os posts de cada categoria enviada no segundo segmento da rota. Como fazer? Eu poderia usar expressões regulares para extrair essa parte, mas o próprio ASP.NET já solucionou isso pra gente. Fez isso através das **rotas com template**. Uma rota com template possui parâmetros, que serão substituídos pela rota específica. Para criar uma rota com template indicamos na string o parâmetro delimitando-o com chaves. No método `Application_Start()`:

```csharp
var rotas = RouteTable.Routes;
rotas.Add(new Route("posts", new PostsRouteHandler()));
rotas.Add(new Route("posts/{categoria}", new PostsRouteHandler()));
rotas.Add(new Route("blog/sobre", new InfoBlogRouteHandler()));
```

E como recuperar esse parâmetro no `PostsRouteHandler`? Através do dicionário `Values`, que fica dentro de `requestContext.RouteData`:

```csharp
public class PostsRouteHandler : IRouteHandler
{
	public IHttpHandler GetHttpHandler(RequestContext requestContext)
	{
		var categoria = string.Empty;
		if (requestContext.RouteData.Values.ContainsKey("categoria"))
		{
			categoria = requestContext.RouteData.Values["categoria"].ToString();
		}
		return new PostsHandler() { Categoria = categoria };
	}
}
```

Pronto! Assim eu consigo atender requisições para diferentes categorias. Observe que assim tornei as rotas dinâmicas. Mas existem restrições! Todo parâmetro de rota deve ser delimitado por algum valor literal (no nosso exemplo usei o `/`).

## Criação de novas rotas

Suponha que agora eu queira atender uma nova rota:

- `usuario/login`

Para isso precisarei implementar pelo menos duas novas classes: uma que implementa `IRouteHandler` e outra que implementa `IHttpHandler`. E depois amarrá-las no método `Application_Start()`:

```csharp
rotas.Add(new Route("usuario/login", new UsuariosRouteHandler());
```

Mas antes de começar a fazer isso, vamos parar e pensar. Será que toda vez vou ter que fazer isso? Pelamor! Não! Tenha piedade! Seria muuuuito bom se houvesse alguma alma caridosa que fizesse isso pra mim!!

E existe, gente! A Microsoft! Olha o raciocínio deles: se eu já tenho rotas com templates, eu posso definir um padrão de comportamento para todos os atendimentos de requisição.

Esse padrão é o seguinte:  para as rotas que minha aplicação deve atender...

- `posts`: lista todos os posts 
- `posts/{categoria}`: lista os posts da categoria Músicas
- `blog/sobre`: mostra uma página com informações sobre o blog
- `usuarios/login`:  mostra uma página de login para um usuário se logar

...a galera da MS padronizou **uma única rota** para todas elas! Isso me lembra com saudades de THE ONE RING TO RULE THEM ALL! Ohhhh, mas que rota sinistra é essa, Daniel!!?? Essa aqui ó:

- `{agrupamento}/{handler}`

Onde _agrupamento_ é `Posts`, `Blog` e `Usuarios`, e _handler_ é o tratamento específico que vou dar para cada requisição, representado pelas implementações de `IHttpHandler`, mais especificamente o método `ProcessRequest()`. Mas é claro que a MS não usou esses nomes né! Usou outros nomes. Para o agrupamento chamou de `controller` e para o handler chamou de `action`. Assim:

- `{controller}/{action}`

E aqui podemos mencionar o padrão MVC, que é a sigla para Model-View-Controller. Cada nome representa uma parte da aplicação, com responsabilidades específicas:

- Model: representa a parte com as classes que modelam a aplicação. Se minha app é uma loja vou ter um modelo com produto, carrinho, cliente, cartão de crédito, etc.. Essas classes provavelmente não vão existir numa aplicação de contratos.
- View: representa a parte usada para a visualização da aplicação pelo usuário (resposta)
- Controller: representa a parte da aplicação que orquestra a requisição com a resposta; por isso o nome, porque ela controla a aplicação

E como colocar o MVC da MS em nossa aplicação?

## Implementando o MVC

### Instalação do MVC através de um gerenciador de pacotes
Primeira coisa que devemos fazer para usar o MVC em nossa app é instalar sua biblioteca. Antigamente isso foi era feito manualmente pelos desenvolvedores. Eles faziam o download das DLLs necessárias e vinculavam referências em seus projetos. O problema dessa abordagem é que quando precisassem instalar/publicar essa aplicação em outra máquina o processo manual deveria se repetir, causando perda de tempo, possíveis falhas e uso de versões diferentes. Isso sem contar com as tarefas de configuração, remoção e atualização dessas bibliotecas. Os problemas associados a esse processo ficou amplamente conhecido como "inferno da dependência" ou, no caso de sistemas Microsoft, [DLL Hell](https://en.wikipedia.org/wiki/DLL_Hell).

A solução encontrada foi automatizar o gerenciamento dos pacotes que a aplicação era dependente. Surgiram os gerenciadores de pacotes. Estes mantém um repositório com as informações de cada pacote (suas dependências, histórico de versões e arquivos para download). Existe um repositório remoto e cada máquina que utiliza o gerenciador de pacotes mantém um repositório local em sua máquina.

A partir do VS 2010, a Microsoft passou a adotar e recomendar o uso do **NuGet Package Manager** e assim ele se tornou o gerenciador de pacotes "oficial" nas aplicações .NET. Seu repositório remoto fica localizado no endereço [nuget.org](http://nuget.org). Lá você encontra as informações acima mencionadas para cada pacote. Quando você criar uma biblioteca que deseje tornar pública, deve publicá-la nesse repositório.

A instalação do MVC através do NuGet é bastante simples. No VS clique em Tools (Ferramentas)\NuGet Package Manager\Manage NuGet Package Manager for Solution... e será aberta no editor uma janela com abas para você pesquisar novos pacotes, verificar os instalados e atualizar as versões.

Vamos clicar em Browse (Pesquisar) e escrever `Microsoft.AspNet.Mvc`. Clique em Install (Instalar) e o processo de instalação será feito, junto com os pacotes que o MVC depende (Razor, Infrastructure, etc.). Será necessário um computador com acesso à internet (a não ser que já exista um repositório local ou na sua rede corporativa).

Pronto! Agora já temos o MVC em nosso projeto.

## Configuração do roteamento

Agora podemos usar o roteamento padrão do MVC. Aquele que tem como rota padrão o template `{controller}/{action}`, lembra?

Para isso vamos remover nossa configuração de roteamento e usar a do MVC através do método de extensão `MapRoute()`, assim:

```csharp
protected void Application_Start(object sender, EventArgs e)
{
	var rotas = RouteTable.Routes;
	rotas.MapRoute(
		name: "Default",
		url: "{controller}/{action}"
	);
}
```

Agora o MVC irá assumir o controle do roteamento através de uma classe `MvcHandler`, que implementa a interface `IHttpHandler` (assim como nós fizemos, lembra?). Quando a aplicação for executada, o MVC, através do método `ProcessRequest()`, vai procurar uma determinada regra para dar tratamento às requisições. Que regra é essa? Vamos explorá-la agora ao executar a aplicação em modo debug.

Coloco um breakpoint aqui no começo do meu método `ProcessRequest()`. E quando coloco a rota `posts/filmes` (ou qualquer outra que estava funcionando) não acontece nada. Ou melhor, ocorre uma mensagem de recurso inexistente. Reparem que o código onde coloquei o breakpoint nem foi executado!

Quero chegar naquele código (é ele que trata minha requisição)! Como? Usando a regra de roteamento padrão do MVC. Qual? Como eu sei a regra do framework MVC vou fazer umas mudanças no meu código para demonstrar, e depois explicitamos a regra, ok?

As mudanças serão:

- mudar o nome da classe `PostsHandler` para `PostsController`
- fazer `PostsController` herdar de `Controller` (dentro de `System.Web.Mvc`), deixando de implementar `IHttpHandler`
- remover a classe `PostsRouteHandler`; ela não será mais necessária (uhú!)
- pegar o contexto Http de uma propriedade chamada `HttpContext` disponível na classe pai `Controller`
- remover as propriedades `Categoria` e `IsReusable`; não serão mais necessárias
- remover o argumento `context` (afinal está vindo de uma propriedade do pai)
- incluir o argumento `categoria` do tipo string

Pronto! Vamos testar?

Hmmm, continua dando erro. Mas olha, se eu colocar aqui `posts/processrequest` tcharam! O código é executado!!! Isso significa que o framework conseguiu achar nossa classe e executar nosso método! Fantástico! Percebam o que eu fiz para que meu código fosse encontrado. Essa é a **regra do roteamento padrão** do MVC:

- o nome das classes que vão controlar as requisições (os controladores) deve ter como sufixo a palavra `Controller`
- os controladores devem herdar de `System.Web.Mvc.Controller`
- os métodos que serão usados para tratar as requisições (as actions) devem ser públicos

Então, dada a importância dessa regra, resolvi destacá-la aqui:

> Quando digitamos um endereço com rota template `{controller}/{action}`, o framework vai procurar uma classe que herda de `Controller`, cujo nome é `{controller}Controller` (sufixo `Controller`). Achando essa classe, irá procurar e executar um método público cujo nome é `{action}`.

## Finalizando a adequação ao padrão MVC

Renomear as pastas, arquivos e métodos. Esse [commit](https://github.com/dpcosta/Caelum.Fn23/commit/4765dece69d18f7a3fbd91bfd0cff11fef2c96e9) representa essa mudança.

## Adequando os posts por categoria

Ainda não atendemos todas as rotas que inicialmente desejávamos. Se você rodar a aplicação e tentar acessar `posts/filmes` por exemplo, vai receber uma mensagem de página não encontrada. Se debugar vai perceber que o código do método `Lista()` não está sendo executado! O que está acontecendo é que agora a regra do MVC está agindo contra nós. O que fazer em casos de exceção?

O framework previu a nececessidade de sobreescrevermos a regra de roteamento padrão para **exceções**. Nesse caso o que vamos fazer é usar um recurso do C# chamado [Attributes](https://docs.microsoft.com/dotnet/csharp/language-reference/language-specification/attributes), que resumidamente é uma maneira de você adicionar características personalizadas aos tipos definidos numa aplicação (na linguagem Java isso é chamado _anotação_).

No método `Lista()` colocamos um atributo chamado `Route`, que exige um argumento do tipo string com a nova rota que será usada para chegar no método. A rota que desejamos é aquela que tínhamos no começo `posts/{categoria}` (com template, lembra?). O método fica assim:

```csharp
[Route("posts/{categoria}")]
public void Lista(string categoria)
{
  //resto do código aqui...
}
```

Uma última coisa que precisamos fazer é habilitar essa configuração no arquivo `Global.asax`, assim:

```csharp
rotas.MapMvcAttributeRoutes();
```

Desse modo, quando executarmos nossa aplicação, as rotas `posts/filmes`, `posts/músicas`, `posts/livros` já serão atendidas corretamente.

Faltou agora completar nossa configuração para a rota `posts`. O que precisamos fazer nesse caso é tornar o parâmetro `{categoria}` **opcional**. Isso é feito através do símbolo `?` (interrogação). Então a configuração da rota fica assim `posts/{categoria?}`.

Teste sua aplicação e veja que todas as rotas desejadas estão funcionando! E melhor, com muito pouco código, repare!

## Criando uma página inicial: valores default para rotas com template
Uma última coisa que está me incomodando é que quando acesso o servidor **sem qualquer rota** recebo uma página de erro. Gostaria de configurar uma página inicial. Por enquanto essa página inicial vai conter um título com o nome do blog (Resenha Cultural).

Então eu tenho duas coisas pra fazer:

- criar um controlador e um método para tratar a requisição de página inicial
- vincular uma rota para chegar nesse controlador e método

Primeiro o controlador e seu método:
```csharp
public class HomeController : Controller
{
	public void Index()
	{
		var context = this.HttpContext;
		context.Response.Write("<html>");
		context.Response.Write("<h1>Resenha Cultural</h1)");
		context.Response.Write("</html>");
		context.Response.End();
	}
}
```

A segunda parte é feita no arquivo `Global.asax`, mais especificamente na definição da rota padrão. Desse jeito:

```csharp
rotas.MapRoute(
	name: "Default",
	url: "{controller}/{action}",
	defaults: new { controller = "Home", action = "Index" }
);
```

Repare o novo argumento `defaults` que indica que se o `{controller}` não for informado na rota, é para usar o valor `Home`. E se `{action}` não for informado é pra usar `Index`.

Pronto! Agora quando executamos e temos uma resposta na página inicial!

## E agora?

O último problema que tínhamos mapeado ainda persiste. Temos HTML misturado com C#! O que fazer? Acompanhe a última parte da série [aqui](Views).