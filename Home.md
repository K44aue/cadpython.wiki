# Caderno python 
 
Exemplo de codidigo python:

`Print ("olá mundo")`
 
## dia 24/04/23
 
# consultar versão do Python pelo terminal
Para consultar a atual versão instalado do Interpretador Python, deve-se abrir o 'cmd' e digitar seguinte comando:

`python --version`

A atual versão do interpretador será exibida caso existia. Caso não seja encontrada nenhuma versão, uma mensagem de erro será apresentada.

# Executar código Python pelo terminal
Para executar código Python pelo terminal, é necessário Inserir o seguinte comando:

`python`

Ao executar esse comando, será aberto uma espécie de "editor", e nele, será possível inserir código Python. Quando pressionado ENTER, o código Python inserido será executado, e se possível, uma saída será exibida.

## identação

# exemplo
`if 5>2:
    ptint("cinco é maior que dois")`
 
Nesse código se não tiver o primeiro tab antes de print o comando não vai funcionar pois o tab é necessário para abrir um bloco de código.

Executar arquivo de código Python
Para executar um código já pronto escrito em Python utilizando o terminal, é necessário definir o caminho do arquivo no terminal. Utilizando o Prompt de Comando (ou CMD), utiliza-se principalmente dois comandos:

dir para exibir as pastas e arquivos da pasta atual

cd para mover-se a determinada pasta dentro do diretório atual

Quando dentro do diretório onde se encontra o arquivo de código Python, utiliza-se o comando python, seguido pelo nome do arquivo. Tendo isso em mente, o comando completo ficaria assim:

`python arquivo.py`

Comandos de entrada Python
Para receber dados do teclado em um programa escrito em Python, utiliza-se a função input(), alocando-a a uma variável. Dessa maneira, uma variável que armazena os dados inseridos por um usuário ficaria assim:

`num1 = input()`

Também é possível adicionar uma mensagem antes do usuário, de fato, digitar as informações requisitadas. Para isso, escreve-se a mensagem que se deseja exibir dentro da função input(). Ficaria da seguinte forma:

`num1 = input("Primeiro número: ")`

Quando se é necessário somar duas variáveis que armazenam a entrada do usuário, é necessário o uso de casting (também conhecido como conversão de valores), que especifica o tipo da variável. Quando não se utiliza dessa prática, as variáveis são tidas como do tipo string e, ao invés de serem somadas, elas são concatenadas. Existem algumas maneiras de se realizar casting:

Na forma abaixo, utiliza-se da alocação dos valores convertidos em variáveis diferentes. Assim, as variáveis que armazenam a entrada não sofrem alteração em seus valores. x = int(num1).


   # 25/04/23

  ## O primeiro exercício passado pelo professor foi um multiplicador de números inteiros composto por esses códigos:


        `num1=input("coloca um número")
        num2=input("Coloca essa porra")

        x=int(num1)
        y=int(num2)

        resultado= x * y

        print("resultado",resultado)`


   ## Segundo exercício:
  
   Também foi proposta uma atividade em que fosse possível, por meio de um código Python, verificar a maioridade do usuário, com base na idade que inserida pelo mesmo, e exibir na tela se o usuário é maior de idade ou não. Para a resolução desse problema, escrevi um outro código, com título [majority-verifier.py](https://github.com/PortalSoap/anotacoes-python/blob/main/majority-verifier.py), que pode ser encontrado clicando no link citado, ou alternativamente, na página inicial desse repositório.


 # Dia 27/04/23 

 1. O que é Ren'Py?

Reposta: Ren'Py é uma game engine capaz de criar jogos "visual novel", um gênero de jogo.

2. Como fazemos para instalar e criar um novo jogo usando Ren'Py?

Reposta: Para realizar a instalação do Ren'py, é necessário acessar o [site oficial da game engine](https://www.renpy.org/) e realizar o processo de download e extração do software e então, será possível criar um novo projeto através do editor instalado.

3. Qual o comando para criar um novo personagem?

Reposta: Utilizando a função define, é possível criar uma variável de personagem e definir um nome para ele, utilizando a função Character().

4. Como exibir a fala do personagem?

Reposta: Para exibir a fala do personagem, é necessário utilizar a variável do personagem desejado, seguido da frase que será exibida pelo mesmo.

https://github.com/K44aue/jogopynthon

*Dia 08/05/23



