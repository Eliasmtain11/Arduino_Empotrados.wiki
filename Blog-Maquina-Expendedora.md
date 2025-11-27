**Controlador Máquina Expendedora**

# Introducción

El objetivo de la práctica es crear una máquina expendedora.

## Arquitectura general
Los **componentes principales** del sistema son:  
- `lcd`
- `joystick`
- `led verde`
- `led rojo`
- `botón`
- `sensor de temperatura y humedad`
- `sensor ultrasonidos`
- `arduino uno`

## Recursos de software utilizados
### Inicio
El programa constará de varias partes que hemos dividido en estados mediante la variable `state`. Comenzarémos haciendo que el `led rojo` parapadee 3 veces a la vez que la pantalla muestra el mensaje [CARGANDO...], para ello **no** haremos uso de `delay()` ya que esto bloquea el flujo del codigo y queremos que sea reactivo y si bloqueamos el flujo perderemos la reactividad del programa, por lo que usaremos `millis()` que nos devuelve el tiempo que ha transcurrido desde que se arranco la placa, y haciendo una funcion a la cual hemos llamado `clock_timer` que lo que hace es comparar si ha pasado el tiempo que le hemos pasado por parámetro. Una vez el led acaba de parpadear cambiaremos la variable `state` al siguiente estado.
Las interrupciones 

### Servicio
Esta parte engloba 4 estados:  
- El primer estado leerá un sensor de ultrasonidos con un `thread` y esperará a que alguien se acerque a menos de **1m** de distancia cuando se de ese momento el estado cambiará.

- El segundo estado mostrará la **temperatura y la humedad** durante **5 segundos**.

- El tercer estado es el del menu y podremos desplazarlos por el, para avanzar bajaremos el joystick y para retroceder subiremos el joystick

## Librerias empleadas

Estructura de archivos (un único .ino o varios módulos).

Explica tu máquina de estados:

Estados que has definido (INIT, WAIT_FOR_CLIENT, MENU_COFFEE, ADMIN, etc.).

Qué condiciones provocan el cambio entre estados.

Explica si has usado arrays, funciones reutilizables, timers, etc.

# Demostración del funcionamiento

Vídeo embed o enlace a YouTube/OneDrive.

Instrucciones para verlo.

Qué se muestra en el vídeo:

Arranque del sistema.

Navegación por el menú.

Selección de opciones.

Funcionamiento del sensor.

Comportamiento de las interrupciones o threads.

Algún fallo controlado que demuestre el watchdog.

# Esquemático del circuito
## Descripción del montaje

Lista de componentes:

Arduino UNO/Nano

Pantalla LCD

Potenciómetro

Sensor DHT11

Sensor ultrasonidos

Joystick (ejes X/Y + botón)

LEDs y resistencias

Cables, placa protoboard

Voltajes utilizados.

Señala qué pines usa cada elemento.

## Diagrama

Imagen generada con Fritzing o Tinkercad.

Incluir vista esquemática y vista de protoboard.

# Resultados obtenidos

Qué funcionalidades funcionan correctamente.

Qué decisiones mejoraron el rendimiento del sistema.

Qué desafíos encontraste y cómo los resolviste.

Comportamiento real frente al diseño inicial.

# Conclusiones

En qué ha mejorado tu conocimiento de Arduino o programación embebida.

Qué cambiarías si tuvieras más tiempo.

Cómo se podría escalar o ampliar el proyecto.