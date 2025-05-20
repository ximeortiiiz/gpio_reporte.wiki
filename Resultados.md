## Resultados de práctica

---

Con todo lo anteriormente mencionado, se logró visualizar correctamente los 16 dígitos hexadecimales, de 0 a 9 y de A-F en el display de 7 segmentos. Cada número se mostró con una duración de aproximadamente 1 segundo antes de cambiar al siguiente dígito.

---

### Posibles errores y ajustes
Durante el desarrollo de la práctica se presentaron varios errores comunes relacionados tanto con el hardware con el software, los cuales fueron identificados y corregidos a través de la realización de la práctica. Para la calibración de estos errores, se verificó manualmente que cada segmento respondiera al valor binario adecuado. A continuación se describen los principales errores que se tuvieron al realizar esta práctica:

#### 1. Inversión en valores lógicos por uso de display de ánodo común
* Error: Al utilizar un display de ánodo común, los segmentos del display se encienden con un nivel bajo (0) y no con un nivel alto (1) como se habría hecho en un display de cátodo común.

* Ajuste: Se invirtieron los valores lógicos en el código en Python mediante la instrucción "GPIO.output(pin_list[i], not high)" para garantizar que los segmentos de LED correctos se encendieran.

#### 2. Desfase en la conexión de los pines de la Raspberry con segmentos del display
* Error: Inicialmente, no se conectaron correctamente los pines GPIO definidos en el código y los segmentos (a, b, c, d, e, f, g) del display de 7 * segmentos. Por lo que los leds se encendían de manera errónea.
* Ajuste: Se reorganizó y se volvió a hacer el cableado para asegurar que cada pin de la Raspberry estuviera conectado al segmento correcto del display, de acuerdo al orden definido en la lista "pin_list" ubicada en el código.

#### 3. Configuración del pin GPIO 26
* Error: Se incluyo el pin 26 en la lista para usar todos los pines del display y aunque este fue incluido en la lista, no fue configurado en el GPIO.setup ni se establecio su valor de salida inicial en el código, esto aunque fue hecho intencionalmente podría en un futuro generar errores de ejecución.
* Ajuste: Para prevenir que se generaran errores de ejecuión, se agregó la configuración de este pin para asegurar su correcto funcionamiento.

---
### Condiciones del experimento
* Plataforma para el desarrollo: Raspberry Pi con Raspbian y Python 3.
* Pines GPIO utilizados: 17, 27, 22, 5, 6, 13, 19, 26. Estos fueron asignados a los segmentos a-g del display.
* Display: Display de 7 segmentos de ánodo común
* Alimentación: Pines de saalida de 5 V con resistencias de 1 kOhm conectadas a cada pin VCC para protección.

---
### Imágenes de los resultados
<div align="center">
  <img src="https://github.com/user-attachments/assets/73de833e-0f3e-474a-9e74-2b5357fd5b1a" width="300">
  <p><em>Foto de resultado de práctica mostrando el número 9 </em></p>
</div>
<br>

<div align="center">
  <img src="https://github.com/user-attachments/assets/3f667a0f-e7f7-4fa2-a982-57ad4156d4d4" width="300">
  <p><em>Foto de resultado de práctica  mostrando el número 4 </em></p>
</div>
<br>

