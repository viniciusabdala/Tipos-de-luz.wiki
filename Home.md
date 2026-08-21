# A Iluminação na Unity

A iluminação é um dos elementos fundamentais na criação de ambientes em jogos, influenciando diretamente a aparência, a atmosfera e a percepção dos espaços. Na Unity, existem quatro tipos principais de luz: Directional, Point, Spot e Area, cada um com características e aplicações diferentes. Neste projeto, serão utilizadas duas imagens para demonstrar e exemplificar cada tipo de iluminação, destacando diferentes detalhes e comportamentos. A luz Area, porém, não será demonstrada devido a um problema de funcionamento causado pela versão mais recente da Unity.

## Directional Light
A Directional Light simula uma fonte de luz muito distante, como o Sol, fazendo com que seus raios atinjam a cena de forma paralela. Ela ilumina grandes áreas independentemente da posição da luz, sendo ideal para representar a iluminação geral de um ambiente. Sua posição no plano da unity é irrelevante, sendo sua rotação o único eixo que muda ela ao ser modificado.

### Exemplo 1
<img width="1077" height="752" alt="image" src="https://github.com/user-attachments/assets/7480e9ae-b5e2-4891-b82c-5a5ad843e8d7" />
No exemplo 1, é mostrado uma visão da cena toda. A luz direcional ja esta, presente, com uma intensidade baixa, fraca cor e a direção lateral, ou seja, vindo do lado da construção.

### Exemplo 2
<img width="1078" height="760" alt="image" src="https://github.com/user-attachments/assets/a95c28d4-81b3-4ee0-9e42-1cfd1dda1fba" />
No segundo exemplo, a posição é a mesma, assim como será feito no resto do projeto, porém, a intensidade da luz é muito maior, a cor é bem mais avermelhada e ela vem de cima ao invés do lado.

## Spot light
A Spot Light emite luz a partir de um ponto em uma determinada direção, formando um cone de iluminação. Seu alcance, intensidade e abertura podem ser ajustados, permitindo controlar o tamanho e a concentração da área iluminada. É bastante utilizada para representar fontes de luz direcionadas, como lanternas, refletores e holofotes.

### Exemplo 1
<img width="1039" height="684" alt="image" src="https://github.com/user-attachments/assets/9601f623-4094-48ad-8dd5-afcda7158139" />
Neste exemplo, a Spot Light representa a luz de uma lanterna apontada para outro personagem em uma sala escura. A luz possui baixa intensidade, um espectro mais longo e aberto, iluminando uma área maior, e uma coloração amarelada, criando uma atmosfera mais fraca e sombria.

### Exemplo 2
<img width="1039" height="690" alt="image" src="https://github.com/user-attachments/assets/6a5925bf-3210-48e9-98c7-2e8475b2abec" />
Neste exemplo, a Spot Light possui um espectro curto e mais concentrado, fazendo com que a iluminação fique bastante focada em uma área específica. A luz também apresenta maior intensidade e coloração branca, produzindo uma iluminação mais forte e direta.

## Point Light
A Point Light emite luz a partir de um único ponto, iluminando a cena em todas as direções ao seu redor. Sua intensidade, alcance e cor podem ser ajustados, permitindo criar diferentes efeitos de iluminação. É ideal para representar fontes de luz que irradiam em todas as direções, como lâmpadas, velas e pequenas fontes de luz.

### Exemplo 1
<img width="1038" height="688" alt="image" src="https://github.com/user-attachments/assets/5155517c-2e1b-48bc-a522-d5fef3c08f0f" />
Neste exemplo, uma sala possui dois sofás, cada um próximo a uma lâmpada. A luz de cada lâmpada corresponde à cor do sofá mais próximo, sendo vermelha para o sofá vermelho e azul para o sofá azul. Isso demonstra como a Point Light pode alterar a iluminação e a atmosfera ao redor de diferentes objetos.

### Exemplo 2
<img width="1040" height="687" alt="image" src="https://github.com/user-attachments/assets/e2596a69-4e37-4012-bb28-0b2558eb1b56" />
Neste exemplo, as cores das duas luzes são alteradas para suas respectivas cores opostas no espectro RGB, enquanto a intensidade é aumentada significativamente. A mudança cria um contraste muito mais evidente entre as luzes e os objetos, destacando como a cor e a intensidade de uma Point Light podem modificar drasticamente a aparência de uma cena.

## Conclusão

A iluminação é um elemento essencial no desenvolvimento de jogos 3D, pois influencia diretamente a atmosfera, a ambientação e a percepção dos cenários. Saber utilizar diferentes tipos de luz, cores, intensidades e direções permite criar ambientes mais realistas, dramáticos ou imersivos. Dessa forma, o domínio da iluminação não apenas melhora a aparência visual do jogo, mas também contribui para sua qualidade, identidade e experiência do jogador.