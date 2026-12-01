# Manutenção do perfil

O [perfil](../README.md) apresenta três projetos em detalhe e reúne os demais repositórios públicos por área. As [notas de engenharia](./PROJETOS.md) explicam decisões de implementação e guardam o catálogo anterior de sistemas privados e experimentos locais.

## Atualizar o conteúdo

- Em 1º de dezembro de 2026, a conta tinha 14 repositórios públicos de projetos, além do repositório do perfil. Os três destaques e as onze entradas do catálogo cobrem esse conjunto.
- Para revisar a lista, consultar a [conta pública](https://github.com/Pexe171?tab=repositories) ou executar `gh api --paginate users/Pexe171/repos --jq '.[] | select(.private == false) | .name'`. Conferir o README de cada projeto novo ou renomeado.
- Usar o nome do produto no texto e o endereço do repositório no link. Por exemplo, o Browser Orchestrator está em `TwitchAds`. Conferir a plataforma na árvore do projeto quando houver ambiguidade, como em `EasySSH-Ios`.
- Vincular decisões técnicas à documentação ou ao arquivo que as implementa. Distinguir resultados medidos, recursos documentados e experimentos.

## Identidade e animação

Grafite, texto claro e vermelho coral, com composição de ficha de projeto: nome grande, fotografia pessoal, uma faixa coral lateral e marcações de enquadramento relacionadas ao trabalho com câmeras. O catálogo usa texto e tabelas nativas do GitHub para manter leitura e links acessíveis.

Os SVGs são autocontidos. A foto fornecida foi incorporada sem alterar o JPEG e exibida na proporção original. Não há scripts, fontes remotas, widgets de estatísticas ou serviços externos de geração de imagens.

As tags `picture` selecionam composições próprias até 600 px: a abertura combina nome, foto e áreas de atuação em uma composição mais curta; o fluxo de trabalho se reorganiza em duas linhas.

- Entrada: 700 ms, deslocamento de 7 px e desaceleração curta.
- Linha de abertura: 1,1 segundo.
- Sinal e fluxo: uma execução de 4 e 3,8 segundos, respectivamente.
- Todos os efeitos param automaticamente e têm versão estática com `prefers-reduced-motion`.
- O conteúdo final permanece visível mesmo sem suporte à animação; as imagens têm texto alternativo no perfil e nas notas de engenharia.

## Regenerar os gráficos

Com Node.js instalado, executar na raiz do repositório:

```sh
node scripts/build-assets.mjs
```

O script usa apenas módulos nativos e lê `assets/david-henrique.jpeg`. Os SVGs gerados são versionados para que o perfil funcione sem build ou GitHub Actions.

Para alterar títulos, paleta ou movimento, editar `scripts/build-assets.mjs`, regenerar e verificar o README no tema claro, no escuro e em uma tela estreita. A pasta `.preview/` é ignorada pelo Git e pode guardar renderizações locais.
