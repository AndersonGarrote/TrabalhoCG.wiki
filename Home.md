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
* _**Rotacionar a cena:**_ Basta segurar o botão esquerdo do mouse e arrastando para qualquer direção desejada
* _**Zoom no objeto:**_ Basta rolar o scroll do mouse ou utilizar os botoes de **Zoom In** ou **Zoom Out** no menu superior da janela
* _**Trocar de câmera:**_ Basta procurar o item **câmera** no menu superior da janela, dentro dela é possível alternar a câmera utilizada
* _**Sair ou fechar a janela:**_ Basta apertar o **X** no canto superior direito da janela ou o item **Opções** no menu superior da janela, dentro desse item é possível selecionar para sair.
* _**Movimentar o boneco de lego no plano do chão:**_ Basta apertar **W**, **↑**, **A**, **←**, **S**, **↓**, **D** ou **→** para realizar o movimento do boneco sobre o plano/chão de lego.
* _**Acessar essa wiki:**_ Basta procurar o item **Ajuda** no menu superior da janela, dentro dela há uma opção Wiki que abre essa pagina.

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

## Atividade Prática - A2
Antes de começar essa fase, o grupo definiu que o tema do trabalho seria uma cena envolvendo peças de lego, ou seja um ambiente de lego.

Nessa etapa, o grupo deu continuidade ao código criado na fase anterior e implementou todos os requisitos pedidos pelo Professor da disciplina, os requisitos são:
* Visualização de pelo menos dois objetos diferentes;
* Alguma iteração do usuário (teclado ou mouse), movendo pelo menos um dos objetos 
* Construção das matrizes na CPU para envio a GPU:
* Matriz de Transformação do modelo (uma diferente para cada modelo);
* Matriz de Visualização (uma para toda a a cena).
* Duas posições distintas de câmeras
Mais adiante será descrito como o grupo atendeu cada requisito.

Como o grupo deu continuidade ao código criado na fase anterior, não foi necessário interpretar o código igual foi no inicio. Com isso, o foco desde o inicio foi realizar a implementação dos requisitos diretamente no código. As primeiras mudanças foram:
* Criar uma nova classe chamada Objeto, com isso grande parte do código e das responsabilidades do GLWidget foram migradas para essa nova classe e foi criado um vetor de objetos dessa classe no GLWidget. 
* A classe Objeto fica responsável pelas operações envolvendo cada objeto (leitura do arquivo, administração e armazenamento das informações do objeto e exibição do objeto na tela). 
* A classe GLWidget fica responsável por controlar a cena toda, colocando os objetos e manipulando as matrizes utilizadas no shader (sobre as matrizes, mais detalhes serão discutidos a diante).

Após finalizar essa parte, já era possível exibir dois objetos (.obj) na tela, atendendo ao requisito **Visualização de pelo menos dois objetos diferentes;**.

Como as matrizes já estavam sendo construídas na CPU e depois eram enviadas a GPU desde a fase anterior, o grupo apenas revisou o código para ter certeza que não havia construção de alguma matriz na GPU (e não havia), atendendo ao requisito **Construção das matrizes na CPU para envio a GPU;**.

A migração de código da classe GLWidget para a classe Objeto já foi feita pensando em utilizar uma Matriz de Transformação  diferente para cada modelo. Com isso, foi colocado a matriz modelViewMatrix como uma atributo da classe Objeto para cada objeto ter a sua própria matriz de transformação. Além disso, foi colocado funções de Set na classe Objeto sobre o atributo modelViewMatrix para permitir a classe GLWidget manipular alguns valores (escala, translação, rotação, etc) e ter controle de como cada objeto será exibido na tela. Isso atende ao requisito **Matriz de Transformação do modelo (uma diferente para cada modelo);**.

Como foi requisitado uma unica Matriz de Visualização para toda a a cena, na migração foi deixado a matriz projectionMatrix na classe GLWidget (pois só há um objeto da classe GLWidget e por isso, só haveria uma matriz de visualização para toda a cena), ela é passada como parâmetro para a função paintGL(projectionMatrix) da classe Objeto na hora de exibir cada objeto. Isso atende ao requisito **Matriz de Visualização (uma para toda a a cena);**.


DESCREVER - Alguma iteração do usuário (teclado ou mouse), movendo pelo menos um dos objetos 



Para a criação de mais câmeras na cena, foi adicionado um vetor de Câmeras na classe GLWidget que armazena as informações de cada câmera disponível na cena (2, no momento). Também foi mantida a variável câmera da fase anterior, ela sempre é a câmera a ser utilizada, tudo que é feito é alterar as variáveis dela para as da câmera desejada. Para o usuário alterar a câmera, ele deve selecionar a aba "Câmera" e clicar na câmera desejada, assim sua visão mudará para a mesma da câmera selecionada. Sendo assim o requesito "Duas posições distintas de câmeras" foi atendido.

Portando, todos os requisitos pedidos na **Atividade Prática - A2** foram realizadas como descrito anteriormente e dentro do prazo estipulado. Foi requisitado também:
* A documentação da fase na Wiki: feito exatamente nesse documento.
* Apresentação do tema do trabalho: feito no inicio da seção **Atividade Prática - A2**
* Apresentação das funcionalidades: feito no item 4, logo após a explicação de como compilar e executar o código.
* Descrição e indicação dos requisitos atendidos: feito em toda a seção **Atividade Prática - A2**
