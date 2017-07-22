# Quadribol project
<p align="center">
  <img src="https://raw.githubusercontent.com/zerodois/webgl/master/docs/quadribol.jpg" align="center" height="200">
</p>

Bem vindo a Wiki do projeto Quadribol!

Este projeto está em desenvolvimento e tem a proposta de criar um jogo com temática de quadribol utilizando WebGL e Three.js.

O grupo integrante do projeto é composto por [mim](https://github.com/zerodois) e também pelo [Abner](https://github.com/mistakenn) e esperamos que ao fim do projeto ele esteja muito bacaninha. :)

## Definições do jogo
O jogo tem como proposta inicial simular o treino de um apanhador de um time de quadribol. O apanhador possui a exclusiva resposabilidade de apanhar o pomo de ouro, um objeto voador que se move de maneira muito rápida e aleatória (também conhecido como bicho piruleta).

Sendo assim o jogador controla um apanhador e deve capturar o pomo da maneira mais rápida possível. Não existe tempo limite por enquanto, e todos os desenvolvedores (todos os dois) têm interesse em inserir suporte a multiplayer em breve. :smile: 

## Controles
A movimentação atualmente é similar a um FPS, onde o ponteiro do mouse é responsável por controlar a câmera, em primeira pessoa, e a teclas W, S, A e D movem o personagem para frente, trás, esquerda e direita, respectivamente, além do SHIFT, que dá muito mais velocidade quando se movendo para frente.

Para controle do voo são utilizadas as teclas ESPAÇO e C, respectivamente para subir e descer, e o clique direito do mouse levanta a mão do apanhador para que a captura do pomo seja feita.

### Recursos utilizados
 * 4 texturas totais: uma utilizada na bruxinha da plateia, uma no estádio, outra na varinha de ajuda (ativada via cheat) e a última no chão, sendo a textura do estádio várias imagens mapeadas via .mtl;
 * 4 sons distintos: Música de vitória e ambiente (trilha sonora de Harry Potter), além do som do pomo de ouro e do vento;
 * 8 objetos na cena: mão e vassoura controladas pelo player, a bruxa da plateia e seu patrono, o estádio, o pomo de ouro, o chão e a varinha de ajuda, sendo o chão um objeto simples;
 * 2 objetos animados: O pomo de ouro e a mão controlada pelo jogador;
 * Colisões calculadas: Mão com pomo de ouro, para a conclusão do game, e do jogador com o estádio, para limitar a área de voo para personagem