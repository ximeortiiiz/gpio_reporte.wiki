**Circuito con Display de 7 segmentos**

Para realizar esta práctica se utilizó un display de siete segmentos con matrícula GM15611AURB. Este display es de ánodo común, por lo que todos los ánodos de los segmentos están conectados a un pin común, en este caso el voltaje positivo (5V). Asimismo, a diferencia de un display de 7 segmentos de cátodo común, para encender la tira de leds de nuestro circuito se necesita un nivel lógico bajo en cada uno de los pines del cátodo para encender el segmento. A continuación se muestra una imagen del circuito elaborado para esta práctica.

<div align="center">
  <img src="https://github.com/user-attachments/assets/73de833e-0f3e-474a-9e74-2b5357fd5b1a" width="300">
</div>
<br>
Como se puede observar en la imagen del circuito, cada una de las salidas digitales de la Raspberry está conectada a segmentos del display (a, b, c, d, e, f, g). Por ende, se conectaron los segmentos del display a los siguientes GPIOS: 17, 27, 22, 5, 6, 13, 19, 26. De igual forma, los pines de VCC fueron conectados a la línea de 5 V del pin 2 de la Raspberry Pi mediante una resistencia, permitiendo así la correcta polarización del display. Por ende, con este circuito pudimos posteriormente elaborar el programa en la Raspberry que controla las salidas GPIO para mostrar los números del 0 al F (hexadecimal), actualizando el valor una vez por segundo. 