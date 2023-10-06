Fluxo do GitHub
Este é um fluxo baseado no GitHub Flow, um fluxo prático e ágil usado em equipes pequenas para organizar a ramificação de seus projetos. Esse fluxo pode ser utilizado em qualquer projeto de software que deseje estar alinhado com as práticas de DevOps e CI/CD.

O fluxo trabalha com dois tipos de branches: a branch principal (main/master) e as branches de tarefas.

* Branch Principal (Main/Master)
* Nome da Tarefa

![](https://cdn.discordapp.com/attachments/337358704997564428/1153369685048442920/image.png)

As branches de tarefas são criadas a partir da branch principal. Uma vez que o trabalho esteja concluído, é criada uma solicitação de pull request para mesclar com a branch principal. Essa solicitação de pull request é revisada por meio das ações do GitHub e por outra pessoa na equipe. Se tudo estiver correto, a mesclagem é realizada e a branch da tarefa é excluída.

Rastreamento de Problemas
O Zube.io é uma ferramenta que pode ser usada para ajudar em seus projetos Scrum com cartões Kanban, rastreamento de problemas e análises. Para usá-lo em seus projetos, siga estas etapas simples:

* Crie um projeto no GitHub e outro no Zube, depois, nas configurações do seu projeto no Zube, você poderá vinculá-los.
* Depois de planejar suas tarefas, crie um sprint na guia de sprints e dê a ele um nome.
* Faça o mesmo para suas epopeias (épicos) na guia de épicos.
* Crie cartões com nomes correspondentes às tarefas e preencha o cartão com todas as informações sobre essa tarefa.
* Quando tudo isso estiver feito, sempre que você atribuir um Sprint a um dos seus cartões, um problema (issue) deve ser criado no seu repositório Git.

## Deploy do Front end

O deploy feito com pipeline yaml, executa de forma automática os comandos **npm** de instalação de dependências, `npm install`, e de construção, `npm run build`. 

Na sequência, ele executa a action `configure-pages@v3` do GitHub, que habilita o Pages, extraindo vários metadados do site e configurando alguns geradores de site estático suportados. Depois a action `upload-pages-artifact@v1`, que prepara seus ativos estáticos para serem implantados no GitHub Pages. E por último, executa a action `deploy-pages@v1`, que implanta um artefato como um site do GitHub Pages.

### Vite + GitHub Pages

Como o Front end é um projeto **Vite**, para implementarmos um site estático utilizando **GitHub Pages**, precisamos definir a `base` correta em `vite.config.js`. Por exemplo, o repositório está em `https://github.com/<USERNAME>/<REPO>`, então definimos a base para `'/<REPO>/'`.

Nas configurações do GitHub Pages, nas definições do repositório, escolhemos a fonte de deployment como "GitHub Actions" e construímos um [fluxo de trabalho](https://github.com/GroupHextech/api5-frontend/blob/main/.github/workflows/deploy.yml) que instale as dependências e construa nosso projeto usando **npm**.
