No decorrer do projeto, para uma melhor organização do código e eficiência durante o coding, foi desenvolvida uma minibiblioteca javascript para auxiliar a construção do jogo como um todo. O compartamento dessa biblioteca é descrito a seguir:

### Lazy loaders
Para carregar modelos a partir de objetos, foi desenvolvido um método que pode ser encadeado de forma a trazer mais significado semântico ao código. Dessa forma, para carregar um modelo utiliza-se o método `extensão(nomedomodelo)`, ou seja, para carregar um modelo a partir de um objeto, utiliza-se `app.obj('wolf').load()`, que carrega o modelo `wolf.obj`, adicionando-o na cena. Para realizar interações entre e depois o carregamento, existe o encadeamento de funções lineares. Não há ordem para realizar o encadeamento, e os possíveis encadeamentos são os seguintes:
```js
app.obj('models/wolf')
   .scale(0.5) // Escala o objeto carregado na mesma proporção Padrão: 1
   .before(function (obj) {}) // Executa a função informada antes da adição do objeto a cena, passando o objeto como parâmetro
   .after(function (obj) {}) // Executa a função informada após a adição do objeto a cena, passando o objeto como parâmetro
   .texture(texture) // Aplica a textura informada no parâmetro ao objeto que será carregado
   .skinning([colors] : optional) //Disponível apenas para jsons, mapeia um esquelo ao objeto informado, colorindo o objeto com o array de cores quando informado
   .load() // É onde efetivamente carrega-se o modelo, é um encadeamento obrigatório
```

Sendo assim, um exemplo válido na bibliteca seria:
```js
app.obj('models/deer')
   .scale(0.01)
   .before(obj => {
      obj.position.setX(10)
   })
   .load()
// OU Compactamente :)
app.obj('models/deer').scale(0.01).before(obj => obj.position.setX(10)).load()
```