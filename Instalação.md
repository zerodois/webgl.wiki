# "Instalação"
### Execução estática
Como dito anteriormente, o projeto é feito basicamente para rodar em navegador. Sendo assim, para ver o projeto em execução, você pode simplesmente baixar o código através [desse](https://github.com/zerodois/webgl/archive/master.zip) link ou da opção de download do Github.

Você ainda executar aquele clone maroto do projeto, com o comando `$ git clone https://github.com/zerodois/webgl.git`. Após isso, é só abrir o arquivo index.html através de um navegador e ver a mágica acontecer B|

### Execução dinâmica
Como o projeto utiliza modelos 3D salvos em arquivo `.obj`, a leitura desses aquivos é realizada através de requisições a arquivos disponíveis online no próprio repositório do projeto (inception). Para executar o código inteiramente em localhost, você deve alterar o arquivo webgl.json, alterando o servidor fonte para `localhost:<porta-do-servidor>`.