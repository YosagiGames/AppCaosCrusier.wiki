# Finalidade da página

Esta página tem o intuito de apresentar todo o desenvolvimento do aplicativo informativo mobile de Caos Crusier.

# Detalhamento do desenvolvimento

A aplicação tendo o funcionamento de ser um aplicativo informativo tem como base navegação (devido à organização do aplicativo), textos e imagens que ilustram esses textos. Portanto, para iniciar o projeto, foi criada uma nova aplicação por meio da extensão Flutter, do Visual Studio Code, que utiliza a linguagem Dart como sua base. Além disso, como parte das exigências, todos os conteúdos estéticos da aplicação não poderiam ser estáticos, ou seja, deveriam ser provenientes da instância de uma classe, também conhecido como objeto, de tal forma, o diagrama de classes (vide <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Estudo-de-Caso-e-Diagramas"> Estudo de Casos </a>) foi pensado para suprir essa necessidade, assim cada tela é alimentada por uma (ou mais) classe. (Para ver mais, leia <a href="https://github.com/YosagiGames/AppCaosCrusier/wiki/Prot%C3%B3tipo"> Protótipo </a>)

## Main

### Imagem



### Descrição

Iniciando na programação, a Main foi criada e é a tela principal da aplicação, sendo ela a primeira que aparece ao abrir o aplicativo, portanto, essa página é introdutória ao jogo, exibindo sua capa (mostrada por meio de um widget de imagem chamado Image, o qual exibe uma imagem por meio do seu caminho, no caso dessa aplicação, é por meio do caminho local) juntamente da sinopse (exibida por um widget de texto chamado “Text”) e dois botões (widget nomeado como “ElevatedButton”), um que encaminha para uma página com informações mais específicas sobre Caos Crusier e outro que leva para uma tela reservada unicamente sobre Enduro, a inspiração para Caos Crusier ser criado. Em sua estrutura, ela também possui uma barra superior, chamada de App Bar, a qual contém em seu fundo um gradiente de tons de roxo, o nome do jogo e à esquerda um ícone interativo com a imagem do logo da empresa, este que, ao clicar, direciona o usuário para a página de créditos.

Esta página recebe as informações da classe “Jogo”, no entanto, utiliza apenas os atributos dos textos complementares, do título, da capa e da sinopse para exibir o seu conteúdo. Os títulos mostrados são evidenciados por meio de um dos métodos desta classe, o qual retorna um widget para a tela (sendo o “Text”) com as informações e formatação desejada.

Por fim, como parte da decoração da página, existem containers coloridos com gradientes de roxo (que possuem o fundo da página contendo tons mais escuros do que os que ficam atrás das informações) e os botões e textos em destaque têm a mesma cor que os ícones da barra de navegação.

### Alterações Feitas

A Main teve várias alterações ao longo do desenvolvimento, mas a principal que teve foi a unificação da “Home”, que antes era uma página separada visando a funcionalidade do método de navegação anterior da aplicação, que era uma barra de navegação inferior (tal necessitava de uma página própria para ela). Outra alteração foi a adição de um ícone interativo com o logo da Yosagi Games (a empresa desenvolvedora de Caos Crusier) onde, ao ser pressionado, leva para uma página de créditos.

## Sobre o Jogo

### Imagem(ns) 



### Descrição

A tela sobre o jogo contém diversos textos informativos sobre o jogo junto de algumas imagens retiradas do próprio jogo, seu conteúdo consiste em textos,  imagens e dois botões, um que encaminha o usuário para uma tela sobre os carros e cenários e outro que leva para uma tela específica sobre a história do jogo, todos implementados com os mesmos widgets que a Main utiliza. A App Bar desta página é composta pelo mesmo gradiente que a tela principal, o título da página e um ícone de seta para a esquerda (simbolizando retorno) com a função de voltar para a Main.

Esta página recebe como um argumento da navegação a instância da classe “Jogo” que foi feita no arquivo da Main, nesta página quase todos os atributos são usados (exceto a capa e a sinopse, que já foram utilizadas na tela inicial). Os títulos e ícones mostrados são evidenciados por meio dos métodos desta classe, os quais retornam um widget para a tela (sendo o “Text”, igual na tela principal, e “Icon Button”) com as informações e formatação desejada.

Por fim, como parte da decoração da página, existem containers coloridos com gradientes de roxo (que possuem o fundo da página contendo tons mais escuros do que os que ficam atrás das informações) e os botões e textos em destaque têm a mesma cor que os ícones da barra de navegação. 

### Alterações feitas

A única alteração feita nesta página foi a adição de um ElevatedButton que encaminha para a tela de seleção de carros e cenários. 

## Seleção de Carros e Cenários

### Imagem(ns) 



### Descrição

A tela de seleção de carros e cenários consiste em dois containers onde cada um possui o título e um carrossel de imagens interativo (chamado de “Carousel Slider”), que, quando o usuário pressiona a imagem do carro ou cenário desejado, ele é encaminhado para uma tela sobre aquilo que deseja ver. A App Bar desta página é composta pelo mesmo gradiente que a tela principal, o título da página e um ícone de seta para a esquerda (simbolizando retorno) com a função de voltar para a Main.

Assim como as outras telas, esta também é alimentada por uma classe, no caso essa é alimentada pelas classes “Carro” e “Cenario”, as usando para as imagens nos carrosséis e os textos, além do métodos que são usados para exibir os títulos e ícones, da mesma forma que as outras telas.

Por fim, como parte da decoração da página, existem containers coloridos com gradientes de roxo (que possuem o fundo da página contendo tons mais escuros do que os que ficam atrás das informações) e os botões e textos em destaque têm a mesma cor que os ícones da barra de navegação.

### Alterações feitas

As únicas alterações realizadas nesta página foram a unificação das páginas de seleção de carros e seleção de cenários e trocar as listas por carrosséis de imagem interativos.

## Carros

### Imagem(ns) 



### Descrição

Com a navegação por meio do carrossel da tela anterior (seleção de carros e cenários), esta tela recebe como argumento a instância da classe “Carro” para compor seu conteúdo juntamente da classe “Piloto”. Desta forma, o conteúdo desta página se baseia nas informações básicas de cada carro e piloto que são exibidas por meio de alguns widgets de texto e um carrossel de imagens com fotos deles. Ademais, os títulos e ícones são exibidos da mesma forma que nas outras telas, só que feitos com métodos presentes nas classes supracitadas. Por fim, App Bar desta página é composta pelo mesmo gradiente que as telas anteriores, o título da página e um ícone de seta para a esquerda (simbolizando retorno) com a função de voltar para a tela anterior.

Como parte da decoração da página, existem containers coloridos com gradientes de roxo (que possuem o fundo da página contendo tons mais escuros do que os que ficam atrás das informações) e os botões e textos em destaque têm a mesma cor que os ícones da barra de navegação.

## Cenários

### Imagem(ns) 



### Descrição

A tela dos cenários tem o mesmo propósito que a tela de carros, também possuindo um carrossel de imagens e textos informativos sobre o cenário em questão e os títulos sendo feitos da mesma maneira, no entanto, seu foco são os cenários. No quesito orientação a objetos, esta tela recebe como argumento por meio da navegação as informações da instância da classe “Cenario” e seus métodos são aplicados da mesma forma que as telas anteriores. Por fim, App Bar desta página é composta pelo mesmo gradiente que as telas anteriores, o título da página e um ícone de seta para a esquerda (simbolizando retorno) com a função de voltar para a tela anterior.

Como parte da decoração da página, existem containers coloridos com gradientes de roxo (que possuem o fundo da página contendo tons mais escuros do que os que ficam atrás das informações) e os botões e textos em destaque têm a mesma cor que os ícones da barra de navegação.

## Nossa Inspiração

### Imagem(ns) 



### Descrição

A tela sobre a nossa inspiração é focada no jogo “Enduro”, da Atari, e ela expõe as características base do jogo por meio de widgets de imagem, texto e um carrossel, assim como as outras telas. Ademais, a classe responsável por “abastecer” os widgets da página é a “Enduro” e seus métodos são implementados da mesma forma que nas outras páginas. Por fim, App Bar desta página é composta pelo mesmo gradiente que as telas anteriores, o título da página e um ícone de seta para a esquerda (simbolizando retorno) com a função de voltar para a tela anterior.

Como parte da decoração da página, existem containers coloridos com gradientes de roxo (que possuem o fundo da página contendo tons mais escuros do que os que ficam atrás das informações) e os botões e textos em destaque têm a mesma cor que os ícones da barra de navegação.

### Alterações feitas

Devido à adversidades, foi necessário remover o pedaço da página que era reservado para o gameplay.

## História

### Imagem(ns) 



### Descrição

A tela de história é a mais simples do aplicativo, consistindo em apenas textos e uma imagem do mapa mundial do universo para explicar a história de Caos Crusier, os quais são alimentados pela classe “História” incluindo os títulos. Por fim, App Bar desta página é composta pelo mesmo gradiente que as telas anteriores, o título da página e um ícone de seta para a esquerda (simbolizando retorno) com a função de voltar para a tela anterior.

Como parte da decoração da página, existem containers coloridos com gradientes de roxo (que possuem o fundo da página contendo tons mais escuros do que os que ficam atrás das informações) e os botões e textos em destaque têm a mesma cor que os ícones da barra de navegação.

### Alterações feitas

A única diferenciação da página finalizada para a prototipação é que a versão final tem apenas uma imagem nesta página, essa decisão foi tomada após perceber a falta de necessidade de mais imagens para esta tela.

## Créditos

### Imagem(ns) 



### Descrição

Por fim, a tela de créditos foi feita usando os seguintes widgets: Circle Avatar exibindo a logo da empresa em uma imagem com formato circular, vários textos (com a descrição da empresa e as funções de cada integrante da equipe) e a parte sobre os desenvolvedores foi posta em um List View. Ademais, App Bar desta página é composta pelo mesmo gradiente que as telas anteriores, o título da página e um ícone de seta para a esquerda (simbolizando retorno) com a função de voltar para a tela anterior.

Além disso, como parte da orientação a objetos, os conteúdos desta página recebem informações das classes “Empresa” e “Devs”, incluindo os métodos de cada uma que são os mesmos que das outras classes e implementados da mesma forma que elas.

E como parte da decoração da página, existem containers coloridos com gradientes de roxo (que possuem o fundo da página contendo tons mais escuros do que os que ficam atrás das informações) e os botões e textos em destaque têm a mesma cor que os ícones da barra de navegação.

## Arte

Devido a uma revisão no protótipo e no projeto como um todo, foi decidido que esta página não existiria mais por uma falta de necessidade de uma página sobre a arte.

# Vídeo da navegação
