# Jogo-de-Hist-ria-
Jogo interativo 
# Explorador do Tempo — Site estático

Este repositório contém o jogo "Explorador do Tempo" em formato de site estático (um único arquivo `index.html`). O jogo roda inteiramente no navegador e salva recordes usando `localStorage`.

O que eu entreguei:
- `index.html` — jogo completo (HTML, CSS e JavaScript inline).

Como testar localmente
1. Salve o `index.html` em uma pasta.
2. Abra num servidor local (recomendado) ou diretamente no navegador.

Opções de servidor local:
- Python 3:
```bash
# na pasta onde está index.html
python -m http.server 8080
# então abra http://localhost:8080
```

- Node.js (serve):
```bash
npm install -g serve
serve .
# siga a URL mostrada
```

Publicar com GitHub Pages
1. Crie um repositório no GitHub e envie `index.html` para a branch `main` (ou `gh-pages`).
2. Vá em Settings → Pages e selecione a branch (por ex. `main`) e a pasta `/ (root)`.
3. Salve — o site ficará disponível em `https://<seu-usuario>.github.io/<seu-repositorio>/`.

Observações e próximos passos recomendados
- Você pode adicionar mais perguntas editando a constante `questionsDatabase` dentro do `index.html`.
- Para manter histórico com nomes de jogadores, adicione um prompt no final do jogo e armazene o nome junto ao recorde no `localStorage`.
- Se quiser, posso gerar uma versão com arquivos separados (CSS e JS externos), adicionar CI/CD para deploy automático no GitHub Pages ou adaptar o site para suporte multilíngue.

Divirta-se explorando o tempo!
