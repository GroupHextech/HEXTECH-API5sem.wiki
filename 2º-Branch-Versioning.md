# 🚦Branch Versioning

Supervisionar o controle de versões de branch é uma prática vital para a criação de software em ambientes colaborativos, e o GitHub é uma plataforma de hospedagem de código-fonte que dispõe de recursos para gerir esse procedimento. O GitHub possibilita a criação de novas branch a partir da branch principal, permitindo a realização de modificações e, posteriormente, a integração dessas alterações de volta a branch principal quando estiverem concluídas.

### Fluxo do GitHub

Este é um fluxo baseado no GitHub Flow e é um fluxo prático e ágil utilizado em pequenas equipes para organizar a ramificação de suas branchs. Este fluxo pode ser utilizado em qualquer projeto de software que queira estar alinhado com DevOps e CI/CD.

O fluxo funciona com dois tipos de branchs: as branchs principal/mestre e as branchs de tarefas.
* Principal/Mestre
* Nome da tarefa

![](https://cdn.discordapp.com/attachments/337358704997564428/1153369685048442920/image.png)

As tarefas são criadas a partir do branch principal, assim que o trabalho é finalizado é feito um pull request para mesclar com o principal, esse pull request é revisado para ações do github e de outra pessoa da equipe, se estiver tudo ok o merge é feito e a tarefa filial é excluída.