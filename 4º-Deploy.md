## Deploy do Front end

O deploy feito com pipeline yaml, executa de forma automática os comandos **npm** de instalação de dependências, `npm install`, e de construção, `npm run build`. 

Na sequência, ele executa a action `configure-pages@v3` do GitHub, que habilita o Pages, extraindo vários metadados do site e configurando alguns geradores de site estático suportados. Depois a action `upload-pages-artifact@v1`, que prepara seus ativos estáticos para serem implantados no GitHub Pages. E por último, executa a action `deploy-pages@v1`, que implanta um artefato como um site do GitHub Pages.

### Vite + GitHub Pages

Como o Front end é um projeto **Vite**, para implementarmos um site estático utilizando **GitHub Pages**, precisamos definir a `base` correta em `vite.config.js`. Por exemplo, o repositório está em `https://github.com/<USERNAME>/<REPO>`, então definimos a base para `'/<REPO>/'`.

Nas configurações do GitHub Pages, nas definições do repositório, escolhemos a fonte de deployment como "GitHub Actions" e construímos um [fluxo de trabalho](https://github.com/GroupHextech/api5-frontend/blob/main/.github/workflows/deploy.yml) que instale as dependências e construa nosso projeto usando **npm**.