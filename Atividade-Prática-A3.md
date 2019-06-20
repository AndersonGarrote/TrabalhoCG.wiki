Nessa etapa, o grupo deu continuidade ao código criado na fase anterior e implementou todos os requisitos pedidos pelo Professor da disciplina, os requisitos são:
* Implementação de uma curva na cena: movimento ou objeto;
* Shader próprio incluindo o modelo de iluminação e tonalização phong.

Mais adiante será descrito como o grupo atendeu cada requisito.

O código da fase anterior já contia o modelo de iluminação e tonalização Gouraud, implementado no vertex shader (vphong.glsl). Com isso, as primeiras mudanças dessa fase foram:
* Mover o modelo de iluminação e tonalização do vertex shader para o fragment shader (fphong.glsl). Desse modo, o vertex shader recebe as normais das faces, multiplica pela matriz normalMatrix e envia o resultado para o fragment shader. Anteriormente o vertex shader utilizava esse resultado para calcular a iluminação e tonalização no formato do modelo de Gouraud, mas para o modelo Phong, esse calculo não deve ser mais feito no vertex shader.
* O fragment shader por sua vez recebe os resultados do vertex shader e utiliza esses resultados em seus cálculos para realizar a iluminação e tonalização seguindo o modelo de Phong.

Após finalizar essa parte, já era possível observar os resultados do modelo de iluminação e tonalização Phong, atendendo ao requisito **Shader próprio incluindo o modelo de iluminação e tonalização phong.**

Sobre a utilização de uma curva na cena, o grupo decidiu criar um salto para frente e para cima (formando uma curva bidirecional). Para isso, foi utilizado o algoritmo de Bézier para criar uma curva com os seguintes três pontos de controle:
* Ponto 1: x = 0.0 , y = 0.054 , z = 0.0;
* Ponto 2: x = 0.0 , y = 0.25 , z = 0.05;
* Ponto 3: x = 0.0 , y = 0.054 , z = 0.1;

O valor de x não é alterado, pois o grupo modelou o salto para ser bidirecional: z (para frente) e y (para subir) 

O valor y representa a altura do salto, no ponto 1 e 3 o valor y é 0.054, pois o ponto central do boneco tem valor y = 0.054 para ele ficar sobre o plano/chão de lego e com isso os pontos de controle devem possuir no minimo esse valor para o boneco não ficar dentro do chão durante o salto. No ponto 2, o valor de y é maior que 0.054 para que o boneco suba durante o salto.

O valor z representa a distancia percorrida no salto, no ponto inicial o valor é 0.0, depois passa pela altura máxima na metade do salto e termina a uma distancia de 0.1 da posição inicial.

Para o salto respeitar a posição e direção atual do boneco antes da curva, o ponto inicial e o ângulo de rotação do boneco são armazenados antes de começar o salto. Esses valores são utilizados na criação da matriz de transformação, o ponto inicial é utilizado na translação e o ângulo de rotação é utilizado na rotação.

Conforme a tecla de espaço é pressionada, o algoritmo de Bézier calcula os pontos da curva formada pelos três pontos de controle e retorna o ponto atual, esse ponto retornado é multiplicado pela matriz de transformação para calcular o ponto real que o objeto deve estar. O resultado dessa multiplicação é substituída na posição do boneco e em seguida é feito a atualização da tela para exibir o boneco na nova posição.

Se durante o salto, a tecla de espaço parar de ser pressionada, o boneco cai no chão de lego, exatamente na posição x e z atual o salto, apenas o valor da altura (y) volta a ser o valor normal de 0.054.

A maior parte da implementação desse salto/curva aconteceu na classe Player. Com isso, é possível observar o salto do boneco ao pressionar e segurar a tecla de espaço. Atendendo ao requisito **Implementação de uma curva na cena: movimento ou objeto;**.

Como essa Atividade A3 tinha menos requisitos para serem atendidos, o grupo realizou quase toda a implementação dos requisitos em conjunto, após o término das aulas de Computação Gráfica.

Portando, todos os requisitos pedidos na **Atividade Prática - A3** foram realizadas como descrito anteriormente e dentro do prazo estipulado. Foi requisitado também:
* A documentação da fase na Wiki, descrição e indicação dos requisitos atendidos: feito exatamente nesse documento.