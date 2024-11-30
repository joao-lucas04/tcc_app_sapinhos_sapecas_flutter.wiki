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
