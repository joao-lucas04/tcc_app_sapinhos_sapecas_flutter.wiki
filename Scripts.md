# Tela Main (Principal)

![main](https://github.com/user-attachments/assets/7d7d7288-8065-42ec-b00b-eea773a613e9)

Este script é responsável pela tela inicial do aplicativo "Sapinhos Sapecas", desenvolvido em Flutter. Ele utiliza um carrossel de imagens que alterna automaticamente a cada 7 segundos, graças ao uso de um PageView combinado com um Timer para criar transições suaves entre as imagens. A tela possui uma sobreposição escura para destacar o conteúdo principal, incluindo um texto central que orienta o usuário a "arrastar para cima" para navegar para outra tela, o Menu de Personagens. Essa navegação é implementada com um gesto de arrastar (swipe), utilizando um efeito de transição de deslizamento suave (SlideTransition). O design também inclui um gradiente no rodapé, melhorando a estética geral. Esse script combina funcionalidades interativas e visuais para oferecer uma experiência inicial imersiva e intuitiva aos usuários do aplicativo.
<br>
# Tela ViewPersonagem

![ViewPersonagem](https://github.com/user-attachments/assets/cf4cc8db-9ee2-40a8-97ab-8b835d12e871)

Este código implementa uma tela de menu dedicada à exibição de personagens no aplicativo Sapinhos Sapecas, com foco na navegação e interação do usuário. A tela principal, representada pela classe MenuScreenPersonagem, é um StatefulWidget que permite ao usuário visualizar os personagens em uma grade organizada e navegar para outras telas, como as de cenários e enredos.

A tela utiliza um GridView.builder para exibir os personagens em formato de cards, organizados em duas colunas. Cada card é representado pela classe CharacterItem, que exibe a imagem de um personagem e permite interação ao ser clicado, direcionando o usuário para uma tela de detalhes específica daquele personagem (CharacterDetailScreen). A lista de personagens é carregada por meio da função getPersonagens(), que fornece os dados necessários para o preenchimento da grade.

Na parte inferior, a tela inclui uma barra de navegação personalizada (CustomBottomNavigationBar), que permite alternar entre diferentes seções do aplicativo. O índice da seção ativa é gerenciado pela variável _selectedIndex, e a navegação é controlada por meio da função _onItemTapped, que utiliza Navigator.push para transitar entre as telas de personagens, cenários e enredos.

A AppBar personalizada no topo da tela exibe o título "Personagens" e inclui um botão para retornar à tela inicial do aplicativo. O botão utiliza Navigator.pushAndRemoveUntil para limpar a pilha de telas e garantir que o usuário volte diretamente para a tela inicial.

O código combina interatividade, organização visual e navegação fluida, proporcionando uma experiência intuitiva para os usuários explorarem os personagens do jogo.
<br>
# Tela ViewEnredo

![ViewEnredo](https://github.com/user-attachments/assets/0eb74cec-bbc0-403c-a06f-d1408f6a53cf)

O código acima implementa a tela de menu MenuScreenEnredo para o aplicativo Sapinhos Sapecas. Essa tela exibe uma lista de enredos em um layout de grade interativo, possibilitando a navegação para mais detalhes de cada item. A interface é construída utilizando Flutter e foi projetada para ser intuitiva e agradável visualmente, seguindo as cores e temas do aplicativo.

A classe MenuScreenEnredo é um StatefulWidget que usa um conjunto de objetos Enredo, retornados pela função getEnredos(), para preencher uma grade de itens. Cada enredo é representado por uma imagem dentro de um componente CharacterItem, que é clicável e direciona o usuário para uma tela de detalhes (CharacterDetailScreenEnredo).

A navegação entre telas é implementada utilizando Navigator.push, e a tela possui uma barra de navegação inferior personalizada (CustomBottomNavigationBar) que permite alternar entre as seções de Personagens, Cenários e Enredos. O índice selecionado da barra é controlado por _selectedIndex, que é atualizado ao clicar em uma das opções. Quando o usuário seleciona a aba correspondente a enredos, a tela atual é mantida.

A AppBar inclui um botão de voltar (IconButton) que permite retornar à tela principal do aplicativo, removendo todas as rotas anteriores para garantir um fluxo limpo de navegação. O layout principal da tela utiliza um GridView.builder, que ajusta dinamicamente os itens exibidos com base na lista de enredos. A grade está configurada para ter uma coluna, espaçamento entre os cards e uma proporção de largura para altura definida como 1.8.

Cada item do grid (CharacterItem) é estilizado com bordas arredondadas e exibe uma imagem a partir de uma URL. O componente também é envolvido por um GestureDetector, permitindo ações ao toque. Ao clicar em um item, o aplicativo redireciona para a tela de detalhes daquele enredo específico.

O design da tela mantém um padrão visual consistente com o aplicativo, utilizando a paleta de cores principal do tema (verde escuro e branco) e enfatizando a simplicidade e usabilidade para o público-alvo.
<br>
# Tela ViewCenario

![ViewCenario](https://github.com/user-attachments/assets/78e9b23d-4893-49b2-8bbd-b9d71b8f4348)

O código define a tela MenuScreenCenario, parte do aplicativo Sapinhos Sapecas, que exibe uma lista de cenários organizados em formato de grade. A tela é implementada como um StatefulWidget, utilizando uma lista de objetos Cenario obtida pela função getCenarios(). Cada item da lista é apresentado como um card em um GridView.builder, com proporções ajustadas para largura e altura (1.8). A grade é configurada para uma única coluna, com espaçamentos uniformes de 8px entre os itens.

A tela possui uma barra de navegação inferior personalizada, implementada por meio do widget CustomBottomNavigationBar, que permite alternar entre as seções do app: Personagens, Cenários e Enredos. O índice da aba selecionada é gerenciado pela variável _selectedIndex, e a função _onItemTapped manipula a navegação para as telas correspondentes utilizando Navigator.push. Quando a aba de Cenários é selecionada, nenhuma ação adicional é realizada, pois o usuário já está nessa seção.

A interface também conta com uma AppBar estilizada, que inclui um botão de retorno à tela principal (MainApp) utilizando Navigator.pushAndRemoveUntil, removendo as rotas anteriores da pilha de navegação. Cada card de cenário é criado pelo componente CharacterItem, que exibe uma imagem (imgUrl) com bordas arredondadas. Os cards são interativos, respondendo ao toque do usuário para abrir detalhes do cenário correspondente através do CharacterDetailScreenCenario. Essa organização proporciona uma experiência de navegação fluida e intuitiva, alinhada ao design temático do aplicativo.

# Tela PainelPersonagem

![PainelPersonagem](https://github.com/user-attachments/assets/80fba2ad-e905-4c02-9880-9bd4e484c0a4)

O código define a tela CharacterDetailScreen, um StatefulWidget que apresenta detalhes de um personagem selecionado. Os dados do personagem são passados como um parâmetro Personagem ao widget.

A estrutura da interface utiliza um CustomScrollView com um SliverAppBar, estilizado com a cor principal do personagem (CorPrincipal), e um SliverList que organiza os elementos de conteúdo.

A seção inicial exibe o nome, apelido, e informações do personagem, como idade, peso, altura, naturalidade e ocupação, utilizando um layout de Row e Column. A imagem de perfil do personagem é exibida com bordas arredondadas através de um ClipRRect.

Abaixo, são apresentadas duas categorias de mídia: Stories e Fotos. Cada categoria utiliza um Row para organizar imagens, como GIFs (gifUrl) e fotos (imageUrl), com bordas arredondadas e espaçamento entre elas.

Essa interface combina elementos visuais e layout dinâmico, proporcionando uma experiência imersiva para explorar os detalhes do personagem no aplicativo Sapinhos Sapecas.

# Tela PainelEnredo

![PainelEnredo](https://github.com/user-attachments/assets/93f3b0e2-019a-436f-aa0b-f883d2b53c86)

O código define a tela CharacterDetailScreenEnredo, um StatefulWidget que exibe detalhes de um enredo de história dentro do aplicativo Sapinhos Sapecas. O enredo é passado como parâmetro para o widget, utilizando a classe Enredo.

A interface é estruturada com um fundo colorido utilizando um Container com cor personalizada. Dentro do Container, um SingleChildScrollView permite rolar a página para acomodar o conteúdo, que é estruturado dentro de uma Column.

O layout contém um Stack para a exibição da imagem de capa do enredo, com bordas arredondadas através de ClipRRect. Um ícone de voltar é posicionado no canto superior esquerdo, permitindo que o usuário retorne ao menu anterior quando pressionado. Ao pressionar o ícone, é feita a navegação para a tela MenuScreenEnredo.

Abaixo da imagem, há uma seção com o título do enredo em destaque, utilizando Text com estilo de fonte maior e negrito. A história do enredo é exibida em texto de tamanho menor.

Essa tela é projetada para fornecer uma maneira interativa e detalhada de explorar os enredos dentro do jogo, com uma interface simples e intuitiva.

# Tela PainelCenario

![PainelCenario](https://github.com/user-attachments/assets/9000b629-93b2-4c3c-a53d-aaf7c379c186)

Este código implementa uma tela de detalhes de um cenário no aplicativo Sapinhos Sapecas. A tela exibe informações como o nome do cenário, sua descrição, imagens e o objetivo do cenário. A interface é composta por uma imagem principal no topo, que pode ser seguida por uma navegação entre várias imagens do cenário, com setas de navegação à esquerda e à direita. A navegação pelas imagens é interativa e circular, permitindo ao usuário ver todas as imagens disponíveis. Além disso, o código inclui um botão de voltar, que direciona o usuário de volta à tela principal de cenários. A experiência é aprimorada com o uso de SingleChildScrollView, garantindo que o conteúdo seja rolável em dispositivos de diferentes tamanhos.

# Classe Personagem

![Personagem](https://github.com/user-attachments/assets/3f58ee16-5cc5-4271-b1f1-bf599867dc6b)

Este código define a classe Personagem e a função getPersonagens, que retorna uma lista de instâncias de personagens, cada um com atributos como nome, idade, altura, peso, naturalidade, ocupação, apelido, imagem, gif e uma cor principal associada. A lista inclui personagens com características diversas, como Ronaldinho Nazário Sapo, Romário Vasco Sapo, Marta Brasilia Sapo, entre outros, e seus respectivos dados, incluindo URLs para imagens e gifs. Esses personagens são usados no jogo "Sapinhos Sapecas", proporcionando uma variedade de figuras, cada uma com suas características e aparência únicas, representadas por imagens e animações. A função getPersonagens adiciona cada personagem à lista e a retorna para ser usada em outras partes do código, como na exibição de informações sobre os personagens no jogo.

# Classe Enredo

![Enredo](https://github.com/user-attachments/assets/54c2e6dc-3f73-475e-9509-501c0b3d4e48)

Este código define a classe Enredo e a função getEnredos, que retorna uma lista de instâncias de enredos. Cada enredo é representado por um título, uma história e uma URL para uma imagem relacionada à cena. A lista de enredos descreve uma narrativa dividida em quadrinhos, acompanhando a jornada dos personagens principais (os sapinhos sapecas) enquanto eles buscam por seu tio, Tio Luxo, que foi sequestrado.

A narrativa é composta por sete cenas, cada uma com uma imagem e um trecho de história que guia o jogador ou espectador através da trama. O enredo começa com a visita dos sapinhos à casa do tio, segue com o mistério de seu desaparecimento e culmina na busca e resgates deles, levando a um final em que os sapinhos recebem presentes como recompensa pela bravura. As imagens associadas ajudam a ilustrar as cenas e criar uma atmosfera visual envolvente para a história.

A função getEnredos popula uma lista com as instâncias da classe Enredo e a retorna, permitindo que essa lista seja usada em outras partes do aplicativo, como em uma tela de exibição ou como parte da interação do jogador com a história do jogo.

# Classe Cenario

![Cenario](https://github.com/user-attachments/assets/7b081a98-d9ee-41b2-99b2-b9cb073d075d)

O código define a classe Cenario e a função getCenarios, que retorna uma lista de instâncias dessa classe. Cada cenário contém informações detalhadas sobre o nome, imagem, descrição, objetivo e uma lista de imagens relacionadas à fase do jogo. Esses cenários representam diferentes locais que os personagens principais exploram ao longo da história.

O primeiro cenário, chamado "Casarão Abandonado", é uma grande casa cheia de desafios e obstáculos, onde os sapinhos precisam usar suas habilidades para passar por capangas até derrotar o vilão final e resgatar o tio raptado. O "Cassino Saltitante" apresenta um labirinto confuso que o jogador precisa resolver para chegar à sala secreta do vilão. No "Prédio em Construção", os jogadores enfrentam combates e parkour em diversos andares até alcançar o topo e enfrentar outro vilão. Já na "Taverna da Madeira", a fase exige que o jogador descubra a senha de uma porta trancada e passe despercebido pelos capangas para encontrar o vilão final.

Cada fase tem um objetivo específico que envolve vencer inimigos, resolver quebra-cabeças ou superar obstáculos. A recompensa por completar as fases é desbloquear novas áreas e avançar na história do jogo. As imagens associadas a cada fase ajudam a ilustrar os ambientes e criar uma atmosfera imersiva para os jogadores.

# Classe BarraNav

![Barra](https://github.com/user-attachments/assets/53e123c0-2a53-44b7-abbc-959966300d7e)

O código define um widget personalizado chamado CustomBottomNavigationBar, que representa uma barra de navegação inferior para um aplicativo Flutter. Este widget utiliza o BottomNavigationBar do Flutter, permitindo a navegação entre diferentes seções do aplicativo. A barra possui três itens de navegação: "Personagens", "Cenários" e "Enredo", cada um com um ícone correspondente.

O widget recebe dois parâmetros: currentIndex, que representa o índice do item atualmente selecionado, e onTap, uma função callback que é chamada sempre que um item da barra de navegação é tocado. A função onTap deve manipular a troca do índice selecionado e a navegação para a seção correspondente.

O BottomNavigationBar tem a cor de fundo definida por Color.fromARGB(255, 54,101,42) (um tom de verde) e o item selecionado é destacado com a cor branca, utilizando a propriedade selectedItemColor. O índice atual é passado através de currentIndex e a mudança do índice é manipulada pela função onTap.
