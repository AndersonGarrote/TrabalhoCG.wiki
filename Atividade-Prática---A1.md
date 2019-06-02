Nessa etapa, foi utilizado o código exemplo01-Qt disponibilizado pelo professor em sala de aula. O grupo entendeu o funcionamento do código e como fazia para exibir um objeto no formato .vtk na tela. 

Com o entediamento do código disponibilizado, o grupo adaptou para exibir um objeto no formato .obj sem a utilização de shaders. As mudanças ocorreram nos códigos GLWidget.cpp e GLWidget.h, todas as mudanças nessa parte foram realizadas em conjunto (Os commits foram feitos por apenas um integrante, por esterem todos editando no mesmo computador), as principais foram:
* Leitura do arquivo sem conhecer o numero de vértices e faces
* A utilização da estrutura vector além de arrays comuns por conta do desconhecimento do numero de vértices e faces
* Transformar as faces quadrangulares em duas faces triangulares

Após finalizar essa parte, já era possível exibir um .obj na tela utilizando um for para percorrer e alterar os valores de todos os vértices. A próxima parte foi escrever os shaders para que o objeto seja exibido utilizando esse meio. As mudanças ocorreram nos códigos GLWidget.cpp e GLWidget.h, essa parte foi feita em conjunto inicialmente e finalizado pelo Anderson.

Com os shaders funcionando, o grupo encaminhou para a finalização dessa etapa, separando todas as tarefas, foram elas:
* Documentação do código (Anderson e Thiago)
* Limpeza de partes desnecessárias do código (Anderson e Thiago)
* Carregamento automático do objeto, sem a necessidade do usuário selecionar o arquivo (Leonardo)
* Escrita da documentação/wiki no GitHub (Leonardo)