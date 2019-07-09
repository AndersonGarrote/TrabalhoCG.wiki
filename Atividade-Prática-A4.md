Nessa etapa, o grupo deu continuidade ao código criado na fase anterior e implementou quase todos os requisitos pedidos pelo Professor da disciplina, os requisitos são:
* Dois objetos carregados de arquivos
* Cinco objetos no total
* Dois movimentos distintos
* Uma curva de bézier
* Textura em algum modelo obj
* Textura em algum objeto simples
* Shader com cálculo de iluminação phong (em shader próprio)
* Duas posições distintas de câmeras
* Alguma iteração do usuário (teclado ou mouse)
* Um objeto articulado (uso movimento relativo)

Mais adiante será descrito como o grupo atendeu cada requisito.

Os requisitos: Alguma iteração do usuário (teclado ou mouse), duas posições distintas de câmeras e dois objetos carregados de arquivos já foram implementados na Atividade Prática A2, como não houve nenhum mudança em relação ao que foi implementado anteriormente, não será descrito novamente. [Mais informação sobre a atividade prática A2](https://github.com/AndersonGarrote/TrabalhoCG/wiki/Atividade-Pr%C3%A1tica---A2).

Os requisitos: Uma curva de bézier e shader com cálculo de iluminação phong (em shader próprio) já foram implementados na Atividade Prática A3, como não houve nenhuma mudança em relação ao que foi implementado anteriormente, não será descrito novamente. [Mais informações sobre a atividade prática A3](https://github.com/AndersonGarrote/TrabalhoCG/wiki/Atividade-Pr%C3%A1tica-A3).

O requisito: Dois movimentos distintos já foi implementado anteriormente, o primeiro movimento é o de andar com as teclas (W, A, S ou D) que foi implementado na [Atividade Prática A2](https://github.com/AndersonGarrote/TrabalhoCG/wiki/Atividade-Pr%C3%A1tica---A2) e o segundo movimento é o de saltar com a tecla de espaço que foi implementando na [Atividade Prática A3](https://github.com/AndersonGarrote/TrabalhoCG/wiki/Atividade-Pr%C3%A1tica-A3), como não houve nenhuma mudança em relação ao que foi implementado anteriormente, não será descrito novamente.

O código da fase anterior já carregava mais de um objeto, logo, não foi preciso implementar essa funcionalidade, apenas foi necessário adicionar/importar os arquivos .obj, posicionar os objetos nas devidas posições, com a correção de escala e rotação para montar o cenário. Com isso, foi preciso alterar apenas o código GLWidget.cpp. 

No total, foram 9 objetos carregados de arquivo (.obj), sendo eles:
* 1 objeto de chão
* 1 objeto de boneco
* 1 objeto de escrivaninha
* 1 objeto de cadeira
* 1 objeto de laptop
* 1 objeto de lampada 
* 1 objeto de foguete
* 1 objeto de poltrona
* 1 objeto de caixa aberta

Além disso, foram incluídos 8 cubos na cena (4 cubos espalhados pela cena e 4 cubos em volta do personagem), esses cubos são gerados pelo próprio programa, eles não são lidos de nenhum arquivo.

Finalizando essa parte já era atendido a dois requisitos: **Dois objetos carregados de arquivos** e **Cinco objetos no total**. Essa parte foi feita pelo integrante Leonardo.

Para criar o movimento relativo, foram incluídos quatro cubos que orbitam o personagem conforme ele captura os cubos mágicos pela cena, não importa se este se movimenta ou pula, os cubos ficaram rodando em volta do personagem a todo momento. Foi utilizando um _Timer_ para que o processo de cálculo e movimento desses objetos ocorra a todo momento. A nova posição do cubo é calculada por meio das funções seno e cosseno e uma variável _double_ determina qual o ângulo que o objeto se encontra na circunferência em volta ao personagem. Finalizando essa parte já era atendido ao requisito: **Um objeto articulado (uso movimento relativo)**. Essa parte foi feita pelo integrante Thiago.

O grupo tentou realizar o requisito de **Textura em algum modelo obj**, mas houve muita dificuldade em implementar esse requisito no projeto e por fim não foi possível adicionar uma textura em um modelo obj. 

O requisito de **Textura em algum objeto simples** foi implementado nos cubos que estão espalhados pela cena, com as faces sendo passadas para o _shader_ como um buffer de textura, tendo suas coordenadas interpoladas. A implementação pode ser verificada no método _paintCubeGL()_ da classe Objeto. Além disso, foi necessário alterar os arquivos dos shaders para estes exibirem a textura. Esta parte  foi feita pelo integrante Anderson.

Como extra, foi implementado um **Menu de selecão de shader**, que permite trocar o shader de todos os objetos da cena juntos, escolhendo entre os algoritmos Phong e Gouraud. Esta parte foi feita pelo integrante Anderson.

Outro extra, foi adicionou mais objetos que o número pedido para cumprir com o requisito extra de mais objetos. Além disso, foi feito uma pequena detecção de colisão que verifica apenas quando o personagem está colidindo com um cubo mágico, mas não foi feito a detecção de colisão para todos os outros objetos. Esta parte foi feita pelo integrante Leonardo.

Portanto, todos os requisitos pedidos na Atividade Prática - A4, com exceção do requisito **Textura em algum modelo obj**, foram realizadas como descrito anteriormente e dentro do prazo estipulado. Foi requisitado também:

* A documentação da fase na Wiki, descrição e indicação dos requisitos atendidos: feito exatamente nesse documento por todos os integrantes.

* Apresentação do trabalho (tema, objetivos, funcionalidades): O tema do trabalho é um jogo com peças de lego. Com isso, o grupo construiu uma cena onde o objeto principal da cena é o boneco de lego que pode andar ou saltar. O objetivo do jogo é capturar os cubos magicos espalhados pela cena, mais informações podem ser encontradas no [Tutorial de como jogar](https://github.com/AndersonGarrote/TrabalhoCG/wiki/Tutorial-de-como-jogar). As funcionalidades do trabalho podem ser encontradas em [Manual de controle e opções](https://github.com/AndersonGarrote/TrabalhoCG/wiki/Manual-de-Controles-e-Op%C3%A7%C3%B5es).

* Descrição do desenvolvimento do projeto (divisão de tarefas, dificuldades, bibliotecas utilizadas): A divisão de tarefas já foi especificada em cada requisito descrito anteriormente. Houve dificuldade em realizar o mapeamento de texturas em algum modelo obj e por conta dessa dificuldade não foi possível concluir o requisito a tempo, além disso, o grupo também tentou implementar a detecção de colisão para todos os objetos, mas houve grandes dificuldades para tratar todos os objetos. Nesse projeto foi utilizado a biblioteca do Qt e a IDE do Qt para realizar o desenvolvimento do projeto. Com exceção do mapeamento de textura e detecção de colisão, o restante do desenvolvimento do projeto andou de acordo com o esperado e sem grandes dificuldades.

* Manual de como executar/jogar: As instruções para compilar e executar o projeto estão descritas na [Home](https://github.com/AndersonGarrote/TrabalhoCG/wiki) e as instruções de como jogar estão descritas no [Tutorial de como jogar](https://github.com/AndersonGarrote/TrabalhoCG/wiki/Tutorial-de-como-jogar)

* Descrição das funcionalidades extras implementadas e possíveis continuações futuras: As funcionalidades extras foram descritas anteriormente nessa pagina. Uma continuação futura que o grupo almeja é o desenvolvimento de um jogo com base nesse trabalho já desenvolvido, adicionando uma detecção de colisão completa, texturas em todos os objetos e com mais funcionalidades/jogabilidade para quem for jogar.
