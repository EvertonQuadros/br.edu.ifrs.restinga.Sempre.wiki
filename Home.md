![Title Image](https://github.com/EvertonQuadros/SEMPrE/blob/master/Proj_images/logo%20red.png)

***

## ***Visão Geral:***

**O projeto Sempre é um projeto para trabalho de conclusão que traz um ambiente experiencial (através da imersão e experimentação), permitindo que seja possível mapear as proficiências, competências ou capacidades em empreendedorismo do usuário. Com foco de aplicação dentro do ambiente acadêmico, os principais utilizadores deste simulador são os estudantes e professores. O simulador em si é um jogo que tem como base a interação através da imersão, e dentro deste ambiente situações (eventos) são geradas de forma aleatória, permitindo que delas seja possível avaliar as ações e construir padrão comportamental (perfil) do usuário, permitindo assim a criação e a validação de um mapeamento que consiste em um conjunto de proficiências empreendedoras, e tudo isso em tempo real. Por fim, o simulador introduz elementos aleatórios a experiência do usuário para evitar a previsibilidade e desta forma trazer resultados fidedignos e espontâneos.**

**Na segunda parte do projeto Sempre, e uma vez feito o mapeamento (Coleta) e a análise, os dados serão enviados para um banco de dados em servidor externo. Este armazenamento será realizado através de uma comunicação REST entre o cliente e servidor, permitindo futuras consultas aos resultados obtidos de diversas amostras, e viabilizando uma rápida e automática tabulação dos dados mesmo em grandes quantidades. Individualmente o envio dos dados será realizado a partir de um arquivo contendo todos os dados pertinentes ao mapeamento previamente realizado, e é formatado para evitar a alteração manual pelo usuário, ao mesmo tempo que oferece mecanismos para envio posterior, mesmo em caso de erro inicial (queda de internet, impossibilidade de conexão com o servidor...).**

**O projeto busca torna-se legado para a instituição no ensino do empreendedorismo, uma vez, além de facilitar o alcance das práticas empreendedoras, o sistema é desenvolvido para facilitar a modificação e atualização do sistema. Desta forma, futuramente o simulador poderá receber adições que contribuição com um escopo maior de estudantes, dentro das suas características particulares e gerais.**

***

## ***Informações do Projeto:*** 

**`Projeto para Conclusão de Curso Superior em Análise e Desenvolvimento de Sistemas`**

**Instituição:**

[`Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Sul, Campus Restinga`](https://ifrs.edu.br/restinga/)

**Nome do Projeto:**

**`SEMPRE: Simulador Experiencial para Mapeamento das Proficiências Empreendedoras`**

### ***Equipe do projeto:***

**Estudante:[`Éverton Quadros do Couto`](http://lattes.cnpq.br/9114569157431914)**

**Orientador(a):[`Eliana Beatriz Pereira`](http://lattes.cnpq.br/9547879715158363)**

**Coorientador(a):[`Shana Sabbado Flores`](http://lattes.cnpq.br/4390859529892584)**


### ***Repositório Central:***

[**`br.edu.ifrs.restinga.Sempre`**](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Sempre/wiki/)

### ***Proposta:***
**A educação empreendedora vem ganhando cada vez mais importância para as instituições de ensino, para aproximar os estudantes do mercado de trabalho, para tal, surgem as metodologias experienciais, que fomentam o empreendedorismo através do `“aprender fazendo”`. Entretanto, um dos desafios da implementação das metodologias experienciais, é a necessidade de se mapear o perfil empreendedor, de forma, a conduzir uma ação orientada as proficiências individuais de cada estudante. As ferramentas utilizadas normalmente para este propósito são os questionários estáticos e lineares, que não oferecem uma precisão quando preenchidos por mais de uma vez, e muitas vezes são longos e cansativos, e outro problema é que muitas vezes as perguntas condicionam as respostas ou não abordam todas as possibilidades. A análise dos dados após o preenchimento dos formulários através de planilhas também é cansativo e sujeitos a erros humanos, prejudicando a precisão dos resultados obtidos. A proposta do `SEMPrE` é atuar de maneira auxiliar no mapeamento do perfil empreendedor individual, favorecendo de forma dinâmica e facilitada a coleta dos dados, e rápida e precisa a análise das informações. O simulador deve coletar informações em tempo real sobre as decisões realizadas no ambiente virtual, e, assim que a simulação for concluída, o sistema precisa gerar um relatório mostrando uma visão geral do perfil empreendedor para o usuário e detalhado para o banco de dados. A ideia é que o sistema gere eventos aleatórios durante a simulação, e que as decisões tenham pesos de acordo com o evento, tempo de reação, cenário atual e possivelmente outras variáveis. O sistema deverá monitorar padrões, para que seja possível realizar uma validação das decisões do usuário e gerar um mapa de variação das competências ao longo do tempo. O simulador será implementado em plataforma `desktop` e deve utilizar uma comunicação `REST` com um servidor externo para publicação do mapeamento do perfil e posterior interpretação dos dados, esta função será realizada utilizando técnicas de segurança como `Token de autenticação` e `Hash` para validação das informações enviadas em um arquivo mapa em `JSON`. O simulador será desenvolvido na linguagem `Java`, e possivelmente utilizar-se-ão outras tecnologias para ampliar a qualidade do projeto.**

**`Palavras-chave (mínimo 3):`** 

`jogo`, `simulador`, `desenvolvimento de sistemas`, `engenharia de software`, `programação`, `inteligência artificial`

### ***Tecnologias:***
* [**`Java`**](https://www.programiz.com/java-programming),
* [**`C++`**](https://www.programiz.com/cpp-programming),
* [**`Netbeans IDE 8.2+`**](https://netbeans.org/)
* [**`MAVEN`**](http://maven.apache.org)
* [**`Gradle`**](https://gradle.org/)
* [**`REST Web Services`**](https://www.codecademy.com/articles/what-is-rest), 
* [**`Inteligência Artificial`**](https://www.sas.com/en_us/insights/analytics/what-is-artificial-intelligence.html), 
* [**`H2 Database`**](http://www.h2database.com/html/main.html),
* [**`Fast JSON`**](https://jsoniter.com/),
* [**`Pixel Art`**](https://pt.wikipedia.org/wiki/Pixel_art)
* [**`LibGDX`**](https://libgdx.badlogicgames.com/)


![JAVA](https://raw.githubusercontent.com/EvertonQuadros/br.edu.ifrs.restinga.Sempre/master/Proj_images/pemrograman%20java.png)
![NetBeans IDE](https://raw.githubusercontent.com/EvertonQuadros/br.edu.ifrs.restinga.Sempre/master/Proj_images/netbeans.jpg)
![LibGDX](https://raw.githubusercontent.com/EvertonQuadros/br.edu.ifrs.restinga.Sempre/master/Proj_images/gdx.png)

***



[**`Wiki MarkDown Help`**](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)