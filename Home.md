#1 Introdução
Esse documento descreve o processo adotado pela X-Soft em seus projetos. É importante salientar que o processo tem por objetivo implantar uma metodogia que mescla o XP e Scrum.

#2 Ciclo de vida
Na figura abaixo está definido o ciclo de vida do processo adotado nesse projeto.
![Ciclo do Processo (https://ymaqyg.dm2301.livefilestore.com/y3mE9KHWBhOqKrnIgqHgLoI0GyEJEhg3awXhtfIptXq5ObxCHdWt155yaUrOfu-CBhaLU0LIdT6lALCc4WxHQNo-GlC-AAqjwDU8gNIzuMYRL6ku62bRTLxguW3ka6HZO2BHngb3ZojJ2co1UI8QZLsQchU1QavuC9GqYBsHzaYtME?width=1430&height=393&cropmode=none).


#3 Plano de Recursos Humanos

## 3.1 Descrição dos recursos humanos
Um dos propósitos deste processo é criar uma equipe sem papeis definidos, de forma que se auto-organize de acordo com a metodologia XP. Por isso, este plano não contém papéis e suas respectivas atividades. Porém, para ser colaborador nessa equipe, o membro deve estar cursando Engenharia de Software, e ter experiência com a linguagem adotada no projeto.

#4 Requisitos

##4.1 Elicitação
A Elicitação de requisitos varia de projeto para projeto e, portanto, o modo de elicitar requisitos deve ser definido no Plano do Projeto.

##4.2 Análise e Armazenamento
Os requisitos devem ser escritos na forma de histórias de usuário e armazenadas no Project Backlog de acordo com o modelo de processo adotado.

##4.3 Mudança
Essa seção especifica todas as etapas do processo de mudanças nos requisitos (solicitação, aprovação, homologação, etc.). As mudanças devem seguir o seguinte ciclo:

###4.3.1 Ciclo de mudança
* A mudança deve ser documentada em uma lista especifica e com este único propósito.
* A mudança é analisada pela equipe através da analise de impacto, complexidade da tarefa e vantagens e desvantagens de implantá-la.
* A decisão é comunicada aos membros do time pelo Gerente de Projeto. A comunicação deve ser realizada com muita cautela sempre justificando os pontos considerados na tomada da decisão. 
* As alterações necessárias caso a mudança seja aprovada serão alocadas nos próximos Sprints de acordo com o nível de prioridade. Caso a mudança surta efeito em funcionalidades já implementadas, a prioridade é máxima.

#5 Cronograma

##5.1 Definição
O cronograma é definido no início do projeto, logo após a identificação das histórias de usuário. A duração do projeto é mensurada baseando-se nos dados históricos coletados em outros projetos e na complexidade das tarefas. Caso não existam dados históricos cada tarefa deve ser estimada em 4 horas.

##5.2 Monitoramento
O cronograma deve ser monitorado e atualizado com o decorrer do projeto, podendo sofrer alterações. Sendo refinado no Sprint Planning.

##5.3 Marcos
No Plano do projeto deve constar a definição de marcos do projeto, definindo o que gera um marco, esses marcos devem ser registrados no cronograma em uma data específica e devem ser revisados e atualizados durante todo o ciclo de vida do software.

#6 Orçamento
O orçamento deve ser estimado e documentado no plano de projeto, devendo ser monitorado e atualizado com o tempo. A estimativa é feita com base no total de horas estimadas no cronograma inicial mais 20% e levando em consideração o custo por hora de trabalho da equipe.  
Em casos específicos o método de estimativa do orçamento deve ser definido no plano do projeto.

#7 Gerência de Configuração
Deve ser definido um Plano de Gerência de Configuração para o projeto, onde o processo da gerência de configuração deve ser descrita assim como seus padrões e uma forma de auditoria afim de garantir a integridade dos artefatos de Gerência de Configuração e o cumprimento dos padrões estabelecidos.

#8 Desenvolvimento
Deve ser definido um plano de desenvolvimento para o projeto, onde será definido o que deve ser implementado em cada Sprint através das tarefas da Sprint e o Sprint Backlog.

#9 Plano de Testes
Os testes seguirão a metodologia  de Test Driven Development, ou seja, antes de cada implementação de alguma funcionalidade, deve ser construído um teste, que confirmará se a funcionalidade funciona corretamente.  
Cada teste deve ser implementado, seguindo as instruções da tarefa designada.  

##9.1 Periodicidade dos testes
Os testes serão executados a cada commit, e pull request, em um servidor próprio para testes, garantindo que o sistema tenha estabilidade e que as mundanças implementadas não degradem o funcionamento do software

#10 Comunicação

Todas as reuniões devem priorizar que a comunicação seja a mais efetiva possível, para isso, as reuniões presenciais devem ser priorizadas. As reuniões ocorrem obrigatoriamente em todas as Sprint Planning e Sprint Review. Reuniões durante outras etapas do processo podem ser requeridas por qualquer membro do grupo.  

#11 Medição e Qualidade
Essa sessão define o Plano de Qualidade para o projeto, identificando como a qualidade da aplicação, dos artefatos e dos processos envolvidos no progresso da solução será garantida.

##11.1 Atividades e Cronograma Macro
* Ao final de cada Sprint, deve-se abstrair os dados fornecidos pelas ferramentas de testes e de revisão de código.
* O conjunto de dados deve ser analisado, considerando número de erros e módulos mais defeituosos.
* A avaliação da coleção de dados deve ser armazenada e comparada com as anteriores para prospectar melhorias e prazos.
