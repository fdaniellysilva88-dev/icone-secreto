# Ícone Secreto

Jogo de dedução solo e multiplayer em português, com 2.644 cartas de cultura pop e 15 temas.

**Jogar:** https://fdaniellysilva88-dev.github.io/icone-secreto/

## Como funciona

- **Solo (1 pessoa):** escolha o tema e o tamanho do tabuleiro. O sistema sorteia uma carta localmente e responde a perguntas selecionáveis com base no catálogo. Dados ausentes são sinalizados por “Não consta”. Elimine cartas, faça palpites e tente descobrir o segredo, sem sala, cadastro, limite de tempo ou conexão com o servidor de partidas. É possível começar outra rodada ao final.

- **Duelo (2 pessoas):** cada pessoa recebe uma carta secreta. Ambas as cartas sempre pertencem ao tabuleiro compartilhado, e as eliminações são individuais.
- **Grupo (3–12 pessoas):** a anfitriã guarda a carta da rodada; os demais alternam perguntas e palpites. Escolha de 1 a 5 segredos por partida, apresentados um de cada vez. Cada acerto vale um ponto; o maior placar vence. Empates são possíveis.
- Imagens nas cartas, ficha privada, sugestões de perguntas filtradas ou misturadas conforme os temas da sala e perguntas escritas ou realizadas pela chamada de voz.

- Use **Dar um palpite** na sua vez, selecione uma carta e confirme. Se restar uma só, o botão já sugere a última carta. O servidor verifica o acerto e encerra a rodada automaticamente. A ficha de respostas pode ser expandida ou recolhida, e os controles de resposta ficam acima dela.

- Fichas técnicas compactas por tema, com premiações separadas, filmes, séries e músicas conhecidas. Dados básicos e exemplos disponíveis localmente; dados complementares consultados de Wikidata e outras referências. Uma indicação ou ausência de registro nunca é tratada como vitória ou derrota.

## Código e hospedagem

O `index.html` é a interface estática pronta para GitHub Pages. O arquivo `icone-secreto-codigo.zip` contém a fonte legível. Para reconstruir, extraia-o, execute `npm install`, `npm run test` e `npm run build`. Publique o `index.html` resultante.

O multiplayer utiliza o servidor do Ícone Secreto em https://icone-secreto.energeticsage9.chatgpt.site/api/game, que deve permanecer disponível. Esse backend mantém as salas e os segredos privados; seu código de referência está incluído no ZIP, mas o GitHub Pages não executa um servidor ou banco D1.

As imagens são carregadas de catálogos de referência quando disponíveis, incluindo Data Dragon, VALORANT-API, Wikipédia e wikis temáticas; os direitos de cada imagem pertencem aos respectivos titulares. Uma imagem indisponível é sinalizada na carta.

Não há credenciais nem dados privados de partidas neste repositório.

## Catálogo ampliado

2.644 cartas no total: 536 filmes, 286 séries, 283 atores e atrizes, 214 artistas internacionais, 158 de música brasileira, 61 de K-pop, 222 títulos de jogos e os demais temas originais. Os IDs das 864 cartas iniciais foram preservados. O catálogo pode ser pesquisado e filtrado por gênero; a seleção de gênero de cada tema também é aplicada pelo servidor ao sorteio da partida.

O catálogo inicial está em `lib/deck.ts`; a ampliação estruturada, em `lib/catalog-expansion.ts`. Cada registro de título possui ano, gêneros, referência e pistas locais. Artistas possuem área de atuação/estilo e exemplos de obras. Para evitar mudar IDs existentes, acrescente novos registros **ao final do arquivo**, sem reordenar os anteriores. `lib/catalog-filters.ts` define os filtros válidos. Esta é uma seleção editorial, não uma base exaustiva; gêneros e obras são exemplos, e fotos/premiações complementares dependem de referências externas.

### Drag & Realities

São 411 perfis de participantes, com 600 participações registradas: RuPaul’s Drag Race (1–19, elenco anunciado da 19), All Stars (1–11), Drag Race Brasil (1–2), Global All Stars (1), Corrida das Blogueiras (1–8, 8ª em andamento) e campeãs das demais versões internacionais. O jogo inclui também 5 artistas drag do baralho anterior. Cada perfil é único, mesmo quando participou de mais de uma edição. 91 pessoas campeãs da franquia Drag Race (92 coroas) e 7 campeãs da Corrida. Os filtros por programa, coleção e campeãs funcionam nos três modos de jogo; a ficha registra temporadas, resultados e títulos sem atribuir vitória a edições pendentes. Artistas homônimas de cartas de outras categorias são distinguidas no título, e a carta de DaCota Monteiro manteve o ID e foi movida de Internet para Drag & Realities.

Dados e mapa de fontes em `lib/drag-realities.ts`, recorte de 25/12/2026. As versões internacionais adicionais não são elencos completos: incluem vencedoras e participações cruzadas registradas. Fotos dependem de referências disponíveis e identificáveis, sem substituir imagens ausentes por fotos de homônimos.
