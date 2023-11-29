## 🚀 Deploy do Front end

```yaml
# Simple workflow for deploying static content to GitHub Pages
name: Deploy static content to Pages

on:
  # Runs on pushes targeting the default branch
  push:
    branches: ['main']

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# Sets the GITHUB_TOKEN permissions to allow deployment to GitHub Pages
permissions:
  contents: read
  pages: write
  id-token: write

# Allow one concurrent deployment
concurrency:
  group: 'pages'
  cancel-in-progress: true

jobs:
  # Single deploy job since we're just deploying
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Set up Node
        uses: actions/setup-node@v3
        with:
          node-version: 18
          cache: 'npm'
      - name: Install dependencies
        run: npm install
      - name: Build
        run: npm run build
      - name: Setup Pages
        uses: actions/configure-pages@v3
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v1
        with:
          # Upload dist repository
          path: './dist'
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v1
```

O deploy feito com pipeline yaml, quando feito um push para a branch `main`, executa de forma automática - em ambiente Linux (Ubuntu) - os comandos **npm** de instalação de dependências, `npm install`, e de construção, `npm run build`. 

Na sequência, ele executa a action `configure-pages@v3` do GitHub, que habilita o Pages, extraindo vários metadados do site e configurando alguns geradores de site estático suportados. Depois a action `upload-pages-artifact@v1`, que prepara seus ativos estáticos para serem implantados no GitHub Pages. E por último, executa a action `deploy-pages@v1`, que implanta um artefato como um site do GitHub Pages.

---

### Vite + GitHub Pages

Como o Front end é um projeto **Vite**, para implementarmos um site estático utilizando **GitHub Pages**, precisamos definir a `base` correta em `vite.config.js` (na raiz do projeto). Por exemplo, o repositório está em `https://github.com/<USERNAME>/<REPO>`, então definimos a base para `'/<REPO>/'`.

- `<USERNAME>`: GroupHextech
- `<REPO>`: api5-frontend


- Repositório: https://github.com/GroupHextech/api5-frontend 
- GitHub Page: https://grouphextech.github.io/api5-frontend/

Nas configurações do GitHub Pages, nas definições do repositório, escolhemos a fonte de deployment como "GitHub Actions" e construímos um [fluxo de trabalho](https://github.com/GroupHextech/api5-frontend/blob/main/.github/workflows/deploy.yml) que instale as dependências e construa nosso projeto usando **npm**.

## 🚀 Deploy do Back end

Main
```yaml
name: Deploy
on:
  pull_request:
    branches:
      - main
    types: [closed]
jobs:
  build:
    name: Build
    if: ${{ github.event.pull_request.merged }}
    runs-on: ubuntu-latest
    steps: 
    - name: Checkout code
      uses: actions/checkout@v2

    - name: SSH and Deploy
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.SSH_HOST }}
        username: ${{ secrets.SSH_USER }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          cd /home/opc
          sh start_app.sh 
          cd /home/opc/api5-backend/cloudKitchen
          git checkout main
          git pull origin main
          mvn clean package
          cd target
          nohup java -jar cloudKitchen-0.0.1-SNAPSHOT.jar > application.log 2>&1 &
```
O deploy feito com pipeline yaml, quando feito um push para a branch `Sprint-4`, executa de forma automática - em ambiente Linux (Ubuntu)

Sprint
```yaml
name: Deploy
on:
  pull_request:
    branches:
      - main
    types: [closed]
jobs:
  build:
    name: Build
    if: ${{ github.event.pull_request.merged }}
    runs-on: ubuntu-latest
    steps: 
    - name: Checkout code
      uses: actions/checkout@v2

    - name: SSH and Deploy
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.SSH_HOST }}
        username: ${{ secrets.SSH_USER }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          cd /home/opc
          sh start_app.sh 
          cd /home/opc/api5-backend/cloudKitchen
          git pull origin Sprint-4
          git pull origin Sprint-4
          mvn clean package
          cd target
          nohup java -jar cloudKitchen-0.0.1-SNAPSHOT.jar > application.log 2>&1 &
```
O deploy feito com pipeline yaml, quando feito um push para a branch `Sprint-4`, executa de forma automática - em ambiente Linux (Ubuntu)

Os dois deploys selecionam a branch desejada atualizam e rodam a aplicação, em seguida fazem um jar para o CI.