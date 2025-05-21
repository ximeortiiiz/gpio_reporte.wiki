## Display de 7 segmentos con Raspberry Pi


---

### Diseño de la solución propuesta

**Objetivo**: Controlar un display de 7 segmentos mediante una Raspberry Pi para mostrar una secuencia de dígitos.

* **Entradas**:

  * Señal de temporización generada por `sleep(1)`.
  * Patrón de segmentos definido en `number_map`.
* **Salidas**:

  * Nivel lógico en cada pin GPIO de `pin_list` para encender/apagar segmentos.
* **Condiciones de operación**:

  * Alimentación estable de la Raspberry Pi (5 V) y del display.
  * Resistencias de 220 Ω en serie con cada segmento.
  * Ambiente libre de interferencias electromagnéticas.

**Estrategia de diseño**:

1. Mapear cada dígito a un patrón de 7 bits.
2. Configurar pines GPIO como salidas.
3. Iterar secuencialmente sobre los mapas correspondientes a cada dígito.
4. Pausar 1 s entre actualizaciones para visibilidad.

## <a href=https://github.com/ximeortiiiz/gpio_reporte/blob/main/main.py>Codigo</a>

### 1. Importación de librerías

Se importan las funciones necesarias:

```python
from time import sleep
import RPi.GPIO as GPIO
```

> **sleep**: Pausa la ejecución.

> **RPi.GPIO**: Controla los pines GPIO.

---

### 2. Mapeo de dígitos a segmentos

El diccionario **number\_map** asocia cada carácter con una lista de 7 bits:

```python
number_map = {
    "0": [1, 1, 1, 1, 1, 1, 0],
    "1": [0, 1, 1, 0, 0, 0, 0],
    "2": [1, 1, 0, 1, 1, 0, 1],
    "3": [1, 1, 1, 1, 0, 0, 1],
    "4": [0, 1, 1, 0, 0, 1, 1],
    "5": [1, 0, 1, 1, 0, 1, 1],
    "6": [1, 0, 1, 1, 1, 1, 1],
    "7": [1, 1, 1, 0, 0, 0, 0],
    "8": [1, 1, 1, 1, 1, 1, 1],
    "9": [1, 1, 1, 1, 0, 1, 1],
    "A": [1, 1, 1, 0, 1, 1, 1],
    "b": [0, 0, 1, 1, 1, 1, 1],
    "c": [1, 0, 0, 1, 1, 1, 0],
    "d": [0, 1, 1, 1, 1, 0, 1],
    "E": [1, 0, 0, 1, 1, 1, 1],
    "F": [1, 0, 0, 0, 1, 1, 1],   
}
```

* Cada lista indica qué segmentos (a–g) se activan (1) o apagan (0).

---

### 3. Configuración de GPIO

Se establece el modo BCM y se desactivan las advertencias:

```python
GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)

pin_list = [17, 27, 22, 5, 6, 13, 19, 26]
```

Luego se configura cada pin de salida y se deja en estado alto (apagado en anodo común):
```python

GPIO.setup(17, GPIO.OUT)
GPIO.output(17, 1)

GPIO.setup(27, GPIO.OUT)
GPIO.output(27, 1)

GPIO.setup(22, GPIO.OUT)
GPIO.output(22, 1)

GPIO.setup(5, GPIO.OUT)
GPIO.output(5, 1)

GPIO.setup(6, GPIO.OUT)
GPIO.output(6, 1)

GPIO.setup(13, GPIO.OUT)
GPIO.output(13, 1)

GPIO.setup(19, GPIO.OUT)
GPIO.output(19, 1)
```

---

### 4. Bucle principal

Recorre cada número en **number\_map**, aplica el patrón de segmentos y espera 1 segundo:

```python
while True:
    for number in number_map: # Recorrer todos los dígitos a contar
        for i, high in enumerate(number_map[number]): # Recorrer todos los índices (0 o 1) para cada pin, y activarlo 
            GPIO.output(pin_list[i], not high)
        sleep(1)
```

> **not high** invierte el bit para encender en anodo común.

---
### Circuito con Display de 7 segmentos

Para realizar esta práctica se utilizó un display de siete segmentos con matrícula GM15611AURB. Este display es de ánodo común, por lo que todos los ánodos de los segmentos están conectados a un pin común, en este caso el voltaje positivo (5V). Asimismo, a diferencia de un display de 7 segmentos de cátodo común, para encender la tira de leds de nuestro circuito se necesita un nivel lógico bajo en cada uno de los pines del cátodo para encender el segmento. A continuación se muestra una imagen del circuito elaborado para esta práctica.

<div align="center">
  <img src="https://github.com/user-attachments/assets/73de833e-0f3e-474a-9e74-2b5357fd5b1a" width="300">
</div>
<br>
Como se puede observar en la imagen del circuito, cada una de las salidas digitales de la Raspberry está conectada a segmentos del display (a, b, c, d, e, f, g). Por ende, se conectaron los segmentos del display a los siguientes GPIOS: 17, 27, 22, 5, 6, 13, 19, 26. De igual forma, los pines de VCC fueron conectados a la línea de 5 V del pin 2 de la Raspberry Pi mediante una resistencia, permitiendo así la correcta polarización del display. Por ende, con este circuito pudimos posteriormente elaborar el programa en la Raspberry que controla las salidas GPIO para mostrar los números del 0 al F (hexadecimal), actualizando el valor una vez por segundo. 