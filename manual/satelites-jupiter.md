# Manual – Satélites de Júpiter

## Sobre

#### Fenômenos dos satélites de Júpiter
Desde 1610, quando Galileu Galilei descobriu IO, Europa, Ganimedes e Calisto, as quatro
	maiores luas de Júpiter, muitos astrônomos, profissionais e amadores têm observado esses
	satélites naturais para conhecer suas posições em relação ao planeta e assim seus
	movimentos em torno de Júpiter. Essas posições podem ser usadas para tornar mais
	precisos os seus parâmetros orbitais relativos e suas variações de longo período.
Como esses satélites são brilhantes e têm órbitas muito próximas de Júpiter, eles podem ser
	observados com equipamentos óticos simples. Dada esta facilidade, existe um grande
	interesse em observar os fenômenos que acontecem nesse sistema planetário, tais como,
	eclipses, ocultações e trânsitos dos satélites em relação à Júpiter.
A proposta deste software é gerar predições desses fenômenos, de maneira que auxilie os
	astrônomos, amadores ou não, a realizarem tais observações, dando assim a sua importante
	contribuição para tornar mais precisas as efemérides desses satélites. Estas observações
	têm valor científico e podem contribuir para o banco de dados do Jet Propulsion Laboratory,
	órgão que integra a Agência Espacial Americana (NASA).
O modelo dinâmico utilizado neste software fornece, com precisão, entre o ano de 2000 e 2079, a data,
	instante observável, tipo de fenômeno, posição aparente aproximada e outros parâmetros
	para auxiliar às observações que envolvem os quatro principais satélites e Júpiter:
- Ocultações dos satélites por Júpiter
- Trânsito dos satélites pelo disco de Júpiter
- Eclipses dos satélites pela sombra de Júpiter
- Trânsito da sombra dos satélites pelo disco de Júpiter

As posições dos satélites IO, Europa, Ganímede e Calisto foram obtidas da teoria L2 , associada à teoria planetária semi-analítica VSOP87 ( V ariations S éculaires des O rbites P lanétaires), que são disponibilizadas no L'institut de Mécanique Céleste et de Calcul des Éphémérides (Paris, França).
A teoria L2 descreve o movimento orbital das quatro principais luas em torno de Júpiter. A partir dos dados desses satélites são determinados os eventos e construídas as curvas paramétricas aproximadas para exibir, em cada instante, a posição desses corpos celestes na tela.
Importante: este software não faz previsões de eclipses e ocultações mútuas entre os satélites. Estes fenômenos acontecem a cada 6 anos, quando a Terra e o Sol cruzam o plano das órbitas dos quatro principais satélites de Júpiter.
Algumas características dos 4 principais satélites de Júpiter
Satélite
N°
Raio (km)
Massa (kg)
Distância a Júpiter
Período orbital
Magnitude Visual
Io
I
1815
8,94e
22
421.600
1
d
18
h
27
m
21
s
,6
5,02
Europa
II
1569
4,80e
22
670.900
3
d
13
h
13
m
26
s
,4
5,29
Ganímedes
III
2631
1,48e
23
1070.000
7
d
03
h
43
m
12
s
,0
4,61
Calisto
IV
2400
1,08e
23
1883.000
16
d
16
h
32
m
9
s
,6
5,65
#### Saiba mais em:
https://pt.wikipedia.org/wiki/J%C3%BApiter_(planeta)#Sat.C3.A9lites_de_Galileu
https://www.if.ufrgs.br/ast/solar/portug/jupiter.htm
http://www.apolo11.com/tema_astronomia_luas_jupiter.php
http://www.skyandtelescope.com/observing/objects/javascript/jupiter
http://solarviews.com/portug/

## Dicas de uso

### Fenômenos dos satélites de Júpiter
### Botões de Tela
Configurar Data e Local
No calendário , a Data é alterada clicando-se sobre ela. O Ano é alterado clicando-se sobre o Mês .
Os intervalos dos anos são alterados clicando-se sobre o Ano . Clicando-se nas setas esquerda ou
direita é possível mudar os intervalos (décadas). Note que esses sucessivos cliques permitem ao
usuário avançar ou regredir rapidamente no tempo. O modelo dinâmico utilizado nesse programa
permite gerar os dados, com precisão, entre o ano de 2000 e 2079.
Além de detectar as coordenadas geográficas locais automaticamente do computador, é possível
introduzir dados manualmente ou escolhidos a partir de uma lista (busca textual).
Exportar Eventos
Opção para gerar os fenômenos dos satélites de Júpiter para o mês escolhido. O arquivo " satelites-jupiter.pdf "
é gerado e automaticamente realizado uma cópia (download). Neste arquivo consta a
data, instante observável, Azimute ( Az ) e Altura ( H ) de Júpiter, tipo de fenômeno, satélite
envolvido no fenômeno e a duração dos eventos:
- Ocultações dos satélites por Júpiter
- Trânsito dos satélites pelo disco de Júpiter
- Eclipses dos satélites pela sombra de Júpiter
- Trânsito da sombra dos satélites pelo disco de Júpiter

Nota: A duração do evento é exibida apenas para eventos que tem início e fim no mesmo dia devido a uma limitação de performance do programa.
O ângulo Azimute ( Az ) pode ser usado como referência aproximada dos pontos cardeais para localizar a posição do sistema dos satélites galileanos de Júpiter:
- Azimute entre 315º e 45º ~ direção Norte
- Azimute entre 135º e 225º ~ direção Sul
- Azimute entre 45º e 135º   ~ direção Leste (Nascer do Sol)
- Azimute entre 225º e 315º ~ direção Oeste (Ocaso do Sol)

Nota: A altura H , medida a partir do horizonte do observador, também auxilia na localização do planeta.
Desligar Órbitas
Este botão permite desligar/ligar as linhas de representação das órbitas dos satélites de Júpiter.
#### Área de resultados da tela (Canto inferior esquerdo)
Eventos do dia
O programa sempre inicia utilizando a data e hora local, com base no relógio do computador.
Passando o mouse sobre a ícone pode-se visualizar os resultados na tela. Apenas os resultados observáveis para a localidade configurada são exibidos.
Este botão mostra a trajetória dos satélites ao longo do mês escolhido pelo usuário.
Quando ativado, o botão permite visualizar este sistema de satélites de dois
	modos:
- Vista da Terra
- Vista Livre

Na opção Vista Livre chama-se a atenção para a possibilidade do sistema de Júpiter ser visto de vários ângulos e em fase, o que não é possível observar da Terra. Em outras palavras, a visualização funciona como se o observador estivesse na vizinhança (ou região próxima) de Júpiter.
A escala deslizante permite avançar ou recuar no tempo, dentro do período escolhido pelo usuário.
Os nomes dos quatro satélites galileanos IO, Europa, Ganimedes e Calisto são apresentados em
cores, para que possam ser associados às linhas que descrevem graficamente os seus movimentos
orbitais aparentes aproximados.
#### Funções do Mouse
- Botão Esquerdo: com este botão pode-se deslocar (rotação) a imagem do
        sistema.
- Botão Direito: para mover o plano do horizonte, sobre o qual está o
        observador, manter este o botão pressionado e arraste.
- Botão de rolagem: o programa permite aproximar ou afastar a imagem,
        bastando para isso girar este botão.
