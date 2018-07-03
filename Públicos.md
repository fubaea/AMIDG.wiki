# Público alvo, utilizadores.

Quando pensamos em desenvolver interfaces, normalmente aplicamos estudos de usabilidade que são dirigidos a pessoas consideradas plenas em suas capacidades cognitívas, físicas e mentais. Esse é o público geral considerado no desenvolvimento de software atual.

Acontece que "geral" é normalmente associado com "maioria" quando deveria ser o termo que que "envolve a todos". Por isso, em nosso guia iremos considerar o público "universal", assim, quando nos referirmos ao "geral" estamos excluíndo uma parte que precisa de aplicações mais específicas.

Para desenvolver interfaces universais, é necessário uma atenção específica em certos pontos, dadas as necessidades de cada grupo. Vamos abordar esses pontos de acordo com os grupos.

Na imagem temos uma representação de mapa mental que trata de necessidades específicas _setorizando_ os grupos em público alvo:

![midmap](https://github.com/fubaea/AMIDG/blob/master/Working%20towards%20SMART%20Goals%20Mind%20Map%20(2).jpg)
_Imagem cedida por_ [Sarah Carolina Furucho Silva](http://buscatextual.cnpq.br/buscatextual/visualizacv.do?id=K8139506T3) 

No desenvolvimento de sistemas, para cada público há necessidade de transmitir a informação e interagir de formas específicas, contando com hardware, software e conteúdo.

Nosso foco é trabalhar interfaces homem-máquina, iremos abordar a questão do conteúdo quando for objeto da concepção de interface, porém, alguns públicos dependem muito da interface para acessar a informação, que são:

### PTGD - Transtorno Global de Desenvolvimento

### PDA - Deficiência Auditiva

No público/pessoa com deficência auditiva incluímos os surdos. Devemos considerar alguns níveis/graus de surdez, que limitam totalmente ou parcialmente a utilização de sinais sonoros. Ao desenvolver interfaces para surdos em muitas ocasiões atendemos os deficiêntes auditivos com alto grau da deficência. Mas os surdos que nascem sem audição ou que tiveram a audição limitada ainda quando bebê ou criança, muitas vezes não utilizam a língua escrita e gramática para comunicação como as pessoas que foram normalmente alfabetizadas mas perderam a audição.

A comunicação é visual e táctil, com utilização de símbolos, interpretadores de LIBRAS, alertas vibratórios, entre outros. 

Na seção de implementação PDA trazemos uma guia e melhores práticas na implementação de interfaces para esse público. É possível que uma interface universal atenda o público PDA juntamente com PTGD devido a fácil comunicação através de símbolos intuitivos para alcançar as ações.

### PDV - Deficiência Visual

No público/pessoa com deficência visual incluímos os cegos, pois muitas considerações no desenvolvimento de interfaces para cegos poderão atender deficiêntes visuais que possuem perda severa de visão. Mas não devemos confundir, isso porque existem diversos tipos de deficiência visual e níveis que vezes possibilitam a utilização da visão para interagir.

É importante entender e pensar na concepção das interfaces para o público, não como uma adaptação, mas sim uma construção de usabilidade para os cegos. Pessoas cegas podem ter perdido a visão por diversar razões ou ter nascido sem a visão, nesse caso, não adianta explicar cores e formas, mas é mais interessante utilizar outros sinais para interação, como sonoros e tácteis.

Por esse motivo essa seção possui maior complexidade de implementação ao considerar todas as possibilidades. Mas com a evolução desse campo de estudos poderemos chegar a um formato cada vez mais usual e de fácil aplicação.



### PDF - Deficiência Física

Público ou pessoa com com deficiência física muitas vezes possui impedimentos na utilização de interfaces atuais de sistemas e aplicativos. As interfaces preveem a interação táctil como gatilho de ações através de telas de toque, mouses, teclados. 

Em alguns casos há impossibilidade desse contato físico com a interface de modo tradicional, sendo necessária a adoção de componentes periféricos para auxiliar as ações. Veja na seção dispositivos alguns exemplos.

Dessa forma as interfaces para PDF devem ser simplificadas e construidas de maneira a suportar a interação com esses dispositivos ou outros programas que simuam interfaces como câmeras inteligentes ou sensores de movimento.

Na seção implementação PDV teremos algumas recomendações, casos de uso e sugestões de práticas a serem consideradas na criação de interfaces e sistemas.

### PDM - Deficiência Múltipla

Consideramos deficiência múltipla quando nosso público está incluído em mais de um dos grupos anteriores. 

A implementação de interfaces para múltiplas deficiencias é um desafio que pode ser atendido com uma interface universal.

Na seção de implemementação PDM praticamente iremos abordar o desenvolvimento de interfaces universais.