# Ícone Secreto

Jogo de dedução multiplayer em português, com 864 cartas de cultura pop e 15 temas.

**Jogar:** https://fdaniellysilva88-dev.github.io/icone-secreto/

## Como funciona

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
