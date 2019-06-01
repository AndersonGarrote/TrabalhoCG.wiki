## Bem-vindo a documentação/wiki desse projeto.
Essa documentação se refere ao trabalho da disciplina de Computação Gráfica ministrada pelo Professor Mario Lizier, do curso de Bacharelado em Ciência da Computação na Universidade Federal de São Carlos - UFSCar, no semestre 2019/1

**Integrantes do grupo:**
* [Anderson Pinheiro Garrote](https://github.com/AndersonGarrote) **RA:** 743505
* [Leonardo Seiji Nozaki](https://github.com/LeonardoNozaki) **RA:** 743561
* [Thiago Yussuki Uehara](https://github.com/Yussuki) **RA:** 743599

## Como compilar, executar e utilizar o código disponibilizado no repositório.
Primeiramente é necessário realizar o download dos arquivos disponibilizados neste repositório, depois disso é necessário abrir o terminal na pasta que contem os arquivos baixados e seguir os seguintes passos. Lembrando que a maquina deve possuir o Qt 4 instalado para permitir a utilização das bibliotecas contidas no código.

Obs: Antes de começar, certifique-se que está dentro do diretório TrabalhoCG: 
> $ cd TrabalhoCG

1. Para criar um MakeFile específico da plataforma e poder compilar o código, faça: 
> $ qmake TrabalhoCG.pro

2. Para compilar o código faça:
> $ make 

3. Para executar faça: 
> $ ./TrabalhoCG

4. Para utilizar o código: quando o programa estiver em execução, o objeto será carregado automaticamente, não sendo necessário selecionar nenhum arquivo. Logo, o objeto será mostrado na janela e o usuário pode interagir com a janela e os objetos das seguintes formas:
* Rotacionar a cena: Basta segurar o botão esquerdo do mouse e arrastando para qualquer direção desejada
* Zoom no objeto: Basta rolar o scroll do mouse ou utilizar os botoes de **Zoom In** ou **Zoom Out** no menu superior da janela
* Trocar de câmera: Basta procurar o item **câmera** no menu superior da janela, dentro dela é possível alternar a câmera utilizada
* Sair ou fechar a janela: Basta apertar o **X** no canto superior direito da janela ou o item **Opções** no menu superior da janela, dentro desse item é possível selecionar para sair.
* Movimentar o boneco de lego no plano do chão: Basta apertar **W**, **A**, **S** ou **D** para realizar o movimento do boneco sobre o plano/chão de lego.

## Atividade Prática - A1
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