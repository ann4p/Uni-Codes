# Uni-Code
Laboratorio 2 - Juego en Matriz 8x8

Consiste en una versión individual del juego Battleship, implementado en un sistema embebido con una matriz de LEDs. El jugador debe encontrar un total de tres barcos ocultos dentro de un tablero de 5x5: dos barcos de tamaño tres celdas y uno de tamaño dos celdas. El usuario dispone de dos botones: uno permite recorrer secuencialmente las celdas del tablero, mientras que el otro se utiliza para disparar en la posición seleccionada. El jugador comienza con 5 vidas, las cuales se pierden al fallar disparos, pero se regeneran completamente cada vez que se acierta a un barco. Aunque la lógica del juego se basa en una matriz de 5x5, el sistema utiliza una matriz física de 8x8 LEDs; sin embargo, el display efectivo es de 5x8 debido a limitaciones en la cantidad de pines disponibles en el microcontrolador ESP32 y al uso de dos colores por LED.

