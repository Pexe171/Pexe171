<p>
  <a href="https://davidhenrique.dev.br/">
    <picture>
      <source media="(max-width: 600px)" srcset="./assets/header-mobile.svg" />
      <img src="./assets/header.svg" width="1200" alt="David Henrique · Pexe171. Desenvolvedor em Manaus, Amazonas. Da interface à API, do navegador ao Android. Conheça meu portfólio." />
    </picture>
  </a>
</p>

# David Henrique · Desenvolvedor de software

Sou de Manaus (AM) e desenvolvo aplicações web e Android. Trabalho com Kotlin no celular, TypeScript nas aplicações web e Python em experimentos de visão computacional. Nos meus projetos de Minecraft, uso Java para levar eventos de transmissões ao vivo e novas mecânicas para dentro do jogo.

[Portfólio](https://davidhenrique.dev.br/) · [Catálogo de projetos](#catálogo-de-projetos) · [Decisões de engenharia](./docs/PROJETOS.md)

## Projetos em destaque

### Pojav Studio · Instalação de modpacks no Android

O jogador escolhe um pacote no Modrinth ou no CurseForge, acompanha a preparação e instala a versão no celular. No launcher, baseado no Amethyst/Pojav, separei a preparação do pacote em fila da instalação no aparelho. O instalador confere o tamanho e o hash dos arquivos antes de ativar a nova versão e preserva a instalação anterior.

[Código do Pojav Studio](https://github.com/Pexe171/Pojav-Studio) · [Fluxo da biblioteca pessoal](https://github.com/Pexe171/Pojav-Studio/blob/main/docs/PLAYER-LIBRARY.md)

### EasySSH · Terminal SSH para Android

Criei o EasySSH para abrir um terminal em uma VPS pelo celular. A conexão sai do Android diretamente para o servidor. O app cifra a chave privada usando o Android Keystore e, depois da primeira conexão confirmada, bloqueia o acesso se a identidade do servidor mudar.

[Código do EasySSH](https://github.com/Pexe171/EasySSH) · [Arquitetura](https://github.com/Pexe171/EasySSH/blob/main/docs/ARCHITECTURE.md) · [Versões para teste](https://github.com/Pexe171/EasySSH/releases)

### LIBRAS Trainer · Reconhecimento de letras pela câmera

Uso o MediaPipe para extrair 21 pontos da mão e comparar três classificadores de poses estáticas. Separo as amostras de teste antes de gerar variações para o treino. Assim, a comparação mede o desempenho em exemplos reais reservados para avaliação.

[Código do LIBRAS Trainer](https://github.com/Pexe171/libras-trainer) · [Comparação dos modelos em Python](https://github.com/Pexe171/libras-trainer/blob/main/benchmark.py)

## Catálogo de projetos

Além dos três destaques, estes repositórios completam meu trabalho público.

| Web e ferramentas | O que o projeto faz |
| --- | --- |
| [Amigo Oculto](https://github.com/Pexe171/AmigoOcuto) | Organiza inscrições, listas de presentes e sorteios com envio do resultado por e-mail. Usa React, Express e SQLite. |
| [Luna Web](https://github.com/Pexe171/LunaWEbCompleto) | Galeria em Next.js com registro de autoria e revisão das obras antes da publicação. |
| [Browser Orchestrator](https://github.com/Pexe171/TwitchAds) | Aplicativo Windows em C++ que abre instâncias isoladas do Chromium e acompanha os processos de cada sessão. |

| Android e Libras | O que o projeto faz |
| --- | --- |
| [JuntosNoite](https://github.com/Pexe171/JuntosNoite) | Protótipo Android para assistir em grupo. O anfitrião compartilha posição, pausas e retomadas pelo Supabase Realtime. |
| [LibrasApp](https://github.com/Pexe171/LibrasApp) | Protótipo com CameraX e MediaPipe para coletar amostras da mão. A heurística inicial reconhece as letras A, B, C, L e Y. |
| [Texto em Libras](https://github.com/Pexe171/Texto-em-Libras) | Interface para revisar um texto em português por trechos e reproduzir os sinais em um avatar 3D. A tradução e a animação vêm do VLibras. |
| [EasySSH-Ios](https://github.com/Pexe171/EasySSH-Ios) | Repositório adicional do EasySSH. A implementação publicada é a do cliente Android em Kotlin. |

| Minecraft | O que o projeto faz |
| --- | --- |
| [TikTok Chaos](https://github.com/Pexe171/ModTikTok) | Converte interações de uma LIVE em ações configuráveis no jogo, com simulador de eventos e overlay para OBS. |
| [Lucky Cobblemon](https://github.com/Pexe171/LuckyCobblemon) | Mod Fabric com blocos que guardam um valor de sorte. Ao quebrá-los, o jogador pode encontrar Pokémon, itens ou eventos raros. |
| [Pixelmon Tracker](https://github.com/Pexe171/PixelmonViewr) | Mostra Pokémon e PokéLoot em um radar com filtros e marcadores 3D, a partir das áreas carregadas pelo cliente. |
| [Matador de Mob](https://github.com/Pexe171/MatadorDeMob) | Mod Fabric com painel para escolher criaturas e ajustar alcance e intervalo de ataque. |

[Outros sistemas e experimentos](./docs/PROJETOS.md#outros-sistemas-e-experimentos) · [Repositórios no GitHub](https://github.com/Pexe171?tab=repositories)
