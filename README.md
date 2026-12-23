# HELIUM-278B — THE LAST SIGNAL

Jogo de terror psicológico 2D em pixel art, feito em código (HTML, CSS e JavaScript), em um único arquivo. Funciona no computador, no Android e no iPhone.

> Você é Noah Vance. Acorda em um abrigo subterrâneo sem lembrar como chegou lá. Lá fora, a cidade está em silêncio. Dezessete sessões vieram antes desta.

## Conteúdo

- **Demo 1 — The Silent City:** 20 salas, do abrigo SAFEPOINT-12 até a torre de comunicação.
- **Demo 2 — The Voice Below:** 11 salas, com labirintos, monstros que matam e uma descida até o fundo do oceano.
- **Demo 3 (capítulo 6):** 14 salas, com perseguições e o desfecho dos três monstros.
- **Demo 4 (capítulo 7 — The Second Noah):** 25 salas, incluindo as salas do silêncio.
- **3 espaços de save**, cada um com um código de 12 caracteres para recuperar o progresso.
- Jogue melhor com headphones.
- Cenas animadas, trilha e sons gerados por código, e finais secretos.

## Como jogar

| Ação | Teclado | Celular |
|---|---|---|
| Andar | A / D ou setas | botões ← → |
| Correr | Shift | CORRER |
| Agachar | S | AGACHAR |
| Interagir | E | USAR |
| Lanterna | F | ◉ |
| Pausa e opções | Esc | ❚❚ PAUSE |
| Dica da sala | H | menu de pausa |

Dicas: o ruído chama os monstros, então agache para andar em silêncio. Armários servem de esconderijo. Os enigmas são digitados e a resposta sempre sai de algo que você leu, por isso consulte os Registros.

## Opções

Dificuldade fácil, efeitos reduzidos, modo leve (para aparelhos lentos), legendas de sons, texto grande e controles de toque invertidos. O progresso é salvo automaticamente no aparelho.

## Instalar

- **Android:** baixe o `HELIUM-278B.apk` na aba **Releases**. O app procura a versão mais nova do jogo toda vez que abre.
- **iPhone:** abra o site do jogo no Safari e use Compartilhar › Adicionar à Tela de Início.
- **Computador:** abra o `game/index.html` no navegador.

## Estrutura

- `game/` — o jogo (`index.html`), publicado como site pelo GitHub Pages.
- `app/` — o aplicativo Android, que carrega o jogo do GitHub.
- `.github/workflows/` — montagem automática do APK e do site.

Para atualizar o jogo, basta trocar o `game/index.html`.
