**Controlador Máquina Expendedora**

# Introducción

El objetivo de la práctica es crear una máquina expendedora.

## Arquitectura general
Los componentes principales del sistema son:  
- `lcd`
- `joystick`
- `led verde`
- `led rojo`
- `botón`
- `sensor de temperatura y humedad`
- `sensor ultrasonidos`

## Recursos de software utilizados

Uso de interrupciones:

Qué interrupción usas.

Para qué la usas.

Qué ventaja aporta frente a la lectura tradicional.

Uso de threads (si los has usado):

Nombre de cada thread.

Qué tarea ejecuta cada uno.

Por qué dividir la lógica en hilos mejora el funcionamiento.

Uso de watchdog:

Por qué es necesario.

Qué condiciones vigila.

Cómo se resetea.

Qué ocurre cuando salta.

Librerías utilizadas:

LiquidCrystal (explica cómo gestionas la pantalla).

DHT (explica por qué necesitas medir temperatura/humedad).

Thread (si aplicas multihilo).

Otras librerías propias o externas.

## Diseño del código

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