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

Como foi requisitado uma unica Matriz de Visualização para toda a cena, na migração foi deixado a matriz projectionMatrix na classe GLWidget (pois só há um objeto da classe GLWidget e por isso, só haveria uma matriz de visualização para toda a cena), ela é passada como parâmetro para a função paintGL(projectionMatrix) da classe Objeto na hora de exibir cada objeto. Isso atende ao requisito **Matriz de Visualização (uma para toda a a cena);**.

Nesta etapa, usando as setas do teclado (↑, ↓, ←, →) ou as teclas WASD, é possível mover o personagem na cena, tratando do evento do teclado na classe MainWindow, que atualiza a posição do Player presente no GLWidget na cena, e redesenha o frame atual, atendendo ao requisito **interação do usuário (teclado ou mouse), movendo pelo menos um dos objetos.** 

Para a criação de mais câmeras na cena, foi adicionado um vetor de Câmeras na classe GLWidget que armazena as informações de cada câmera disponível na cena (2, no momento). Também foi mantida a variável câmera da fase anterior, ela sempre é a câmera a ser utilizada, tudo que é feito é alterar as variáveis dela para as da câmera desejada. Para o usuário alterar a câmera, ele deve selecionar a aba "Câmera" e clicar na câmera desejada, assim sua visão mudará para a mesma da câmera selecionada. Sendo assim o requesito **Duas posições distintas de câmeras** foi atendido.

Portando, todos os requisitos pedidos na **Atividade Prática - A2** foram realizadas como descrito anteriormente e dentro do prazo estipulado. Foi requisitado também:
* A documentação da fase na Wiki: feito exatamente nesse documento.
* Apresentação do tema do trabalho: feito no inicio da seção **Atividade Prática - A2**
* Apresentação das funcionalidades: feito no item 4, logo após a explicação de como compilar e executar o código.
* Descrição e indicação dos requisitos atendidos: feito em toda a seção **Atividade Prática - A2**
