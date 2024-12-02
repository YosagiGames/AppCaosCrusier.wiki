# Finalidade da página

Esta página tem o intuito de exibir o estudo de casos do aplicativo, assim como explicar os diagramas.

# Estudo de Casos

O projeto da aplicação mobile de Caos Crusier é de um aplicativo informativo que conterá diversas informações sobre o jogo, como: detalhes da arte, as informações dos carros, características dos cenários, o porquê de termos feito Caos Crusier, entre outras.

# Diagramas

## Diagrama de Classes

![diagrama de classes](https://github.com/user-attachments/assets/881a23d5-76b6-4934-8cd7-774c7259e98a)

### Classe: Jogo

A classe “Jogo” é a principal, pois além de se referir a Caos Crusier (o jogo que baseia a aplicação), ela também tem ligação com praticamente todas as classes do diagrama. A classe recebe, respectivamente, os textos complementares das páginas que a instância abastece, o título do jogo principal, a capa, imagens retiradas de Caos Crusier, a sinopse, as características detalhadas do jogo, o objetivo e o motivo do jogo estar sendo produzido, os controles do jogo e os ícones que irão abastecer as páginas que o objeto alimenta. Como método, “Jogo” possui três métodos: construirTitulo, que retorna um widget Text para colocar ao longo da página, construirTitleAppBar, que também retorna um widget Text, mas neste caso é para ser usado na AppBar da página que esta classe irá alimentar, e construirIconButton, que retorna um IconButton para ser colocado na AppBar.

### Classe: Enduro

A classe “Enduro” recebe as informações sobre Enduro, o jogo que inspirou a idealização de Caos Crusier, ligando-se à classe “Jogo” com uma associação binária. Esta classe recebe as seguintes informações: textos “avulsos” (complementares), o título do jogo original, imagens deste jogo, uma descrição dele, uma descrição do sistema de eventos do jogo, um vídeo de gameplay e os ícones a serem usados na página. A classe possui os mesmos métodos da classe “Jogo” (construirTitulo, construirTitleAppBar e construirIconButton) com as mesmas funcionalidades.

### Classe: Historia

A classe “Historia” é relativa à história de Caos Crusier, contando a origem da corrida, a história geral do universo e a história da corrida. O objeto desta classe recebe os seguintes informes: textos complementares da página (como títulos), imagens do jogo, a origem e a história da corrida, a história do universo e os ícones que irão alimentar a página. A classe possui os mesmos métodos da classe “Jogo” (construirTitulo, construirTitleAppBar e construirIconButton) com as mesmas funcionalidades.

### Classe: Carro

A classe “Carro” refere-se aos carros do jogo e seu objeto recebe os textos que complementarão a página, o nome, imagens, a habilidade e a origem do carro e os ícones que irão compor a página. Seus métodos são iguais aos da classe “Jogo” (construirTitulo e construirTitleAppBar) com as mesmas funcionalidades.

### Classe: Piloto

A classe “Piloto” está relacionada aos pilotos dos carros e recebe o nome, a imagem, a nacionalidade, a história e o final do piloto. Seu método “construirIconButton” retorna um IconButton para ser colocado na AppBar.

### Classe: Cenario

A classe “Cenario” concerne aos cenários de Caos Crusier, abordando os nomes do cenário e seu nome original, imagens, descrição, estética, os desafios e a história do cenário, além de receber os textos e ícones integrantes da página. A classe possui os mesmos métodos da classe “Jogo” (construirTitulo, construirTitleAppBar e construirIconButton) com as mesmas funcionalidades.

### Classe: Dev

A classe “Dev” se trata dos desenvolvedores do projeto e suas funções, recebendo nome, foto e função no projeto. A classe possui os mesmos métodos que a classe “Jogo” (construirTitulo e construirTitleAppBar) com as mesmas funcionalidades.

### Classe: Empresa

A classe “Empresa”, por fim, é relativa à Yosagi Games (empresa desenvolvedora de Caos Crusier) e recebe o nome, o logo e a descrição da empresa. Essa classe possui os mesmos métodos que a classe “Jogo” (construirTitulo e construirIconButton) com as mesmas funcionalidades.

## Diagrama de Caso de Uso

![image](https://github.com/user-attachments/assets/26bf05ed-23c8-46a9-bcf4-e35ce530d8f8)
