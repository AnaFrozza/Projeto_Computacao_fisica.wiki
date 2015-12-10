# Projeto Computação Física
_Piano utilizando papel-alumínio_

**Materiais e Softwares** <br>
1 ArduinoUno <br>
1 Cabo de Alimentação<br>
1 Protoboard<br>
20 fio condutores (Coloridos, pretos e vermelhos)<br>
8 fios condutores com jacaré nas pontas<br>
1 Buzzer<br>
1(1/2) Folha Sufite<br>
Papel-Aluminío<br>
Software arduino-1.6.4<br>
Software NetBeans IDE 8.0.2<br>
MySql Workbench 6.3<br>

**Introdução** <br>
Meu objetivo nesse projeto é a partir do hardware Arduino UNO e de seu software arduino-1.6.4, criar as 8 primeiras teclas de um piano (Dó, Ré, Mi, Fa, Sol, La, Si, Dob). Cada tecla apertada reproduz o som correspondente a sua nota musical, e assim, mostra na interface criada pelo software NetBeans IDE 8.0.2 e armazena no Banco de Dados utilizando o MySql Workbench 6.3, as teclas que foram apertadas. 

**Montando o Piano** <br> 
Circuito: <br>

![Circuito](https://github.com/AnaFrozza/Projeto_Computacao_fisica/blob/master/protoboard-piano.png)

Teclado: <br>
Inicialmente as teclas seriam feitas usando grafite, porem a condução de energia é muito baixa, percebido isso, troquei o material das teclas por papel-alumínio, pois contem melhor condução. 
O papel-alumínio foi cortado em oito pedaços em forma retangular, repete-se o processo com a folha sufite, depois foi colado as teclas com papel-alumínio em cima das teclas com folha sufite. 
O restante da folha sufite foi dobrado ao meio e cortado em forma retangular, então foi colado as teclas em cima desse retângulo com 1cm de distância entre as teclas.

![Teclado](https://github.com/AnaFrozza/Projeto_Computacao_fisica/blob/master/IMG_20151204_225256710_HDR.jpg)

Com o teclado feito, fiz a ligação dele com o circuito.

![Montado](https://github.com/AnaFrozza/Projeto_Computacao_fisica/blob/master/ciruito-piano.png)

**Interface em Java**

![Interface](https://github.com/AnaFrozza/Projeto_Computacao_fisica/blob/master/interface.png)

