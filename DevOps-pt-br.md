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