# Tela Main (Principal)

![main](https://github.com/user-attachments/assets/7d7d7288-8065-42ec-b00b-eea773a613e9)

Este script é responsável pela tela inicial do aplicativo "Sapinhos Sapecas", desenvolvido em Flutter. Ele utiliza um carrossel de imagens que alterna automaticamente a cada 7 segundos, graças ao uso de um PageView combinado com um Timer para criar transições suaves entre as imagens. A tela possui uma sobreposição escura para destacar o conteúdo principal, incluindo um texto central que orienta o usuário a "arrastar para cima" para navegar para outra tela, o Menu de Personagens. Essa navegação é implementada com um gesto de arrastar (swipe), utilizando um efeito de transição de deslizamento suave (SlideTransition). O design também inclui um gradiente no rodapé, melhorando a estética geral. Esse script combina funcionalidades interativas e visuais para oferecer uma experiência inicial imersiva e intuitiva aos usuários do aplicativo.

# Tela ViewPersonagem (Principal)

![ViewPersonagem](https://github.com/user-attachments/assets/cf4cc8db-9ee2-40a8-97ab-8b835d12e871)

Este código implementa uma tela de menu dedicada à exibição de personagens no aplicativo Sapinhos Sapecas, com foco na navegação e interação do usuário. A tela principal, representada pela classe MenuScreenPersonagem, é um StatefulWidget que permite ao usuário visualizar os personagens em uma grade organizada e navegar para outras telas, como as de cenários e enredos.

A tela utiliza um GridView.builder para exibir os personagens em formato de cards, organizados em duas colunas. Cada card é representado pela classe CharacterItem, que exibe a imagem de um personagem e permite interação ao ser clicado, direcionando o usuário para uma tela de detalhes específica daquele personagem (CharacterDetailScreen). A lista de personagens é carregada por meio da função getPersonagens(), que fornece os dados necessários para o preenchimento da grade.

Na parte inferior, a tela inclui uma barra de navegação personalizada (CustomBottomNavigationBar), que permite alternar entre diferentes seções do aplicativo. O índice da seção ativa é gerenciado pela variável _selectedIndex, e a navegação é controlada por meio da função _onItemTapped, que utiliza Navigator.push para transitar entre as telas de personagens, cenários e enredos.

A AppBar personalizada no topo da tela exibe o título "Personagens" e inclui um botão para retornar à tela inicial do aplicativo. O botão utiliza Navigator.pushAndRemoveUntil para limpar a pilha de telas e garantir que o usuário volte diretamente para a tela inicial.

O código combina interatividade, organização visual e navegação fluida, proporcionando uma experiência intuitiva para os usuários explorarem os personagens do jogo.