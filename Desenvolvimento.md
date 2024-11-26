# Finalidade da página

Esta página tem o intuito de apresentar todo o desenvolvimento do aplicativo informativo mobile de Caos Crusier.

# Detalhamento do desenvolvimento

Inicialmente, foi criado o aplicativo usando o Visual Studio Code e a extensão Flutter (que utiliza a linguagem de programação Dart) com uma única página. O método de navegação foi decidido logo no começo, o qual é pela BottomNavigationBar, assim como diversos detalhes visuais da aplicação e onde cada informação iria ficar. (Para ver mais, leia <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Prot%C3%B3tipo"> Protótipo </a>)

## Main

A Main é a página principal do aplicativo, ela comporta uma BottomNavigationBar e um IndexedStack.

### BottomNavigationBar

A BottomNavigationBar é o principal método de navegação da aplicação, ele que leva para quase todas as telas do aplicativo. Ela é feita com um Stack para que ela tenha uma cor de fundo gradiente (o qual é da cor azul) e que os itens da BottomNavigationBar fiquem por cima.

Para o gradiente, foi utilizado um Container utilizando dois de seus parâmetros: "decoration" e "child". No "decoration", um BoxDecoration juntamente de um LinearGradient fazem o gradiente reto de cima para baixo, com inicio e fim, tendo duas cores para formá-lo.

```
bottomNavigationBar: Stack(
  children: [
    Container( // container customizado para ser do tamanho da BottomNavigationBar e dar o efeito gradiente
      decoration: const BoxDecoration(
        gradient: LinearGradient(
          begin: Alignment.topCenter, // define o início do gradiente
          end: Alignment.bottomCenter,  // define o fim do gradiente
          colors: [
            // define as cores do gradiente
          ],
        ),
      ),
      height: 60, // altura do container/appbar
    ),
```

Já no próprio objeto BottomNavigationBar, são utilizados os seguintes parâmetros:
- backgroundColor: para deixar o fundo transparente, mostrando o gradiente.
- elevation: retirando a elevação da barra.
- type: definindo que o tipo da barra é fixed, o qual permite que possam ter mais do que 3 itens na barra.
- fixedColor: definindo a cor do item selecionado, dando destaque.
- unselectedColor: definindo a cor dos itens não selecionados.
- currentIndex: definindo que o index é igual a variável _opcaoSelecionada.
- onTap: realiza a troca de estado do valor de "_opcaoSelecionada", igualando o parâmetro opcao à variável, assim, permitindo que o IndexedStack mude a tela apresentada de acordo com a opção selecionada pelo usuário.
- items: definindo todos os 6 itens da barra com ícone e label.

```
BottomNavigationBar(
  backgroundColor: Colors.transparent,
  elevation: 0,
  type: BottomNavigationBarType.fixed, // define que a BottomnavigationBar pode ter mais do que 3 itens
  fixedColor: , // define a cor do ícone selecionado
  unselectedItemColor: , // define a cor do ícone não selecionado
  currentIndex: _opcaoSelecionada,
  onTap: (opcao){
    setState(() {
      _opcaoSelecionada = opcao;
    }); // define o estado da BottomNavigationBar de acordo com a opção que foi selecionada
  },
  items: const [ // itens da BottomNavigationBar
    BottomNavigationBarItem(
      icon: // define o ícone da página na bottomnavigationbar
      label: // exibe o nome da página
    ),
  ], 
),
```

### IndexedStack

O IndexedStack faz parte do corpo da aplicação, onde o index é ligado a BottomNavigationBar por meio do "_opcaoSelecionada". Assim, ao clicar no ícone da página desejada na BottomNavigationBar, este widget exibe o conteúdo na íntegra daquela página.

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

## HomePag

A "Home" é a tela inicial (com índice 0 no IndexedStack da "Main") e ela comporta os seguintes widgets: AppBar, Container, Image, Text, SizedBox e ElevatedButton.

### AppBar

A AppBar

```
AppBar(
  flexibleSpace: Container(
    decoration: const BoxDecoration(
      gradient: LinearGradient(
        begin: Alignment.topCenter,
        end: Alignment.bottomCenter,
        colors: <Color>[
          Color.fromARGB(255, 26, 0, 39), 
          Color.fromARGB(255, 125, 0, 132),
        ]
      ),
    ),
  ), // cor de fundo da AppBar
  title: Text(
    caosCrusier.titulo.toUpperCase(),
    style: TextStyle(
      fontFamily: , // define a fonte do texto
      color: , // define a cor do texto
    ),
  ),
  centerTitle: true, // define que o texto vai ser centralizado 
  leading: caosCrusier.construirIconButton(
    icon: CircleAvatar(foregroundImage: AssetImage(caosCrusier.imgs[4]),),
    onPressed: () => Navigator.push(
      context,
      MaterialPageRoute( // define o caminho da navegação juntamente dos argumentos
        builder: (context) => const DevsPag(),
        settings: RouteSettings(
          arguments: caosCrusier,
        ),
      ),
    ),
  ),
),
```

### Container

O Container é usado por todo o aplicativo da mesma forma, para criar um fundo gradiente, as únicas diferenças são as cores e a borda que alteram a depender do uso. Nesta página ele é usado como fundo da tela e fundo das informações, ambos iniciando no topo da página na direita e finalizando no canto inferior esquerdo.

```
Container(
  decoration: const BoxDecoration(
    gradient: LinearGradient(
      begin: Alignment.topRight,
      end: Alignment.bottomLeft,
      colors: [
        // define as cores do gradiente
      ],
    )
  ),
```

### Image

```
Image.asset(caosCrusier.capa, width: 400, height: 380,),
```

### Text

O Text exibe a sinopse do jogo na tela inicial, tendo, por meio do TextStyle, estilização de fonte, cor e definição de tamanho.

```
Text(
  caosCrusier.sinopse,
  textAlign: TextAlign.justify,
  style: TextStyle(
    fontFamily: 'ABeeZee',
    fontSize: 15,
    color: Colors.white,
  ),
),
```

### SizedBox

O SizedBox é usado para definir o tamanho do 

```
SizedBox(
  height: 40,
  child: ElevatedButton(
    onPressed: () => navegacao(const GamePag()),
    style: const ButtonStyle(
      backgroundColor: WidgetStatePropertyAll(Color.fromARGB(255, 255, 187, 0))
    ),
    child: caosCrusier.construirTextoBotao(title: caosCrusier.textosPag[0])
  ),
),
```

### Outros Widgets

Os widgets a seguir estão declarados dentro da classe Jogo

```
Widget construirTitulo({required String title}){
  return Text(
    title,
    textAlign: TextAlign.center,
    style: TextStyle(
      fontFamily: 'Horizon',
      fontSize: 20,
      color: Color.fromARGB(255, 255, 187, 0),
    ),
  );
}
```

```
Widget construirTitleAppBar({required String title}){
  return Text(
    title,
    style: TextStyle(
      fontFamily: 'MonsterRacing',
      fontSize: 25,
      color: Color.fromARGB(255, 255, 187, 0),
    ),
  );
}
```

```
Widget construirTextoBotao({required String title}){
  return Text(
    title,
    style: TextStyle(
      fontFamily: 'AbeeZee',
      fontSize: 15,
      color: Color.fromARGB(255, 0, 0, 0),
    ),
  );
}
```

```
Widget construirIconButton({
  required VoidCallback onPressed,
  required Widget icon,
}){
  return IconButton(
    onPressed: onPressed,
    icon: icon,
    color: Color.fromARGB(255, 255, 187, 0),
  );
}
```

## GamePag



### AppBar

A AppBar nesta tela é usada da mesma forma que foi usada na 

## ArtePag



### 



## CarSelectPag e CarroPag



### 



## CenarioSelectPag e CenarioPag



### 



## DevsPag



### 



# Vídeo da navegação
