# HELIUM-278B — THE LAST SIGNAL

Jogo de terror psicológico 2D em um único HTML.

- `game/index.html` é o jogo. **Para atualizar o jogo, é só trocar esse arquivo.**
- Android: o workflow "Gerar APK" cria o `HELIUM-278B.apk` na aba Releases. O app busca a versão nova do jogo no GitHub toda vez que abre (sem internet, usa a última baixada).
- iPhone: o workflow "Publicar jogo" coloca o jogo em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`. Abra no Safari › Compartilhar › Adicionar à Tela de Início. Ele também abre sempre na versão mais nova.

## Configuração (uma vez)
1. Repositório **público**.
2. Settings › Pages › Source: **GitHub Actions**.
3. Aba Actions › "Gerar APK" › Run workflow (a primeira vez). Depois, o APK está em Releases › apk-latest.
