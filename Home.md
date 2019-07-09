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
* _**Fazer o boneco de lego saltar:**_ Bastar apertar e segurar a tecla de **Espaço** para realizar o salto do boneco sobre o plano/chão de lego. Se a tecla de **Espaço** for apertada e não segurada, o boneco não ira realizar o salto. Se parar de pressionar a tecla de **Espaço**, o boneco ira cair verticalmente no chão sob o ponto atual do salto.

O restante da wiki, que explica sobre todas as atividades práticas do trabalho, além do Tutorial de como jogar e do Manual de Controles e Opções estão no menu lateral direito desta pagina.