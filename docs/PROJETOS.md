# Decisões de engenharia

[← Voltar ao perfil](../README.md)

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="../assets/workflow-mobile.svg" />
    <img src="../assets/workflow.svg" width="1200" alt="Meu fluxo de trabalho: entender o uso, construir, testar e ajustar com o uso." />
  </picture>
</p>

## Preparar uma instalação que possa ser retomada

No **Pojav Studio**, preparar um modpack envolve resolver dependências de fontes diferentes e baixar vários arquivos no Android. A API delega a preparação a uma fila BullMQ com Redis. O celular baixa os arquivos das origens autorizadas e pode reaproveitar os que já passaram pela verificação de tamanho e hash. A instalação anterior fica disponível enquanto a próxima é preparada. [Biblioteca pessoal](https://github.com/Pexe171/Pojav-Studio/blob/main/docs/PLAYER-LIBRARY.md)

Outra decisão foi separar preferências de arquivos de jogo. A conta sincroniza a versão escolhida, os favoritos e os controles de toque. Os mundos ficam no aparelho. Se duas pessoas usando a mesma conta editarem o mesmo perfil em aparelhos diferentes, a interface permite escolher qual revisão aplicar. [Pojav Studio](https://github.com/Pexe171/Pojav-Studio)

## Reconhecer o servidor nas próximas conexões

No **EasySSH**, salvo a impressão digital do servidor quando a pessoa confirma o primeiro acesso. Se o servidor apresentar outra chave em uma conexão posterior, o cliente bloqueia a sessão. A chave privada do usuário é cifrada no aparelho com uma chave mantida pelo Android Keystore. [Arquitetura do EasySSH](https://github.com/Pexe171/EasySSH/blob/main/docs/ARCHITECTURE.md)

O repositório inclui um servidor SSH de teste em Docker. Com ele, é possível exercitar a conexão do emulador antes de configurar uma VPS. [Ambiente de teste do EasySSH](https://github.com/Pexe171/EasySSH)

## Avaliar o reconhecimento de letras

No **LIBRAS Trainer**, cada amostra contém as três coordenadas de 21 pontos da mão. Reservo parte das amostras reais para teste antes de ampliar o conjunto de treino. Isso reduz o risco de avaliar o modelo com uma variação da mesma pose que ele acabou de aprender. O benchmark compara Random Forest, SVM e uma rede neural MLP, registrando acurácia e tempo de predição. [Código do benchmark](https://github.com/Pexe171/libras-trainer/blob/main/benchmark.py)

No Android, o **LibrasApp** usa uma heurística própria para cinco letras. A coleta também registra tentativas com outras letras para estudo posterior. No **Texto em Libras**, a entrada é texto em português. O VLibras fornece a tradução e o avatar, e a interface permite editar e traduzir novamente um trecho preservando os demais. [Arquitetura do LibrasApp](https://github.com/Pexe171/LibrasApp/blob/main/docs/arquitetura.md) · [Texto em Libras](https://github.com/Pexe171/Texto-em-Libras)

## Lidar com picos de eventos ao vivo

No **TikTok Chaos**, cada interação recebida pelo conector comunitário do TikTok passa pelas regras configuradas pelo jogador. Limites de fila e de frequência controlam quantas ações chegam ao Minecraft de uma vez. O simulador permite experimentar uma regra antes de abrir a LIVE. [TikTok Chaos](https://github.com/Pexe171/ModTikTok)

## Outros sistemas e experimentos

O catálogo abaixo reúne os sistemas privados e as ferramentas locais que documentei em setembro de 2026.

<details>
<summary><strong>Sistemas com código privado</strong></summary>

| Projeto | O que desenvolvo |
| --- | --- |
| **Ajudante de Delivery · Web** (`Ajuda-Delivery`) | Central de pedidos e cardápio, integração com iFood e propostas assistidas por IA. Next.js, PostgreSQL, Prisma e filas. |
| **Ajudante de Delivery · Android** (`Ajuda-Delivery-App`) | Cliente nativo para operar pedidos e acompanhar a loja pelo celular, conectado à API do produto. Java e Android Keystore. |
| **CrmPexe** | CRM com múltiplos espaços de trabalho, funil comercial, conversas e automações. React, NestJS, PostgreSQL, Chatwoot e n8n. |
| **Ligador Leads** (`LigadorLeads`) | Distribuição de leads, lotes por atendente, controle de filas e painel operacional. TypeScript, Express, React e SQLite. |
| **BodyMap360** | Pipeline experimental de captura de pose corporal por vídeo, visualização de landmarks e exportação de dados. Python, MediaPipe, OpenCV e FastAPI; avatar 3D no roadmap. |
| **ChatMath** (`ChatMathMod`) | Mod para identificar desafios matemáticos e de palavras no chat do Minecraft, com resolução local, HUD e controles de resposta. Java e Fabric. |
| **Portfólio** (`Portfolio`) | Meu site com apresentação dos projetos e uma experiência 3D com personagem animado. React, TypeScript, Three.js e Cloudflare. [Visitar ↗](https://davidhenrique.dev.br/) |

</details>

<details>
<summary><strong>Além do GitHub · ferramentas e experimentos locais</strong></summary>

Também mantenho projetos locais, em diferentes estágios de desenvolvimento. Alguns já aparecem no meu portfólio; outros são ferramentas de uso próprio e protótipos.

| Projeto | Foco |
| --- | --- |
| **Arquivo Dourado / Wiki Gold and Glory** | Extração e organização de dados de Unity/IL2CPP em uma wiki bilíngue, com busca e visualização 3D. Python, React e Three.js. |
| **Dossiê Fácil** | Organização de documentos por cliente, importação em lote, conversão e junção de PDFs. Extensão Chrome/Edge e helper local em TypeScript. |
| **Central de Bots Telegram** | Painel para operar lojas digitais, catálogos, estoque, pedidos e pagamentos em múltiplos bots. Next.js, NestJS, PostgreSQL e BullMQ. |
| **CurriculoZap** | Leitura de imagens de vagas, preparação de candidaturas e envio de currículo após revisão humana, com perfis e histórico separados. |
| **AUTO CADASTRO** | Aplicativo Windows e extensão para extrair dados de documentos e auxiliar no preenchimento de formulários. Python e OCR; integração com o formulário real ainda depende de validação. |
| **Editor AI** | Experimentos de edição e processamento de vídeo com modelos locais, cache de mídia e renderização acelerada por GPU. |
| **Lives Mailer / JavaDiv** | API de campanhas por e-mail, com agendamento, consentimento, descadastro e histórico. Java, Spring Boot e PostgreSQL. |
| **Lead CRM Desktop** | Gestão local de leads e etapas de atendimento. Base Electron/React com SQLite e uma reimplementação inicial em C++/Qt. |
| **Vaga Automática** | Aplicação de apoio a candidaturas e preparação de conteúdo com IA. React, NestJS, Prisma e SQLite. |
| **Campanhas de e-mail** | Importação de planilhas, mensagens personalizadas, fila persistente e acompanhamento de devoluções e atendimento. |
| **Agente de atendimento** | Assistente de WhatsApp para conversar com clientes e organizar agendamentos. Node.js e integração com modelos de linguagem. |
| **Discord Loja Bot** | Bot para organizar uma loja de produtos digitais e serviços no Discord. Node.js e discord.js. |
| **Browser Session Assist** | Ferramenta local para manter uma sessão de navegador entre execuções e apoiar fluxos com login manual. |

</details>
