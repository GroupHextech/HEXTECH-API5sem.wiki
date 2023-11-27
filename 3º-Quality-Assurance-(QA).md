👨‍🚀 Garantia de Qualidade (_Quality Assurance_)

Nesta parte do projeto buscamos analisar possíveis vulnerabilidades, erros e regras específicas da linguagem. Seguindo a política de “Garantia de Qualidade” com rastreamento bidirecional. Os desenvolvedores devem aplicar esta regra em todos os commits feitos no projeto.

A Garantia de Qualidade, refere-se a uma função de garantir a qualidade no desenvolvimento de um produto ou serviço. Grosso modo, sua atuação envolve a verificação do cumprimento de determinados critérios e métodos ao longo dos processos operacionais.

***

* A análise é realizada usando ferramentas de análise estática de código que podem detectar possíveis vulnerabilidades de segurança, erros de sintaxe, problemas de desempenho, código mal formatado, duplicação de código e outras violações de boas práticas de codificação.

* A análise da qualidade do código é fundamental para garantir que o software desenvolvido atenda aos requisitos do cliente e esteja livre de bugs e vulnerabilidades. Tal qualidade do código afeta diretamente a qualidade do software, sendo importante que os desenvolvedores sejam capazes de escrever código limpo e bem estruturado, para garantir que o software atenda aos padrões de qualidade e segurança.

* Além disso, a análise da qualidade do código é uma parte crítica do processo de desenvolvimento de software, permitindo que os desenvolvedores identifiquem problemas antecipadamente, economizando tempo e dinheiro no longo prazo. Por estas razões, a análise da qualidade do código-fonte é uma prática importante e indispensável no desenvolvimento de software moderno.

***

### SonarCloud

Para realizar o QA, utilizamos a ferramenta SonarCloud, que é um serviço em nuvem, que funciona por meio de uma conexão com o serviço de repositório de código baseado em nuvem que o desenvolvedor já utiliza, no qual utilizamos o github.

* Ao se registrar no SonarCloud pela primeira vez, você precisa escolher a qual provedor de repositório deseja se conectar. Depois, basta entrar na plataforma com suas credenciais já cadastradas neste serviço para que sua conta SonarCloud seja criada e vinculada à conta no provedor do repositório.

* Depois de concluído, você pode importar organizações de sua conta de serviço de repositório para sua conta SonarCloud e, em seguida, importar repositórios dessas organizações. Cada organização importada torna-se uma organização SonarCloud e cada repositório importado torna-se um projeto SonarCloud.

***

### Funcionalidades do SonarCloud

SonarCloud é capaz de identificar problemas e pontos de acesso de segurança em seu código. Eles são projetados para minimizar o número de falsos positivos, portanto, se o SonarCloud identificar um problema, certamente é algo que deve ser corrigido.

Os problemas são agrupados em três tipos no SonarCloud:

* Código: são características do código que, embora não impeçam o bom funcionamento do programa, podem indicar problemas mais profundos, que afetam negativamente a manutenibilidade do código.

* Bugs: Erros no código que podem impedir que o programa funcione conforme o esperado. Eles afetam a confiabilidade do código.

* Vulnerabilidades: são problemas no código que podem ser explorados por pessoas mal-intencionadas para comprometer a segurança da aplicação.

Esta ferramenta foi projetada para ser integrada ao processo de desenvolvimento de software. Para intervir e evitar que problemas cheguem à produção, funciona em três locais distintos: o editor, o pull request e a base de código. Após a conclusão, os resultados da verificação são enviados automaticamente, onde são processados ​​e disponibilizados no dashboard. Lá o usuário encontrará todos os resultados dos códigos analisados ​​em seus repositórios. Você pode até classificar e filtrar os resultados de acordo com uma ampla variedade de critérios para obter uma imagem clara do estado do seu código.

