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

Duas observações: 1) precisei modificar o retorno do método para `string` para retornar a resposta desejada. 2) para pegar o caminho onde a aplicação está executando usamos o método estático `MapPath()` disponível na classe `Server`.

Testo e ok, tudo certo. Vamos continuar a separação.

## Como tratar páginas dinâmicas



