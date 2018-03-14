# Contexto da Gamificação
A Gamificação é uma estratégia de interação de pessoas que busca um maior engajamento entre os envolvidos utilizando elementos provindos de jogos eletrônicos. Empresas geralmente usam princípios de gamificação para intensificar o interesse dos consumidores e dos funcionários na sua marca e assim aumentar seu engajamento. Num projeto de software, a gamificação busca principalmente introduzir novos desenvolvedores e gerentes para um ambiente mais coeso, próximo e lúdico.

![Gamificação no mercado](https://www.overleaf.com/docs/12277222htxckwnzvqxp/atts/65580605)
Fonte: Business Insider

O gráfico acima mostra o quão a gamificação está nos tópicos mais discutidos atualmente e quanto empresas com foco em gamificação estão surgindo. Essa solução se mostrou uma boa alternativa para o projeto de desenvolvimento da Intra Laços, pois além de seguir uma tendência do mercado, cria um ambiente introdutório a novas tecnologias, metodologias e uma nova forma de trabalho para todos os integrantes, facilitando as fases iniciais do projeto.

# Introdução
Este plano de gamificação é importante para o entendimento de todo o processo utilizado. Nele contém uma explicação detalhada de todas as abordagens utilizadas e o que será tratado para desenvolvimento de uma solução que atinja os pontos relevantes para a gamificação do processo de desenvolvimento do software desejado.
Esta abordagem servirá para introduzir e aproximar os desenvolvedores e gerentes aos conceitos de SCRUM, Agile; Das boas práticas de trabalho em grupo utilizadas atualmente no mercado e das novas tecnologias necessárias para o projeto. 

Este documento traz todos os pontos para a gerência gamificada do projeto Intra Laços, abordando suas regras, objetivos e a temática abordada como ferramenta de introdução, aproximação e engajamento.

# Objetivo
O projeto de gerência gamificado busca utilizar dos conceitos abordados pelo autor Yu-Kai Chou e o software Octalysis para determinar quais drives, ou aspectos de gamificação, seriam utilizados no projeto desenvolvido. O processo gamificado tem como objetivo aumentar o engajamento, principalmente introdutório, dos alunos de MDS e EPS para realização das atividades das disciplinas estudadas. O processo de gamificação busca ainda melhorar o desempenho dos alunos nele envolvido, tornando o processo de desenvolvimento de um software mais amigável e lúdico para realização.

Ao mesmo passo, a gamificação utilizada busca ser apenas um aspecto visual para as já complexas regras e papéis do SCRUM, portanto ela ainda busca ser adaptável ao ponto que em qualquer sprint ou release a gamificação pode ser removida sem nenhum prejuizo para a equipe.

# Tema
O tema escolhido foi o de RPG Medieval, o RPG é um jogo de interpretação de papéis, onde cada jogador tem um perfil atribuído e um mestre, coordena uma aventura dando oportunidade de escolhas para que os jogadores escrevam sua própria história, de acordo com o andamento da mesma. A temática medieval para o RPG é muito clássica e a mais utilizada na maioria das sessões.

A temática do RPG, possui um paralelo interessante para com a proposta do SCRUM. Inicialmente havia sido pensado onde se cada papel do RPG tivesse um papel correspondente no RPG, porém para a proposta do nosso projeto, onde todas as pessoas trabalhassem de forma horizontal, sem a necessidade de um grupo de operacionalização muito ativo. Os papéis do SCRUM ainda existem e são presentes no projeto, porém estes não são levados em conta ativamente para a gamificação.

# Funcionamento
## Ambientação
Para prover uma melhor ambientação, alguns termos muito utilizados do SCRUM e na metodologia Ágil foram traduzidos para uma melhor familiaridade e que transformam o projeto em algo mais amigável e de fácil identificação, estes termos são:
* Sprint agora se chama Boss, que é um chefe a ser derrotado;
* Release se chama Big Boss, que é um chefe mais complexo e também deve ser derrotado;
* User Story se chama Quest, uma aventura curta à ser concluída;
* O time de desenvolvimento se chama aventureiros;
* O Scrum Master é o herói do grupo de aventureiros. A pontuação dele é baseada na pontuação média do grupo de aventureiros;
* Product Owner é o Dungeon Master, que é quem determina as quests que precisam ser realizadas;
* O Velocity são os pontos de vida do Chefe a ser derrotado;
* O Velocity alcançado representa o dano total da equipe;
* As Tasks representam o dano alcançado;
* A pontuação atribuída da User Story representa os pontos de experiência a serem conquistados;

Fora a adaptação dos termos, a aventura possui um título e um objetivo, além disso todos os canais de comunicação utilizados (Slack e Discord) possuem também uma adaptação temática para tornar a comunicação também parte da temática. Por exemplo, as reuniões diárias automatizadas através do Slack são temáticas, e o bot utilizado representa um Bardo, um personagem clássico das aventuras de RPG e o canal que relata as dailies é como uma central de contos, contados pelo bardo para todos.

## Regras
Existem dois recursos principais na gamificação, eles são pontos de experiência e peças de ouro. Ambos tem papel de recompensas ao jogador, porém possuem importâncias diferentes. Os pontos de experiências são conquistados através da conclusão de User Stories e o ouro é conquistado com a conclusão de uma Sprint.

Os pontos de experiência servem para os jogadores serem ranqueados e subirem seus níveis e consequentemente seus títulos. Já o ouro serve para os jogadores comprarem vantagens na disciplina.

## Papéis e Regras
Existem diversas raças e classes. As raças servem como a estratégia abordada do jogador durante o projeto e já as classes são os pontos fortes iniciais de cada um dos integrantes do grupo. Um ponto importante do sistema de classes é a multiclasse, onde é incentivada a realização de tarefas que não são diretamente ligadas ao ponto forte determinado depois de alguns resultados testados pela equipe de gestão.

As raças elegíveis são:
* Humano, que recebe 5% de pontos de experiência adicional e 5% de peças de ouro adicional;
* Elfo, que recebe 10% de pontos de experiência adicional;
* Anão, que recebe 10% de peças de ouro adicional;
* Orc, que recebe menos 10% de pontos de experiência e 20% de peças de ouro adicional;
* Tritão ou Sereia, que recebe 20% de pontos de experiência adicional e menos 10% de peças de ouro.

As classes possíveis são as seguintes:
* Aprendiz, que é o ponto inicial de todos os jogadores;
* Espadachim, que é um jogador cujo ponto forte é desenvolvimento frontend;
* Ladino, que é um jogador cujo ponto forte é desenvolvimento backend;
* Noviço, que é um jogador cujo ponto forte é banco de dados;
* Mago, que é um jogador cujo ponto forte é documentação de projetos;
* Arqueiro, que é um jogador cujo ponto forte é gestão de projetos;

No final de uma sprint (boss) será escolhido o companheiro honrado da sprint, que será escolhido como o jogador com a maior melhora em relação às sprints passadas. O jogador honrado será escolhido pelos demais jogadores e ganhará um bônus de 20% da EXP sprint subsequente.

Algumas regras adicionais ainda são necessárias para evitar alguns problemas durante o projeto:
* Ninguém pode comprar duas faltas na mesma sprint;
* Pontuação do Herói (Scrum Master) é igual a média da pontuação da equipe (incluindo a do mesmo);
* Nenhuma peça de ouro ou pontos de experiência podem ser transferidos;
* A escolha de raças acontece na sprint 0 e não é cambiável;
* O jogador que faltar uma release (Big Boss) perderá todo ouro acumulado;
* Ao alcançar nível 5, o jogador recebe um bônus de 100 de ouro adicional;
* O aventureiro pode ficar com ouro negativo, caso não tenha ouro para abater a falta;

As regras sobre compras de faltas e outras vantagens são explicados nos próximos pontos.

## Pontuação
### Pontos de Experiência
Existem quatro níveis e cada nível tem uma pontuação que precisa ser alcançada para evolução ao próximo nível. A pontuação de User Story será utilizada para calcular a quantidade de pontos de experiência ganhos, o cálculo é o seguinte: 

* Pontuação da US * Participação decidida na retrospectiva (0,0 e 1,0) * 10 = Valor de Pontos de Experiência

### Peças de Ouro
O ganho de ouro é simples e se baseia na importância da sprint concluída e essa importância é de acordo com a proximidade de uma sprint à uma release. A quantidade de peças de ouro é a seguinte:

1. Sprint 1 = 10g
1. Sprint 2 = 15g
1. Sprint 3 = 20g
1. Sprint 4 = 25g
1. Sprint 5 = 30g
1. Release 1 = 50g  
1. Sprint 6 = 15g
1. Sprint 7 = 20g
1. Sprint 8 = 25g
1. Sprint 9 = 30g
1. Sprint 10 = 35g
1. Sprint 11 = 20g
1. Sprint 12 = 25g
1. Sprint 13 = 30g
1. Sprint 14 = 35g
1. Sprint 15 = 40g
1. Sprint 16 = 45g
1. Release 2 = 100g

Ao fim da Release 2, existirá uma troca das peças de ouro não utilizadas serão convertidas em pontos de experiência. O cálculo é este:

* Peças de Ouro * 0.2 = Pontos de Experiência

As peças de ouro podem ser utilizadas no decorrer do projeto para comprar faltas em reuniões, como um abono. O cálculo para isso também leva em conta a importância e portanto o valor de cada sprint em peças de ouro; estes são os cálculos.

Multiplicadores:
* Daily = 1 
* Planejamento = 7
* Retrospectiva = 7
* Treinamento = 14
* Release = Todo o ouro

Existe uma penalidade para jogadores que faltarem as reuniões sem justificar ou abonar através da compra com peças de ouro. E comprar uma falta, custará ao jogador metade do valor penalizado à falta sem justificativa ou abono.

* Comprar uma falta = (Ouro da Sprint * 0,5 * multiplicador) / 2
* Falta sem justificativa = Ouro da Sprint * 0,5 * multiplicador

Finalmente ainda existe uma bonificação para quando o time conclui uma sprint antes do tempo e a mesma foi aprovada. O calculo da pontuação extra é o seguinte:

* Bônus de Ouro =  Quantidade de dias que faltam pra terminar a sprint * 0,1 * Ouro da Sprint

## Premiação
Ao final de todas as releases e a conversão de peças de ouro em pontos de experiência, e um ranking será feito com todos os jogadores. Os três primeiros jogadores serão premiados de acordo com o estabelecido abaixo:

* Primeiro lugar: Banquete Medieval, o jogador vencedor não pagará sua fração da comemoração ao final do projeto;
* Segundo lugar: Néctar dos Deuses ou Ambrosia, o jogador poderá escolher entre uma caixa de chocolates ou uma bebida alcóolica;
* Terceiro lugar: Hidromel ou Vinho Vermelho, o jogador poderá escolher entre um refrigerante ou uma outra bebida alcóolica.

A premiação não busca ser algo muito recompensante, mas que seja algo divertido e socializável.

# Resultados
## Apresentação
Para apresentação dos resultados encontrados, eles serão tematizados e apresentados nas duas releases.
