# ATLAS

ATLAS é o back-end do meu laboratório doméstico. Ele representa dispositivos e o estado observado, com uma API e adaptadores para integrar hardware e serviços. O projeto faz parte do PANTHEON, meu ecossistema de projetos pessoais de automação.

**Status:** em desenvolvimento, com código para integração com hardware e Spotify.

## O que já está no repositório

- **ATLAS Desk** — adaptador para o painel físico e configuração do dispositivo. [Veja o adaptador](src/main/java/com/atlas/core/adapter/YellowBoardDeviceAdapter.java).
- **Spotify** — conexão com a conta, consulta ao player e processamento da capa da faixa atual para exibição no painel. [Veja o controlador](src/main/java/com/atlas/core/spotify/SpotifyController.java) e o [serviço de imagens](src/main/java/com/atlas/core/spotify/SpotifyArtworkService.java).

## Tecnologias

Java, Spring Boot, PostgreSQL e Flyway. A [classe de entrada](src/main/java/com/atlas/core/AtlasApplication.java) inicializa a aplicação Spring Boot. A configuração do banco de dados e do Flyway fica em `src/main/resources/application.properties`.
