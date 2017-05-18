# Servidores
### Apache
Para execução total em localhost, foi mencionado a execução do projeto em um servidor. Se você deseja executar o projeto em um Apache2 da vida, você provavelmente já sabe, mas deve mover o projeto até a pasta padrão do apache (geralmente a `/var/www/html/`) e alterar o campo o campo `server` no arquivo `webgl.json` para `localhost` apenas. pois o Apache utiliza a porta padrão `80`.

### http-server
Uma solução rápida para quem não tem apache e não quer ter muito trabalho (ninguém merece configurar o Apache do zero). O `http-server` é uma aplicação em Node.js que "sobe" um servidor para arquivos estáticos na pasta indicada. O que é justamente o que queremos fazer. Os detalhes de como instalá-lo encontram-se [neste](https://www.npmjs.com/package/http-server) link. Para instalá-lo é necessário possuir o npm e nodejs instalados. Se você não os possui, [aqui](https://docs.npmjs.com/getting-started/installing-node) tem um tutorial ensinando a instalá-los (embora eu ache que o padrão `$ sudo apt install nodejs-legacy npm` funcione).

Enfim, para subir o servidor, você pode simplesmente rodar `http-server .` na pasta do projeto. Ele vai subir um servidor na porta `:8080` por padrão. Aí é só você mudar o camp `server` do arquivo `webgl.json` para `localhost:8080` ou a porta que você utilizou no http-server.