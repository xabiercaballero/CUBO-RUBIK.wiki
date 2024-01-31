En esta pagina se explica el procedimiento seguido para la modificación del código. El primer paso consiste en asimilar y entender el código original de Cubotino para ser capaz de aplicar modificaciones.

El texto original viene recogido en el archivo Cubotino_T(old):
https://github.com/xabiercaballero/CUBO-RUBIK/blob/main/Code/Cubotino_T(old).py

Una vez  entendido el código se generan las funciones que tienen como objetivo generar las melodías. Para la creación de estas funciones se han utilizado librerías de Python que permiten generar melodías mediante PWM. De esta forma es posible que el Buzzer incorporado sea capaz de emitir una secuencia de notas musicales predeterminadas.

La primera función de nombre Function_Melody.py esta diseñada para poder emitir el sonido del mítico juego Mario Bross. https://github.com/xabiercaballero/CUBO-RUBIK/blob/main/Code/Function_Melody.py

La segunda función de nombre Melody_Win.py esta diseñada para emitir el sonido de la canción de cumpleaños feliz.
https://github.com/xabiercaballero/CUBO-RUBIK/blob/main/Code/Melody_Win.py