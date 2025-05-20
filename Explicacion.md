## Librerias
Para trabajar necesitamos dos librerias:
> Time:
* Usamos la funcion sleep para poder parar por un segundo y que despues siga, dando asi la funcionalidad de contador

> RPi.GPIO:
* * Para poder acceder a los pines GPIO de la raspberry

```python
from time import sleep
import RPi.GPIO as GPIO
```
## Mapa de numeros

* Se usa un mapa de listas, donde las keys representan cada uno de los numeros a contar, y los values son una lista de 0 y 1 representando que segmento se va a prender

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

## GPIO Setup

* Se le indica a la libreria de GPIO que modo vamos a usar
> Usamos GPIO.BCM (Broadcom chip-specific pin) significando que vamos a especificar el numero de pin que queremos usar
