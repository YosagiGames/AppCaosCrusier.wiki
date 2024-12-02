# Finalidade da Página

Esta página tem o intuito de apresentar a prototipação do aplicativo mobile de Caos Crusier.

_Caso queira conferir nosso projeto, veja <a href="https://github.com/YosagiGames/CaosCrusier"> Caos Crusier </a>._

# Descrição da aplicação

O aplicativo móvel relativo a Caos Crusier se trata de um guia para o usuário conhecer mais sobre o jogo e, portanto, se aprofundar no universo dele.

# Necessidade do cliente

O cliente requisitou um aplicativo para dispositivos móveis que pudesse servir como um guia para Caos Crusier, com informações desde as mais básicas até as mais específicas. Deveria ter foco no jogo, mas também teria que mostrar quem fez parte do desenvolvimento e suas funções no projeto e ter um espaço reservado para a inspiração do jogo.

# Protótipo

O aplicativo terá três telas principais e para a prototipação os critérios para definir a distribuição de informações foram considerados:
-  Quais informações serão usadas no aplicativo;
- Quantas imagens serão usadas;
- Quais e quantas imagens serão usadas;
- A quantidade de telas possíveis e desejadas.


_Caso queira ver mais do protótipo, confira <a href="https://www.canva.com/design/DAGUS0-HrpM/wBe-VVEE69slBMRDo9YjbQ/edit?utm_content=DAGUS0-HrpM&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton"> Canva </a>_

# Widgets a Serem Usados

- AppBar;
- AudioPlayer;
- BottomNavigationBar;
- CarouselSlider;
- CircleAvatar;
- ElevatedButton;
- Icon;
- IconButton;
- Image;
- ListView;
- Text;
- VideoPlayer.

## Telas

### Home

#### Imagem do protótipo

<img src="https://github.com/user-attachments/assets/e9bb9b52-d675-4007-972a-b9f0e9d8c32c" width = 400px heigth = 500px> <br>
(Fonte: Yosagi Games, 2024)

#### Descrição da tela

A “Home” é a tela principal e inicial do aplicativo, a página introduz o usuário ao jogo “Caos Crusier”, o fazendo por meio da utilização da capa de comercialização e sinopse do jogo. A tela também contém uma barra superior com o título do jogo, um botão que leva para uma tela a parte que fala sobre a inspiração de Caos Crusier (Enduro, da Atari) e outro que leva para uma tela que fala sobre sobre Caos Crusier de forma mais específica, além de uma barra de navegação inferior que leva para as outras telas da aplicação.

Para compor esta tela serão usados os seguintes widgets: AppBar, BottomNavigationBar, Text, Image, ElevatedButton e Icon.

#### Identificação da Associação de Atributos e Métodos

Esta tela será alimentada exclusivamente pela instância da classe “Jogo”, essa ligação será feita da seguinte forma:

- “textosPag”: é uma lista de strings que irá exibir o texto do botão que encaminha para a tela de inspiração e outros textos da página.
- “titulo”: um atributo string que irá alimentar a AppBar com o título do jogo.
- “capa”: uma string que irá guardar o caminho da imagem da capa de comercialização, alimentando o widget Image.
- “sinopse”: um atributo do tipo string que irá possuir a sinopse de Caos Crusier, alimentando o widget Text.
- “construirTitleAppBar”: método com o tipo de retorno Widget que irá construir o título da AppBar.
- “construirTitulo”: método com o tipo de retorno Widget que irá construir os títulos da página.

### Arte

#### Imagem do protótipo

<img src="https://github.com/user-attachments/assets/cefab11a-b088-4bd0-bb2a-b4ed8847f3ad" width = 400px heigth = 500px> <br>
(Fonte: Yosagi Games, 2024)

#### Descrição da tela

A tela “Arte” será uma simples, porém detalhada, contendo vários carrosséis de imagens e textos explicativos sobre a arte de Caos Cruiser, ela será a fonte de informações sobre o âmbito artístico, incluindo uma lista com as músicas do jogo, com as quais o usuário pode interagir dando iniciando a música ou dando pause. Além disso, esta página também irá conter uma barra superior com o título da página.

Os widgets usados nesta tela serão: Text, CarouselSlider, AudioPlayer, Image, ListView e SingleChildScrollView.

#### Identificação da Associação de Atributos e Métodos

A classe responsável por essa tela é a classe “Arte” e a ligação será feita da seguinte forma:

- “titulo”: é uma string comum e servirá como conteúdo dos widgets de texto que são usados como título das “categorias” (como o HUD, por exemplo).
-“textos”: é uma lista de strings que servirão para alimentar os textos complementares da página (como o título da AppBar ou os nomes das músicas, por exemplo).
- “caminhos”: este atributo é uma string que servirá para abastecer as imagens dos carrosséis e os áudios das músicas com seus respectivos caminhos.
- “desc”: é uma string comum e irá abastecer as widgets de texto que exibirão a descrição de cada carrossel.
- "icons": este atributo alimentará os ícones de play e pause das músicas.
- “construirTitleAppBar”: método com o tipo de retorno Widget que irá construir o título da AppBar.
- “construirTitulo”: método com o tipo de retorno Widget que irá construir os títulos da página.

### Seleção de Carros

#### Imagem do protótipo

<img src="https://github.com/user-attachments/assets/b4a50c41-67c7-41ec-a06c-68888fe9d2d4" width = 400px heigth = 500px> <br>
(Fonte: Yosagi Games, 2024)

#### Descrição da tela

A tela de seleção de carro terá o intuito de exibir uma lista de todos os carros jogáveis do jogo, portando o nome do carro, uma imagem dele e o nome de seu piloto. Além disso, esta página também irá conter uma barra superior com o título do jogo.

Os widgets a serem usados na página serão: Image, Text e ListView.

#### Identificação da Associação de Atributos e Métodos

Essa tela recebe informações das seguintes classes: “Carro” e “Piloto”, e estão associadas da seguinte maneira:

- “textosPags” (classe Carro): é uma lista de strings e alimenta o título da AppBar.
- “nomeCarro” (classe Carro): é uma string comum e exibe o nome dos carros na lista.
- "nomePiloto" (classe Piloto): é uma string simples e alimenta o texto que exibe o nome do piloto.
- “img” (classe Carro): é uma lista de string e alimenta a imagem dos carros na lista.
- “construirTitleAppBar” (classe Carro): método com o tipo de retorno Widget que irá construir o título da AppBar.
- “construirTitulo” (classe Carro): método com o tipo de retorno Widget que irá construir os títulos da página.

### Seleção de Cenários

#### Imagem do protótipo

<img src="https://github.com/user-attachments/assets/75563231-ecfc-4569-a6ba-5b84ded818f3" width = 400px heigth = 500px> <br>
(Fonte: Yosagi Games, 2024)

#### Descrição da tela

A tela de seleção de cenário tem o intuito de exibir uma lista de todos os cenários do jogo, portando o nome do cenário, uma imagem dele e seu nome original. Além disso, esta página também irá conter uma barra superior com o título do jogo.
Os widgets a serem usados na página serão: Image, Text e ListView.

#### Identificação da Associação de Atributos e Métodos

Essa tela recebe informações da classe "Cenario", sendo sua base a mesma que a da tela de Seleção de Carros, e está associadas da seguinte maneira:

- “textosPag”: é uma lista de strings que servirão para alimentar os textos complementares da página (como o título da AppBar, por exemplo).
- “nome”: é uma string comum e exibe o nome dos cenários na lista.
- "nomeOg": é uma string simples e alimenta o texto que exibe o nome original do cenário.
- “img”: é uma lista de string e alimenta a imagem dos carros na lista.
- “construirTitleAppBar”: método com o tipo de retorno Widget que irá construir o título da AppBar.
- “construirTitulo”: método com o tipo de retorno Widget que irá construir os títulos da página.

### Sobre o Jogo

#### Imagem do protótipo

<img src="https://github.com/user-attachments/assets/d1c6c160-3ed5-4ad8-a3b2-a158ca1a5cb1" width = 400px heigth = 500px> <br>
(Fonte: Yosagi Games, 2024)

#### Descrição da tela

A tela “Sobre o Jogo” é a segunda da aplicação, ela apresenta Caos Crusier de uma forma mais específica e detalhada, descrevendo as características detalhadas do jogo, o objetivo final, a temática e o motivo de Caos Crusier estar sendo feito por meio de textos e usando imagens retiradas de dentro do jogo. Esta página também irá conter a barra superior com o título da página e, à esquerda, um ícone que voltará para a tela inicial ao ser pressionado e, além disso, um botão que levará para a página de História.

Os widgets a serem usados na página serão: AppBar, BottomNavigationBar, Text, Image, ElevatedButton e IconButton.

#### Identificação da Associação de Atributos e Métodos

Para compor seus elementos, a tela Sobre o Jogo recebe a instância da classe "Jogo" pela navegação e se faz presente da seguinte forma:

- “textosPag”: é uma lista de strings que irá exibir o texto do botão que encaminha para a tela de inspiração.
- “titulo”: um atributo string que irá alimentar a AppBar com o título do jogo.
- "imgs": é uma lista de string que armazena os caminhos das imagens que compõem a página.
- "caracteristicas": se trata das características do jogo e é apresentado por meio de um widget de texto.
- "objetivo": é referente ao objetivo do jogo, sendo exibido em um text.
- "tematica": é relativo ao tema do jogo e se mostra por meio de um widget de texto.
- "motivoJogo": este atributo refere-se ao motivo do jogo estar sendo feito e é ligado a um Text.
- "controles": sendo uma lista de string, é referente ao controles e mostra para o jogador os controles do jogo com um widget Text.
- "icons": esta lista de IconData será responsável pela seta de retorno para a tela anterior que fica na AppBar.
- “construirTitleAppBar”: método com o tipo de retorno Widget que irá construir o título da AppBar.
- “construirTitulo”: método com o tipo de retorno Widget que irá construir os títulos da página.
- "construirIconButton": este método exibe o botão de retornar para a página anterior.

### Nossa Inspiração

#### Imagem do protótipo

<img src="https://github.com/user-attachments/assets/5ec350df-dba5-4b4f-bf22-ce605ce676f3" width = 400px heigth = 500px> <br>
(Fonte: Yosagi Games, 2024)

#### Descrição da tela

A página “Nossa Inspiração” exibe as informações sobre Enduro, jogo da Activision lançado para Atari que inspirou a equipe a fazer Caos Crusier, a tela porta a descrição dos componentes do jogo, junto de imagens e um vídeo de gameplay. Esta tela contém uma barra superior com o título dela (que neste contexto é “Nossa Inspiração”) e um ícone para voltar para a tela “Home”. Esta página também irá conter a barra superior com o título da página e, à esquerda, um ícone que levará para a tela inicial quando for pressionado.

Os widgets a serem usados na página serão: AppBar, Image, Text, IconButton, VideoPlayer e CarouselSlider.

#### Identificação da Associação de Atributos e Métodos

Esta tela será alimentada pela instância da classe “Enduro” da seguinte forma: 

- "textosPag": é uma lista de strings que servirão para alimentar os textos complementares da página (como o título da AppBar, por exemplo).
- "titulo": refere-se ao título da nossa inspiração, Enduro, o exibindo ao topo da página.
- "imgs": é uma lista de string e alimenta as imagens desta página.
- "desc": alimenta a parte reservada para a descrição de enduro.
- "eventos": este atributo é relativo aos eventos do jogo e os descreve brevemente.
- "icons": esta lista de IconData será responsável pela seta de retorno para a tela anterior que fica na AppBar.
- “construirTitleAppBar”: método com o tipo de retorno Widget que irá construir o título da AppBar.
- “construirTitulo”: método com o tipo de retorno Widget que irá construir os títulos da página.
- "construirIconButton": este método exibe o botão de retornar para a página anterior.

### História

#### Imagem do protótipo

<img src="https://github.com/user-attachments/assets/b95ea887-8d95-4c5c-afe7-7a7e0ed9ba8b" width = 400px heigth = 500px> <br>
(Fonte: Yosagi Games, 2024)

#### Descrição da tela

A tela “História” será sobre a história de Caos Crusier e, sendo uma página simples, ela irá conter imagens que mostrarão o que está sendo falado nos textos, estes que irão detalhar os aspectos da história do jogo, como origem do universo, a história geral e até mesmo o surgimento da corrida. Esta página também irá possuir uma barra superior com o título dela (que neste caso é “História”) e um ícone interativo para retornar para a tela “Sobre o Jogo”. Esta página também irá conter a barra superior com o título da página e, à esquerda, um ícone que levará para a tela sobre o jogo quando for pressionado.

Os widgets que estarão presentes nesta tela são: Text, Image, IconButton e SingleChildScrollView.

#### Identificação da Associação de Atributos e Métodos

A tela recebe a instância da classe de mesmo nome e seus conteúdos são preenchidos da seguinte forma:

- "textosPag": é uma lista de strings que servirão para alimentar os textos complementares da página (como o título da AppBar, por exemplo).
- "imgs": é uma lista de string e alimenta as imagens desta página.
- "origemCorrida": este atributo é uma string comum e serve para expor a origem da corrida na qual o jogador está correndo, sendo ligada a um widget de texto.
- "histGeral": uma string simples que armazena a história geral do universo e é conectado a  um widget Text.
- "histCorrida": esta string comum refere-se a história da corrida e seu funcionamento e conecta-se a um widget de texto.
- "icons": esta lista de IconData será responsável pela seta de retorno para a tela anterior que fica na AppBar.
- “construirTitleAppBar”: método com o tipo de retorno Widget que irá construir o título da AppBar.
- “construirTitulo”: método com o tipo de retorno Widget que irá construir os títulos da página.
- "construirIconButton": este método exibe o botão de retornar para a página anterior.

### Carros

#### Imagem do protótipo

<img src="https://github.com/user-attachments/assets/addbae17-24e9-4e75-8f0e-df53c95b8a15" width = 400px heigth = 500px> <br>
(Fonte: Yosagi Games, 2024)

#### Descrição da tela

A tela “Carro” é simples, ela se refere ao carro específico ao qual o usuário irá clicar no card, e seu conteúdo é sobre os carros e pilotos, portando as seguintes informações: nome do carro, imagens do carro junto da imagem do piloto, habilidade e origem do carro e, por fim, o nome, nacionalidade, história e final do piloto. Esta página também irá conter a barra superior com o título da página e, à esquerda, um ícone que levará para a tela de seleção de carros quando for pressionado.

Os widgets a serem usados na página serão: AppBar, CarouselSlider, Text e IconButton.

#### Identificação da Associação de Atributos e Métodos

Esta tela recebe as informações das classes "Carro" e "Piloto"; em relação à classe "Carro", essa classe se faz presente na página da seguinte forma:

- "textosPags": é uma lista de strings que servirão para alimentar os textos complementares da página (como o título da AppBar, por exemplo).
- “nomeCarro”: é uma string comum e exibe o nome dos carros na lista.
- “img”: é uma lista de string e alimenta a imagem dos carros na lista.
- "habilidade": explica a habilidade do carro, o seu funcionamento, e é exibida por um widget de texto.
- "origem": se trata da origem do carro, basicamente sua história, e é mostrada por meio de um Text.
- "icons": esta lista de IconData será responsável pela seta de retorno para a tela anterior que fica na AppBar.

Já sobre a classe "Piloto", temos ela se fazendo presente da seguinte forma:

- "nomePiloto": é uma string simples e alimenta o texto que exibe o nome do piloto.
- "imgPiloto": é referente a imagem do piloto do carro em questão.
- "nacionalidade": é uma string relativa à nacionalidade do piloto e é exibida por um texto.
- "história": exibida por meio de um widget de texto, esta string mostra a história do piloto.
- "fim": este atributo é referente ao final do piloto, sua motivação para ganhar a corrida, e é exibida por meio de um widget Text.

E sobre os métodos:
-"construirTitulo" (classe Carro): este método exibe os títulos da página.
- "construirTitleAppBar" (classe Carro): método com o tipo de retorno Widget que irá construir o título da AppBar.
- "construirIconButton" (classe Piloto): este método exibe o botão de retornar para a página anterior. 

### Cenários

#### Imagem do protótipo

<img src="https://github.com/user-attachments/assets/8998e0a1-3fb4-4860-8d11-798c5d9a0b9d" width = 400px heigth = 500px> <br>
(Fonte: Yosagi Games, 2024)

#### Descrição da tela

A tela “Cenário” é similar à de carros, ela diz respeito ao cenário ao qual o usuário escolher, ela diz respeito ao cenário ao qual o usuário escolher, e seu conteúdo é sobre esse cenário específico e contém as seguintes informações: nome do cenário, nome original, imagens, descrição do cenário, estética, desafios e história. Esta página também irá conter a barra superior com o título da página e, à esquerda, um ícone que levará para a tela de seleção de cenários quando for pressionado.

Os widgets a serem usados na página serão: AppBar, CarouselSlider, Text e IconButton.

#### Identificação da Associação de Atributos e Métodos

"textosPag": é uma lista de strings que servirão para alimentar os textos complementares da página (como o título da AppBar, por exemplo).
- "nome": é o nome do cenário em questão e mostra-se por meio do método "construirTitulo" desta mesma classe.
- "nomeOg": essa string é responsável pelo nome original do cenário e é mostrada com um Text.
- "img": é uma lista de string e alimenta as imagens desta página.
- "desc": alimenta a parte reservada para a descrição do cenário.
- "estetica": este atributo é referente a parte estética do cenário e é exposto por meio de um Text.
- "desafios": esta string se refere aos fatores de dificuldade do cenário e é apresentada por meio de um Text.
- "historia": esse atributo se ligará num Text e é relativo à história do cenário.
- "icons": esta lista de IconData será responsável pela seta de retorno para a tela anterior que fica na AppBar.
- “construirTitleAppBar”: método com o tipo de retorno Widget que irá construir o título da AppBar.
- “construirTitulo”: método com o tipo de retorno Widget que irá construir os títulos da página.
- "construirIconButton": este método exibe o botão de retornar para a página anterior.

### Créditos

#### Imagem do protótipo

<img src="https://github.com/user-attachments/assets/c3a19ca9-2e6e-452f-9500-a1a9d6184c25" width = 400px heigth = 500px> <br>
(Fonte: Yosagi Games, 2024)

#### Descrição da tela

A tela de créditos serve para mostrar a empresa e equipe responsável por desenvolver Caos Crusier, apresentando o nome, a logo e uma breve introdução à empresa e, em seguida, lista todos os integrantes da equipe de desenvolvimento do jogo, exibindo o nome, uma foto e a função que teve durante a produção do projeto. Esta página também irá conter a barra superior com o título da página e, à esquerda, um ícone que levará para a tela inicial quando for pressionado.

Os widgets a serem usados na página serão: AppBar, CircleAvatar, ListView, Image, Text e IconButton.

#### Identificação da Associação de Atributos e Métodos

Esta tela recebe informações de duas classes: "Empresa" e "Dev", cada uma tendo uma função na página.

Sobre a classe "Empresa", seus atributos são direcionados ao campo reservado para a empresa e se dá da seguinte forma:
- "nome": é o nome da empresa e mostra-se por meio do método "construirTitulo" desta mesma classe.
- "logo": este atributo guarda o caminho da logo da empresa e é exibido por meio de um CircleAvatar.
- "desc": esta string apresenta uma breve descrição da empresa e liga-se a um widget Text.

Já sobre a classe "Dev", ela alimenta os conteúdos de um ListView da seguinte maneira:

- "nome": quase que da mesma forma que no nome da empresa, estre atributo é o nome do integrante o qual a instância se refere e mostra-se por meio do método "construirTitulo" desta classe.
- "foto": é responsável por armazenar o caminho de uma foto do integrante em questão e exibí-la por meio de um widget Image.
- "funcao": refere-se à função de cada integrante no desenvolvimento do projeto e é exibido por um Text.

Por fim, em relação aos métodos de ambas as classes, eles se fazem presentes da seguinte forma: 

- "construirTitulo" (presente em ambas as classes): este método exibe os nomes da empresa e de cada integrante da equipe.
- "construirTitleAppBar" (classe Dev): método com o tipo de retorno Widget que irá construir o título da AppBar.
- "construirIconButton" (classe Empresa): este método exibe o botão de retornar para a página anterior. 

## Escolha de cores

Para a escolha da paleta de cores do aplicativo, foram levadas em consideração as cores escolhidas para compor o jogo que foi a paleta da estética Retrowave. Analisamos quais cores seriam mais interessantes para compor o nosso jogo e a estética retrowave era a que mais combinava, porque além de ser muito presente em mídias relacionadas a corrida e ficção científica, as cores que a compõem se encaixam perfeitamente com o jogo.

A cor de fundo de todas as telas do aplicativo serão um gradiente de três tons de roxo, partindo de um mais escuro no canto superior direito para um tom mais claro no canto inferior esquerdo, combinando com o HUD que tem um grande foco na cor roxa, e todos os detalhes (como títulos e botões) serão da cor dourada. Por fim, a lista das páginas “Carros” e “Cenários” terá o fundo azul escuro e os textos serão dourados.

Assim como a AppBar possui um gradiente de tons de roxo, partindo de uma tonalidade mais escura no topo e finalizando em uma tonalidade mais clara embaixo, a BottomNavigationBar também segue o mesmo estilo, mas se diferencia ao alpha (um valor que define a transparência da cor, quanto mais alto, mais visível é a cor) ser mais baixo, deixando mais escuro. A cor de fundo das páginas é igualmente um gradiente com tons de roxo, no entanto, diferenciando-se das barras, as cores escolhidas são mais escuras, além disso, atrás do conteúdo também tem um container com um gradiente de tons mais claros de roxo.

As escolhas visam trazer uma aparência suave e aconchegante, para que o usuário se sinta confortável para consultar o aplicativo quando sempre que ele sentir a necessidade.