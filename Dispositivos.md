# Dispositivos Devices/Hardware

Existem diversos dispositivos (aparatos tecnológicos) que podem auxiliar pessoas com deficiência física, intelectual, visual ou cegueira, deficiência auditiva ou surdez, além de múltiplas deficiências e surdocegueira, a interagir com os meios digitais e o ambiente que nos envolve. Nesta seção trazemos alguns dos principais dispositivos disponíveis no mercado.

Sabendo da existência destes, podemos desenvolver interfaces por meio de software, seja web, mobile ou computador pessoal que estejam integradas ou preparadas para receber essa interação.

Com a evolução da eletrônica, micro-eletrônica, robótica, mecatrônica e sistemas digitais, vemos aumentar cada vez mais as possibilidades de se desenvolver equipamentos acessíveis, com possibilidade até mesmo de serem incorporados aos seres humanos aumentando sua capacidade motora e cognitiva, substituindo, ou a ponto de aprimorar nossas funções. Mas ainda há um longo caminho a se percorrer nesse sentido, não só em termos tecnológicos, mas a sociedade precisa pensar de forma inclusiva e desenvolver interfaces que propiciem essa inclusão desde sua concepção inicial.

Temos no mercado empresas como Raspberry Pi, Arduino, CubieTech, que são as principais fornecedoras de placas de micro-computadores para desenvolvimento de hardware e software e são amplamente utilizadas na criação de robôs, dispositivos periféricos, automação comercial e residencial, entre outras aplicações. Muitos dispositivos de acessibilidade de baixo custo são e podem ser desenvolvidos utilizando essa capacidade computacional.

[https://www.raspberrypi.org/](https://www.raspberrypi.org/)

[https://arduino.cc](https://arduino.cc)

[http://www.cubietech.com/](http://www.cubietech.com/)

Outro impulso para o desenvolvimento de protótipos e hardware para acessibilidade é a popularização e facilidade de aquisição de impressoras 3D. Essas impressoras facilitam muito a criação de protótipos, utilizando conhecimentos em física, biologia, mecânica, eletrônica e desenvolvimento de software em conjunto, temos ampliado muito as possibilidades. Atualmente existem diversos projetos que utilizam essa soma para produzir hardware com maior capacidade e menor curso.

Mais sobre impressoras 3d:

[https://pt.wikipedia.org/wiki/Impressão_3D](https://pt.wikipedia.org/wiki/Impressão_3D)

O desenvolvimento de sistemas e interfaces exigem interação com alguns desses dispositivos se o objetivo é criar uma interface acessível inclusiva.

Vamos conhecer alguns dispositivos que possibilitam a interação de pessoas com meios digitais.

## Dispositivos ##

Alguns dispositivos encontrados no mercado podem ser utilizados para o acesso universal, público geral com ou sem necessidades especiais. São dispositivos que incrementam a usabilidade das interfaces e facilitam a interação homem-máquina.

Alguns são mais específicos para certos públicos, como vamos abordar a seguir.


### Em Smartphones ###

Os smartphones atualmente possuem uma série de sensores integrados (bússola, GPS, NFC, giroscópio, altímetro, entre outros) que podem ser utilizados na criação de interfaces acessíveis. Também podem ser considerados propriamente como dispositivos de acessibilidade já que por meio de softwares e sensores proporcionam essa interação.

* NFC

Utilizando da tecnologia NFC (Near Field Communication) e uso de Tags é possível criar experiências interativas e facilitar o acesso a determinadas informações, além de automatizar tarefas.

Uso de Tags:

  NFC tags é uma tecnologia sem fio que permite a transferência de 
dados entre dois aparelhos compatíveis com a mesma. Uma NFC tag consiste 
em três componentes básicos: NFC chip, uma antena e algo que mantenha os dois juntos, por exemplo um adesivo.
NFC stickers (adesivos) possuem um microchip com uma pequena quantidade
de memória e a tecnologia necessária para permitir que se comunique.
Sua antena é como uma bobina que, no caso dos adesivos, não deverá ter
mais que uma fração de milímetros de espessura, desta forma cabem
facilmente em um fino pedaço de papel. Esta tecnologia não se limita
apenas ao uso de adesivos, outros objetos como pulseiras, chaveiros
ou até mesmos rótulos podem ser referidos como produos NFC.
 
 Existe uma grande variedade de tipos de dados que podem ser armazenados
em uma NFC tag (URLs, números de telefone, numeros de ID, etc). Os
dados são geralmente armazenados no formato NDEF (NFC data exchange
format). Esta padronização do formato permite que praticamente qualquer
dispositivo com NFC ativo poderá ler e interpretar os dados e o seu tipo.
  
Sua capacidade de armazenamento varia dependendo do tipo de NFC utilizado,
um chip NFC padrão pode armazenar de 48 bytes a 2 kilobytes, e pode transmitir
informações numa velocidade de 106 kbits/s. Entretanto isso
é tudo que se precisa, por exemplo você não precisará armazenar um site completo no chip,
apenas uma URL que irá redirecionar o usuário para um site completo hospedado na web ou um número
identificador que buscará mais informações sobre o objeto identificado na nuvem.
 
 As NFCs tags podem ser lidas e codificadas de praticamente qualquer dispositivo
Android e por dispositivos IOS 11 via app. Seu alcance
como o próprio nome sugere é bem curto, geralmente variando entre 8-10cm. As tags
podem ser bloqueadas para que os dados escritos não possam ser alterados, geralmente 
uma vez que são bloqueadas elas não podem ser desbloqueadas, porém é importante ressaltar
que os processos de codificação e bloqueio são duas ações diferentes e as tags podem ser
recodificadas inúmeras vezes até que sejam bloqueadas.

#### Sensores de orientação (altímetro, GPS, giroscópio, acelerômetro)

1. ##### Acelerômetros: 
são pequenos dispositivos eletromagnéticos usados para medir forças de aceleração em três eixos diferentes, estes calculam desde forças estáticas, como a gravidade, até movimentos casuais e vibrações. Com os resultados obtidos o sensor pode oferecer informações para variados tipos de apps que podem utilizá-las em diferentes tarefas, desde aplicativos que calculam onde o celular está apontando por meio da força gravitacional em seus eixos para que possam exibir as constelações corretas, até mesmo mêmbros artificiais mecânicos, onde muitos de seus dispositivos utilizam do cálculo força de aceleração aplicada no sensor para ajudar na movimentação.
	
O sensor possue diversos componentes e podem ser comprados separadamente, porém a maioria dos dispositivos já os possuem integrados e podem ser acessados por meio do software ou sistema operacional utilizado.

A maioria dos acelerômetros possuem dois eixos para determinar a maior parte dos movimentos bi-dimensionais e outro para movimentos tridimensionais.

![](https://docs-assets.developer.apple.com/published/59c1c577a1/device_axes_449ad38a-bd16-4f1b-bf08-975ec8c66fbc.jpg
)
###### Referências:
[https://www.livescience.com](https://www.livescience.com/40102-accelerometers.html)

[http://www.rotoview.com](http://www.rotoview.com/accelerometer.htm)

2. ##### Giroscópio:

Os giroscópios são dispositivos usados principalmente para navegação e medição da velocidade angular. Assim como os acelerômetros, os giroscópios podem possuir até 3 eixos e se combinados, os dois sensores juntos, oferecem um sistema de rastreamento de 6 DoF (Degree-of-Freedom).

Os sensores de giroscópio e acelerômetros são os mais comuns entre os smartphones e podem ser confundidos, porém apesar de os dois levarem em conta a gravidade o acelerômetro é capaz apenas de calcular a orientação de um dispositivo parado, caso ele esteja em queda livre a sua aceleração será zero, já o giroscópio mede a taxa de rotação em torno de um determinado eixo, deste modo o resultado será diferente de zero.

Dentro dos smartphones os giroscópios não possuem rodas e alavancas como os tradicionais, estes são chamados MEMS (Micro-Eletro-Mechanical Systems) que possuem o mesmo conceito, porém em uma versão menor para caber nos dispositivos.

![](https://i.ytimg.com/vi/NtMTQTzm5SY/hqdefault.jpg)

##### Referências

[http://www.differencebetween.info](http://www.differencebetween.info/difference-between-gyroscope-and-accelerometer)

[http://www.differencebetween.net](http://www.differencebetween.net/technology/difference-between-gyroscope-and-accelerometer/)

[http://sensorwiki.org](http://sensorwiki.org/doku.php/sensors/gyroscope)

3. ##### Magnetrômetro: 

Um dos três principais recursos responsáveis por descobrir onde o dispositivo se encontra fisicamente é o magnetrômetro. Este mede campos magnéticos e pode nos dizer em que direção o norte fica variando a saída de voltagem para o telefone.
 Entretanto o sensor não funciona sozinho para seu propósito primário, que é o interior de aplicativos de mapeamento - ele opera em conjunto com os dados provenientes do acelerômetro do telefone e da unicade de GPS para descobrir o paradeiro do mundo e de que maneira você está. reapontando (muito útil para essas rotas de navegação detalhadas).

4. ##### GPS:

Unidades de GPS dentro dos dispositivos recebe um ping de um satélite do espaço para descobrir em que parte do planeta você está. Este não utiliza os dados do seu telefone, por isso você ainda consegue ver a sua localização mesmo quando o smartphone está sem sinal, mesmo que a resolução do mapa seja bem baixa. O sensor de GPS se conecta com múltiplos satélites para calcular onde você está baseado nos ângulos de intersecção. Se nenhum satélite for encontrado, pode ser por conta de locais fechadoos ou a camada de nuvens pode estar muito pesada.
Analisar:

[Activity Recognition with Smartphone Sensors](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6838194)

[Sensor-Based Assistive Devices for Visually-Impaired People](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5375851/)

[Apps and Devices](http://disabilityhorizons.com/2018/01/top-assistive-technology-and-apps-for-people-with-sight-loss/)

Com a utilização de hardware para orientação espacial....::pesquisando

### Deficiência visual/cegueira ###

Existe uma grande demanda por uma maneira de pessoas com deficiências visuais receberem informações a qualquer momento e em qualquer lugar, neste tópico veremos algumas tecnologias que tem como objetivo tornar isto possível.

Braille é um sistema de linguagem utilizada por pessoas com deficiência visual, consiste em 64 símbolos, que são resultados da combinação de 6 pontos em relevo que são colocados em duas colunas de três pontos cada. Existem dispositivos de conversão integrados a aplicativos que possibilitam aos cegos e deficiêntes fazer uso da linguagem.

[https://pt.wikipedia.org](https://pt.wikipedia.org/wiki/Braille)       

**Display Braille Atualizável**

São dispositivos que utilizam pinos controlados eletronicamente para gerar braille apartir das informações exibidas em telas de computadores, smartphones ou pen drives, deste modo os usuários tem acesso a versões escritas em braille de seus livros eletrônicos ou mensagens de texto. Os pinos mudam constantemente conforme o cursor controlado pelo usuário ( seja utilizando mouse, teclas de comando, etc.) se movimenta pela tela. O display braille possui mais vantagens do que um leitor sintético, pois permite ao usuário contato direto com as informações lidas, seu formato, espaçamento, ortografia e é silencioso.

O preço dos displays de braille variam de $1,300 - $15,000 dependendo da quantidade de caracteres apresentados por vez. Porém em 2011, Kavin Caray desenvolveu um display simplificado, produzido pela Orbit Research. Este veio com a promessa de reduzir o custo dos displays em ate 90%, o novo dispositivo utiliza um teclado comum para entrada de texto e navegação e os usuários com smartphones podem conctectar-se via bluetooth (artigo completo: [perkins.org](http://www.perkins.org/stories/a-low-cost-revolution-in-refreshable-braille)).
	
Esta Tecnologia também está disponível em formatos de relógios, neste o display onde são geradas as palavras em braille é menor, porém mais prático e cômodo, uma vez que o display se encontra no pulso do usuário e pode ser usado a qualquer momento (artigo completo: [researchgate.net](https://www.researchgate.net/publication/280344624_A_Wristwatch-Shaped_Wireless_Refreshable_Braille_Display_Which_Realizes_Augmented_Mobile_Access_for_Blind_Persons?_sg=hTEACk0J4RQMvaHN8HYWBPMo07jx90Wy-1JWODdltaOTx5oTZBHM76L7C9AJ16mkYooSYy11Mg)).

[http://www.perkinselearning.org](http://www.perkinselearning.org/technology/curriculum/refreshable-braille-display-ipad-ios-8)   
                                                                                                   
[http://www.afb.org](http://www.afb.org/prodBrowseCatResults.aspx?CatID=43)

**Impressora Braille**

 A impressora Braille imprime os pontos em relevo em uma folha mais consistente que a que utilizamos para uma impressão normal. São muito menos acessíveis por seu alto preço no mercado. Geralmente são conectadas aos computadores por porta de impressão, usb, serial. Possuem drivers espessíficos para sistemas operacionais, para desenvolver aplicações que utilizem e controlem esses dispositivos diretamente é necessário entrar em contato com fabricantes em busca de manuais de integração e materiais.

![Impressora](https://www.tecnovisao.net/tecnovisao/public/ecommerce/produtos/_20140303171332.jpg)
                                                                                              
[Impressora Braille Index - Tecnovisão](https://www.tecnovisao.net/tecnovisao/produtos/detalhes/cod/15)

**Scanner de Texto**

Esse dispositivo escaneia o documento posicionado em sua lente e então consegue separar o texto da imagem, por meio de softwares de reconhecimento ótico de caracteres (O.C.R), criando um arquivo onde um leitor de tela consegue ler em voz alta o texto. Por meio dessa tecnologia as pessoas com deficiência visual podem escolher livros e digitalizá-los de forma autônoma, obtendo informação da fonte original.

![Scanner](https://www.tecnovisao.net/tecnovisao/public/ecommerce/produtos/_20180327151528.jpg)

[Scanner de Texto Eary Reader - Tecnovisão](https://www.tecnovisao.net/tecnovisao/produtos/detalhes/cod/83)

Outra forma mais simples de conseguir esse resultado é por meio de aplicativos de smartfone que escaneiam o texto por meio da câmera, mas a eficiência de tais aplicativos não é tão alta quando de um scanner de texto.

[http://jogandoascegas.com.br](http://jogandoascegas.com.br/slep-aplicativo-transforma-seu-celular-em-um-scanner-e-le-textos-impressos/)
                                                                                          
[http://www.livroacessivel.org](http://www.livroacessivel.org/blog/scanner-a-salvacao-da-leitura-das-pessoas-com-deficiencia-visual/)

Alguns equipamentos possuem independência de operação outros dependem de conexão com um PC. Através de conexões USB, Serial, ou proprietárias é possível em alguns casos interceptar os dados e utilizar esses dispositivos em conjunto com o desenvolvimento de aplicativos.


### Foco em deficiêntes auditivos, Surdos ###

**Alertas Visuais**

Existem diversos gadgets que conectados a portas de áudio, usb, ou conexões proprietárias que exibem notificações visuais ou vibratórias para surdos e deficientes auditivos. Também podem ser utilizados pelo público geral.
A questão é que para desenvolver interfaces acessíveis temos que explorar esses recursos de alerta utilizando portas de comunicação disponíveis.

**Amplificadores**

Outro hardware que pode ser utilizado por deficientes auditivos (parciais) são os amplificadores de áudio, mas esses não necessitam nenhuma interação ou providência em software ou interface para operar.

**Conversores**

Conversores de áudio em libras ou texto são periféricos muito utilizados para proporcionar a comunicação entre pessoas por telefone por exemplo, ou traduzir o que se passa em um ambiente. Porém essa funcionalidade se aplica mais a software do que hardware, sendo o hardware utilizado um computador ou smartphone carregado de um sistema específico para esse fim. 
A inteligência artificial, o aprendizado de máquina está evoluindo e permite fazer essa tradução de áudio para vídeo ou texto com maior precisão.

### Foco em deficiêntes físicos ou mobilidade reduzida ###

Temos alguns dispositivos voltados para esse público, que possibilitam ou facilitam o acesso a computadores através de interfaces própriamente desenvolvidas.

É importante conhecer esses dispositivos para que no desenvolvimento de software e aplicativos, seja para público geral ou específico, possamos considerar a operabilidade utilizando esses periféricos. Dessa forma podemos criar interfaces de software adequadas, ou desenvolver Drivers e sistemas inclusivos. Devemos considerar a dificuldade da operação desses dispositivos e facilitar o máximo o acesso a ações e informações do sistema, bem como o tempo necessário para que essas ações sejam acessadas.

_Equipamentos de entrada e saída (síntese de voz, Braille), auxílios alternativos de acesso (ponteiras de cabeça, de luz), teclados modificados ou alternativos, acionadores, softwares especiais (de reconhecimento de voz, etc.), que permitem as pessoas com deficiência a usarem o computador._  [www.assistiva.com.br](http://www.assistiva.com.br/tassistiva.html)

**Microlight Switch (Acionador)**

Acionadores sensíveis. Tem como objetivo substituir o clique do mouse através do sistema de varredura, se destina a pessoas com comprometimento físico, mas precisa de outra pessoa para configurar pois não faz movimento, apenas clique.

![Microlight Switch](https://cdn.shopify.com/s/files/1/0238/0391/products/buddy-button_600x600.jpg?v=1493998262)

[Produto da Tecla](https://gettecla.com/collections/switches)

**Touchscreen - Tela sensível ao toque**

As telas sensíveis se popularizaram com o advento dos smartphones, tablet, quioques, entre outros. A utilização desse dispositivo permite extrema flexibilidade na criação de interfaces, cabe ao software capturar os toques e implementar as ações dado movimento realizado. Existem equipamentos multi-toques (possibilita captura de multiplos toques e posições simultaneamente) e mono toque (apenas um por vez).

**Acionadores Pedal - Foot Switch**

Aciondores pedal ou Foot Switches são muito utilizados por portadores de deficiência física, pessoas com restrições de mobilidade nos membros superiores. São interfaces que podem ser conectadas a outros dispositivos, computadores, smartphones para executar ações utilizando os membros inferiores. Encontramos diversos tipos com 2,3 ou múltiplos acionadores(botões), coloridos, com design maior ou menor. A exemplo:

![Foot Switch](http://www.fentek-ind.com/images/afp30a.jpg)

[Produto da Fentek](http://www.fentek-ind.com/triple_foot_switch.htm#.WwWNGBxv_VM) 

**Trackball - Rollerbal***

Vale mencionar que o mouse é um periférico de interface muito utilizado e a maioria das aplicações de sistemas operacionais de computadores são desenvolvidos para essa interface. Para deficiêntes utilizar o mouse muitas vezes é tarefa difícil ou impossível, para isso existe alternativas como trackballs ou rollerballs disponíveis no mercado.

Alguns desses dispositivos permitem a ligação de botões (swithes) alternativos, ampliando sua funcionalidade e acessibilidade. 

![Kidtrac](https://www.infogrip.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/k/i/kidtracs.jpg)

[Na Infogrip](https://www.infogrip.com/kidtrac.html)


## Software Drivers ##

* ### **Assistive Touch:**
Consiste em um aplicativo para dispositivos IOS que oferece mais funções para os usuário, buscando facilitar a navegação para quem possua dificuldades de cordenação motora. O aplicativo conta com diversas funcionalidades, a primeira é baseada em hardware e permite que o usuário utilize dispositivos assistivos como um switch ou um joystick, substituindo o touchscreen de seu dispositivo por aparelhos assistivos que exijam o mínimo de habilidades motoras. 

As outras funcionalidades são baseadas em software. Uma delas permite ao usuário controlar os poucos botões físicos  do aparelho  com um comandos de toque. Outra funcionalidade permite ao usuário personalizar gestos com apenas um dedo, mesmo quando o sistema exige dois ou mais dedos(como dar zoom na foto por exemplo).

