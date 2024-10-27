# Finalidade da Página

Nesta página terão os widgets utilizados no aplicativo e as formas nas quais eles foram implementados.

# Widgets

## Lista de Widgets Usados no Aplicativo

- <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Widgets#appbar"> AppBar; </a>
- <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Widgets#bottomnavigationbar"> BottomNavigationBar; </a>
- <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Widgets#elevatedbutton"> ElevatedButton; </a>
- <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Widgets#iconbutton"> IconButton; </a>
- <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Widgets#image"> Image; </a>
- <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Widgets#listview"> ListView; </a>
- <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Widgets#singlechildscrollview"> SingleChildScrollView; </a>
- <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Widgets#text"> Text. </a>

## AppBar

Este widget fica na parte superior da tela e pode ser manipulado de diversas formas para que fique da forma desejada. No aplicativo, a App Bar é estática nas páginas principais, tendo o nome do jogo na cor dourada e um gradiente azul de cima para baixo.

Parâmetros utilizados no aplicativo:

```
appBar: AppBar(
  title: , // texto que aparece
  centerTitle: , // centraliza o texto
  flexibleSpace: Container( // usado para fazer o gradiente
    decoration: const BoxDecoration(
      gradient: LinearGradient(
        begin: , // define o início do gradiente
        end: , // define o fim do gradiente
        colors: [
          // define as cores do gradiente
        ],
      ),
    ),
  ),
),
```

## BottomNavigationBar

Este widget fica na parte inferior da tela e possui vários parâmetros para que fique da melhor forma na aplicação, além de ser responsável pela navegação. Nesta aplicação, a BottomNavigationBar é o principal meio de navegação pelas telas, possuindo o nome e ícone referente à tela que irá direcionar e um gradiente azul de baixo para cima. 

Parâmetros usados no aplicativo:

```
bottomNavigationBar: Stack( // faz com que a BottomNavigationBar possa ter o fundo como gradiente e que os itens apareçam na frente
  children: [
    Container(
            // mesmos parâmetros que os da AppBar
            ),
            height: // define altura do container para ser a mesma da BottomNavigationBar
          ),
    BottomNavigationBar(
      backgroundColor: , // define a cor de fundo 
      elevation: , // define a elevação
      type: , // define o tipo da BottomNavigationBar
      fixedColor: , // define a cor do item selecionado
      unselectedItemColor: , // define a cor dos itens não selecionados
      currentIndex: , // define o index/opçao atual
      onTap: (){}, // define qual ação será feita quando clicar no item
      items: const [ // itens da BottomNavigationBar
        BottomNavigationBarItem(
          icon: // define o ícone
          label: // define a "etiqueta"/o nome do item
        ),
      ], 
    ),
  ]
),
```

## ElevatedButton



## Icon

É um widget gráfico que exibe ícones que pré-definidos dentro do armazenamento do Flutter. Na aplicação, este widget está presente na BottomNavigationBar e na AppBar das telas secundárias.

```
Icon(
  Icons., // define qual vai ser o ícone exibido
  color: // define a cor do ícone
)
```

## Image

Este widget exibe imagens, sejam elas da internet usando URL ou imagens locais. No aplicativo, este widget carregará imagens locais e estará presente no aplicativo todo.

```
Image.asset(
  '', // caminho do local da imagem
  width: , // define a largura
  height: , // define a altura da imagem
),
```

## ListView



## SingleChildScrollView

É uma caixa única que permite o usuário rolar a tela para ver todo o conteúdo dentro do widget. No aplicativo, a SingleChildScrollView será usada nas telas "Sobre o jogo", "História" e "Arte", as páginas que tem mais informações.

## Text

Este widget guarda uma sequência de texto simples com uma estilização única, a qual pode ser feita com a propriedade "style". O widget será usado por todo o aplicativo e conterá tanto textos estáticos quanto textos originados de um objeto.

```
Text(
  '',
  textAlign: , // define o alinhamento do texto
  style: TextStyle( // estiliza o texto
    fontFamily: , // define a fonte do texto
    fontSize: , // define o tamanho do texto
    color: , // define a cor do texto
  ),
),
```