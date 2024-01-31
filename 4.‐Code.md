En esta pagina se explica el procedimiento seguido para la modificación del código para poder introducir un Buzzer en sistema. El primer paso consiste en asimilar y entender el código original de Cubotino para ser capaz de aplicar modificaciones.

El texto original viene recogido en el archivo Cubotino_T(old): \
https://github.com/xabiercaballero/CUBO-RUBIK/blob/main/Code/Cubotino_T(old).py

Una vez  entendido el código se generan las funciones que tienen como objetivo generar las melodías. Para la creación de estas funciones se han utilizado librerías de Python que permiten generar melodías mediante PWM. De esta forma es posible que el Buzzer incorporado sea capaz de emitir una secuencia de notas musicales predeterminadas.

La primera función de nombre Function_Melody.py esta diseñada para poder emitir el sonido del mítico juego Mario Bross. \ https://github.com/xabiercaballero/CUBO-RUBIK/blob/main/Code/Function_Melody.py

La segunda función de nombre Melody_Win.py esta diseñada para emitir el sonido de la canción de cumpleaños feliz.\ 
https://github.com/xabiercaballero/CUBO-RUBIK/blob/main/Code/Melody_Win.py

Finalmente, se introducen las funciones dentro del programa principal de tal manera de que la función Function_Melody este sonando mientras el robot este resolviendo el Cubo de Rubik. A su vez cuando el robot da como resuelto el cubo la Function_Melody deje de emitir sonido y de paso a la función de Win_Melody.

El programa final con la modificación incluida tiene el nombre de Cubotino_T.py: \
https://github.com/xabiercaballero/CUBO-RUBIK/blob/main/Code/Cubotino_T.py