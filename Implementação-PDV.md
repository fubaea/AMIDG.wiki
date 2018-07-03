# Interfaces para deficientes visuais e cegos
Nesta sessão trataremos de especificidades necessárias para o acomodamento de usuários com deficiência visual na navegação do aplicativo. Antes de tudo precisamos entender como essas deficiências se comportam para que saibamos quais as melhores ferramentas a serem implementadas.
		
#### Daltonismo
 daltonismo, também conhecido como discromatopsia ou cegueira parcial das cores, é um distúrbio visual caracterizado pela incapacidade de percepção e distinção das cores primárias (vermelho, amarelo e azul), além do verde. Em casos mais raros, a total ausência de cor se faz presente. A deficiência se caracteriza em quatro grupos, são eles:

1. Protanopia - Caracterizada pela ausência ou pela diminuição do pigmento vermelho, responsável por emitir ondas de comprimento longo. Com isso, a visão é composta por tons de bege, marrom, verde e cinza, sendo que o verde se torna semelhante ao vermelho.

2. Deuteranopia - Devido à ausência dos cones sensíveis às ondas de comprimento médio, todos os tons vistos por esse tipo de daltonismo são variações da cor marrom, sendo que as cores verde e vermelho são as mais prejudicadas.

3. Trinatopia - Essa é uma das condições mais raras de daltonismo que prejudica a visão das cores azul e amarelo. As tonalidades de azul que o portador dessa variação enxerga são diferentes e o amarelo é percebido como um rosa claro.

4. Acromia - Este grupo constitui uma minoria muito pequena entre as pessoas que possuem cegueira de cores. Os cones do olho não são funcionais, de modo que os bastões (receptores que só podem diferenciar entre luz e escuridão) são a única fonte disponível de informação visual. Indivíduos com acromia não podem ver todas as cores. A vida deles é um mundo de preto, branco e tons de cinza. Muitas vezes são pobres em acuidade visual e têm uma aversão à luz brilhante. Este é o único grupo para o qual "cegueira de cores" é uma etiqueta que se enquadra, uma vez que todos os outros grupos têm a capacidade de ver alguma cor.

#### Cegueira
 O termo cegueira é utilizado normalmente para indicar a total incapacidade visual, entretanto, alguns autores usam-no para englobar também a presença de certa capacidade visual. Diante disso, existe uma dificuldade em encontrar uma definição exata dessa condição, por isso, essa noção pode variar, logo a acessibilidade implementada deve ser baseada nessa hipótese e pensada para todos os diferentes níveis da deficiência.

### Básico

Tendo em mente estas nescessidades, um desing de produto bem pensado e acessível se faz indispensável na usabilidade e fidelização destes clientes/usuários. Seguindo este conceito existem guias de desenvolvimento gratuitas disponibilizadas por desenvolvedores e pelas próprias provedoras de sistemas operacionais. Neste documento tentamos abranger ao máximo estas dicas para facilitar futuros desenvolvimentos relacionados.
Existem algumas dicas básicas para usuários sem nenhuma nescessidade específicas, porém que são de grande ajuda e que devem ser implementadas no seu aplcativo para que ele possua o mínimo de acessibilidade.

1. Mantenha um layout limpo. Todos os botões, imagens e caixas de textos adicionados fazem com que a interface fique mais complicada e poluída visualmente, então certifique-se de mantê-la o mais simples possível deixando os elementos importantes visíveis, com contraste e tamanho satisfatórios, uma hierarquia de importância limpa e informações chaves destacadas.

2. Faça-o confortável. Tenha certeza de que o usuário saiba onde está dentro de seu aplicativo e oque é importante que ele veja, reforce informações importantes através de diferentes dicas visuais utilizando de cores, tamanhos, formatos e movimento para informar oque está acontecendo, inclua marcações apropriadas para os usuários que dependem de uma versão textualizada do seu aplicativo.

3. Torne-o compatível. É importante que o app tenha suporte para tecnologias assistivas básicas, como os leitores de tela, estas ajudam a manter e aumentar a funcionalidade do produto para usuários com deficiência.



### Contraste e cor
Escolha bem a paleta de cores do seu layout e ccertifique-se de exista contraste suficiente para que usuários com baixa visão possam ver e usar seu aplicativo.

A taxa de contraste representa o quão diferente uma cor é de outra, a relação de contraste geralmente é de 1:1 ou 21:1 ([https://www.w3.org](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html)). Quanto maior a diferença entre os dois numeros maior será a diferença de luminosidade entre as cores. Segundo o World Wide Web Consortium (W3C) a taxa de contraste para textos pequenos deve ser de no mínimo 4:5:1 em relação a seu background, já textos maiores (de tamanhos 14pt - 18pt) deve possuir uma taxa de contraste de ao menos 3:1 em relação a seu background, estas definições também podem ser seguidas para configurar ícones ou outros elementos críticos da interface. Elementos decorativos devem ser destacados apenas se possuirem alguma funcionalidade importante. Para usuários com daltonismo deve-se utilizar de outros recursos como indicadores, como textura, padrões ou textos para descrever ações ou dados, assim todos os usuários receberão a mesma quantidade de informações.

Use simbolos e cores, nunca confie apenas em cores para passar uma mensagem, pois existem diversos tipos de daltonismo que vão dificultar sua transmissão, a utilização conjunta com simbolos onde a atenção do usuário for nescessária pode ser a solução mais prática para estes problemas. Quanto menos cores você utilizar menos chance de haver confusão. Desenhos padronizados e com textura facilitam a visualização e entendimento do usuário que possuir a deficiência. 

Um layout completamente preto e branco também não é a única saída, um bom exemplo disso é o jogo Word Feud que usa apenas quatro cores em suas peças que podem ser facilmente distinguidas por todos os jogadores.

### Screen readers
Os leitores de tela permitem que o usuário tenha conhecimento das informações aprensentadas no app por meio de um narrador virtual, este lê os textos da tela selecionados pelo usuário. A navegação dos leitores de tela se dá por meio da exploração pelo toque, onde o usuário seleciona uma parte da tela para ser lida, ou por "focus by swiping", onde o usuário desliza o dedo para frente ou para trás e o assistente lê as informações da interface linearmente.

### Foco e hierarquia
Quando se trata de praticidade e direcionamento de navegação a hierarquia e o foco do conteúdo apresentado simultaneamente na tela do usuário é de extrema importância, pois esta vai garantir que o usuário encontre mais rapidamente a sessão desejada ou, caso dependa de um leitor de tela, não tenha de esperar até que chegue no final da página para encontrar oque precisa.

Desta forma os itens devem ser postos na tela de acordo com seu nível de importância, ações importantes devem estar dispostas no topo ou no final (com atalho) da tela e itens com níveis similares de hierarquia podem ficar próximos.

### Som
O som se torna um dos maiores aliados durante a navegação de usuários com DV (deficiência visual), assim devemos garantir que o layout do aplicativo facilite a navegação por meio do som.
- Ofereça alternativas à sons cruciais e vice-versa (legendas, transcrições, etc).
- Utilize de rótulos para explicar elementos da interface e auxiliar na anvegação.
- Sons de background podem atrapalhar a navegação do usuário que utiliza de aplicativos de navegação, tais como talk back, porém se for realmente nescessário tenha certeza de que possa ser pausado ou parado a qualquer momento.

### Movimento
A adição de movimento entre elementos da tela pode ajudar a diminuir a distrção do usuário, melhorar a transmissão de informações, tornar o aplicativo mais expressivo, além de indicar como realizar determinadas ações.

O movimento guia o usuário de uma maneira suave pelas transformações de elementos na tela, para isso é nescessário expressar continuídade antes e depois destas tranformações. A continuídade  é expressada utilizando de uma ou mais das seguintes técnicas:

1. Interpolação - A interpolação pode ser aplicada 		em propriedades que tenham uma faixa de valores 		intermediários, por exemplo, a cor pode ser 			interpolada de vermelho para azul mostrando as 			cores existentes entre estas. Porém esta técnica 		não se aplica a elementos que não possuam valores 		ou estados intermediários, por exemplo, o número 		de colunas em um layout pode ser um número 			inteiro, como 1 ou 2, mas não algo intermediário.
	
2. Desbotamento - Desbotamento refere-se à 			interpolação da opacidade de um elemento. Mesmo 		quando os elementos têm propriedades que não têm 		estados intermediários, o desvanecimento pode 			criar transições suaves. Por exemplo, uma imagem 		pode fazer a transição para outra imagem, 			desvanecendo a opacidade de uma para revelar a 			outra.
	
3. Transformação compartilhada - envolve sincronizar 	movimentos de elementos para aumentar a 			continuidade. Por exemplo, se um FAB exibir um 			ícone diferente, pode ser uma distração. Uma 			transformação compartilhada expressa suavemente 		uma mudança nos ícones enquanto os ícones estão em 	movimento.

### Imagens SVG
SVG ou Vetor Gráfico Redimensionável é um formato de imagem de código aberto que possui um mapa em XML para descrever matematicamnte figuras bidimensionais e pode ser utilizado por todos sem a nescessidade de pagar dinheiro para nenhuma empresa.
Ultimamente o formato vem sendo utilizado em ícones, porém pode ser útil para qualquer tipo de elemento que venha a ser redimensionado. Mas quanto mais complexa a imagem mais tempo leva para o browser carregá-la, logo usar este tipo de fomato em imagens que possuam um grande numero de detalhes, como fotografias, pode não ser a melhor opção.
Para criar uma arquivo svg basta escrever o código (em XML) no bloco de notas, salvar o arquivo como .svg e abrí-lo pelo browser. Porém caso não queira criar imagens svg na mão existem ferramentas grátis que oferecem suporte para a conversão de imagens para o formato svg por meio do seu bitmap, como o linkscape.
Pegamos um código exemplo para demonstração, caso queira testar, basta colar no bloco de notas e salvar como .svg e abrí-lo pelo browser em seguida.

```<?xml version="1.0" encoding="ISO-8859-1" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 20010904//EN"
    "http://www.w3.org/TR/2001/REC-SVG-20010904/DTD/svg10.dtd">
<svg xmlns="http://www.w3.org/2000/svg"
     xmlns:xlink="http://www.w3.org/1999/xlink" xml:space="preserve"
	 width="200px" height="50px"
	 viewBox="0 0 200 50"
	 zoomAndPan="disable" >
	 
	 <text x="60" y="25">Hello World!</text> <!--tag texto-->
	 <rect x="10" y="5" width="20" height="20" fill="blue" /> <!--tag rect, criar retangulos, quadrados-->
	 <rect x="20" y="10" width="160" height="20" fill="green" opacity="0.5" /> 
	 <rect x="170" y="25" width="20" height="20" fill="blue" />


</svg>
```
##### Fonte: 
[https://tableless.com.br](https://tableless.com.br/imagens-em-alta-resolucao-utilizando-svg/)
