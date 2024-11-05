# Finalidade da página

Esta página tem o intuito de apresentar todo o desenvolvimento do aplicativo informativo mobile de Caos Crusier.

# Detalhamento do desenvolvimento

Inicialmente, foi criado o aplicativo usando o Visual Studio Code e a extensão Flutter (que utiliza a linguagem de programação Dart) com uma única página. O método de navegação foi decidido logo no começo, o qual é pela BottomNavigationBar, assim como diversos detalhes visuais da aplicação e onde cada informação iria ficar. (Para ver mais, leia <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Prot%C3%B3tipo"> Protótipo </a>)

## Main

A Main é a página principal do aplicativo, ela comporta uma AppBar, uma BottomNavigationBar e um IndexedStack.

### AppBar

A AppBar é um widget estético, que conta com o título do jogo e um gradiente ao fundo. 

```
appBar: AppBar(
  flexibleSpace: Container( // container que guarda o gradiente
    decoration: const BoxDecoration( // define o decoração do container
      gradient: LinearGradient( // define o gradiente
        begin: // define o início do gradiente
        end: // define o fim do gradiente
        colors: <Color>[
          // define as cores do gradiente
        ]
      ),
    ),
  ), // cor de fundo da AppBar
  title: // define o titulo da appbar,
  centerTitle: true,
),
```

### BottomNavigationBar

A BottomNavigationBar é o principal método de navegação da aplicação, ele que leva para quase todas as telas do aplicativo. Ela é feita com um Stack para que ela tenha uma cor de fundo gradiente (o qual é da cor azul) e que os itens da BottomNavigationBar fiquem por cima.

```
bottomNavigationBar: Stack(
  children: [
    Container( // container customizado para ser do tamanho da BottomNavigationBar e dar o efeito gradiente
      decoration: const BoxDecoration(
        gradient: LinearGradient(
          begin: Alignment.topCenter,
          end: Alignment.bottomCenter,
          colors: [
            Color.fromARGB(255, 15, 66, 107),
            Color.fromARGB(255, 0, 20, 49),
          ],
        ),
      ),
      height: 60, // altura do container/appbar
    ),
```

Já na própria função da BottomNavigationBar, são utilizados os seguintes parâmetros:
- backgroundColor: para deixar o fundo transparente, mostrando o gradiente.
- elevation: retirando a elevação da barra.
- type: definindo que o tipo da barra é fixed, o qual permite que possam ter mais do que 3 itens na barra.
- fixedColor: definindo a cor do item selecionado, dando destaque.
- unselectedColor: definindo a cor dos itens não selecionados.
- currentIndex: definindo que o index é igual a variável _opcaoSelecionada.
- onTap: define o estado da barra, igualando o parâmetro opcao à variável _opcaoSelecionada para que mude de acordo com a opção selecionada pelo usuário.
- items: definindo todos os 6 itens da barra com ícone e label.

```
BottomNavigationBar(
  backgroundColor: Colors.transparent,
  elevation: 0,
  type: BottomNavigationBarType.fixed, // define que a BottomnavigationBar pode ter mais do que 3 itens
  fixedColor: const Color.fromARGB(255, 255, 187, 0),
  unselectedItemColor: const Color.fromARGB(255, 163, 119, 23),
  currentIndex: _opcaoSelecionada,
  onTap: (opcao){
    setState(() {
      _opcaoSelecionada = opcao;
    }); // define o estado da BottomNavigationBar de acordo com a opção que foi selecionada
  },
  items: const [ // itens da BottomNavigationBar
    BottomNavigationBarItem(
      icon: Icon(Icons.home_rounded),
      label: 'Home',
    ),
    BottomNavigationBarItem(
      icon: Icon(Icons.sports_esports),
      label: 'Sobre o jogo'
    ),
    BottomNavigationBarItem(
      icon: Icon(Icons.auto_stories),
      label: 'História'
    ),
    BottomNavigationBarItem(
                icon: Icon(Icons.brush_rounded),
                label: 'Arte'
    ),
    BottomNavigationBarItem(
                icon: Icon(Icons.sports_motorsports),
                label: 'Personagens'
    ),
    BottomNavigationBarItem(
                icon: Icon(Icons.image_rounded),
                label: 'Cenários'
    ),
  ], 
),
```

### IndexedStack
O IndexedStack faz parte do corpo da aplicação, onde o index é ligado a BottomNavigationBar e exibe as informações da página selecionada.

```
body: IndexedStack(
  index: _opcaoSelecionada,
  children: const <Widget>[
    HomePag(),
    GamePag(),
    HistoriaPag(),
    ArtePag(),
    CarSelectPag(),
    CenarioSelectPag(),
  ],
)
```

### Outros Widgets

Para o título da AppBar não ser texto estático, o que é um requisito definido pela professora, foi necessário criar uma função nomeada construirTitulo que retorna um widget Text, assim permitindo a utilização de um atributo da instância de uma classe.

```
Widget construirTitulo({
  required String title
}) {
  return Text(
    title, 
    style: const TextStyle(
      // define a cor do texto
    ),
  );
}
```

## HomePag


## GamePag


## ArtePag


## CarSelectPag e CarroPag


## CenarioSelectPag e CenarioPag


# Vídeo da navegação
