Nesta página terão os widgets utilizados no aplicativo e as formas nas quais eles foram implementados.

## Widgets
### AppBar
Este widget fica na parte superior da tela e pode ser manipulado de diversas formas para que fique da forma desejada. No aplicativo, a App Bar é estática nas páginas principais, tendo o nome do jogo na cor dourada e um gradiente azul de cima para baixo.

Parâmetros utilizados:

```
appBar: AppBar(
  title: //texto que aparece
  centerTitle: //centraliza o texto
  flexibleSpace: //usado para fazer o gradiente
),
```

### BottomNavigationBar
Este widget fica na parte inferior da tela e possui vários parâmetros para que fique da melhor forma na aplicação, além de ser responsável pela navegação. Nesta aplicação, a BottomNavigationBar é o principal meio de navegação pelas telas, possuindo o nome e ícone referente à tela que irá direcionar e um gradiente azul de baixo para cima. 

Parâmetros usados:
```
bottomNavigationBar: Stack(
  
),
```

### Text
Este widget guarda uma sequência de texto simples com uma estilização única, a qual pode ser feita com a propriedade "style". O widget será usado por todo o aplicativo e conterá tanto textos estáticos quanto textos originados de um objeto.

### Image
Este widget exibe imagens, sejam elas da internet usando URL ou imagens locais. No aplicativo, este widget carregará imagens locais e estará presente no aplicativo todo.

### Icon
É um widget gráfico que exibe ícones que pré-definidos dentro do armazenamento do Flutter. Na aplicação, este widget está presente na BottomNavigationBar e na AppBar das telas secundárias.

### SingleChildScrollView
É uma caixa única que permite o usuário rolar a tela para ver todo o conteúdo dentro do widget. No aplicativo, a SingleChildScrollView será usada nas telas "Sobre o jogo", "História" e "Arte", as páginas que tem mais informações.

### ListView