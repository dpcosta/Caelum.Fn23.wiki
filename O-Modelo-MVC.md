# Introdução
Na [primeira parte dessa introdução](Home), mostramos a necessidade de criar aplicações web que estejam o mais aderentes ao protocolo HTTP possível. Lembre-se que o protocolo HTTP baseia-se no modelo requisição-resposta, e que toda requisição possui um endereço vinculado. Então a aplicação deve capturar esse endereço, tratá-lo através de códigos específicos e enviar uma resposta adequada (não necessariamente HTML, mas em sua maioria sim). Imagine esse processo como um fluxo de atendimento de requisições, ou como denominado na documentação ASP.NET _pipeline de requisição_.

A primeira atividade do pipeline de requisição é capturar os endereços das requisições e mapeá-los nos códigos específicos. Esse processo é chamado de **Roteamento**. Mas **como** mapear?

## Implementando o roteamento

Imagine que desejamos tratar os seguintes caminhos (que a partir de agora denominaremos rotas):

- `posts`: lista todos os posts 
- `posts/musicas`: lista os posts da categoria Músicas
- `sobre`: mostra uma página com informações sobre o blog

O ASP.NET possui uma API para tratar do roteamento de uma aplicação web. Ela fica no namespace `System.Web.Routing`. Vamos usar a classe `Route` para representar uma rota e como ela é tratada dentro da aplicação.

```csharp
var todosPosts = new Route("posts", new PostsRouteHandler());
var postsMusica = new Route("posts/musica", new PostsRouteHandler());
var sobre = new Route("sobre", new InfoBlogRouteHandler());
```