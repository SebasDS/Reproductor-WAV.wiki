A continuación, se describe la documentación técnica para la realización del proyecto.

# SoC
![SoC](https://user-images.githubusercontent.com/50491191/61811353-ef56f100-ae06-11e9-9ad8-d0752e019f7d.png)

El sistema se compone a partir de un System On Chip (SoC), que utiliza como procesador un LM32, un bus Wishbone y una serie de 5 periféricos los cuales son: un pantalla LCD, un modulo DAC-I2S, timer, UART y botones. Lo anterior se puede observar en la figura del SoC. La sintetización de la parte del Hardware se hace por medio de una FPGA-Nexys 4, la cual funciona con una frecuencia de 100MHz.

# Procesador

El procesador que se usa para el SoC es un soft-processor LM32 el cual funciona a 32 bits. Por medio de una herramienta denominada Tool Chain-elf, se puede implementar el procesador que se puede controlar por medio de Litex por un sistema de entradas y salidas BIOS. Gracias al LM32, se puede configurar la parte de Software, codificada en lenguaje C, por medio de la cual se ejecuta el programa del SOC en la BIOS de Litex.

# Periféricos

Como se mencionó anteriormente, el SoC consta de 5 periféricos los cuales se manejan por medio de protocolos. Algunos de los periféricos que se manejan ya vienen incluidos en las librerías de Litex; el timer, el SPI y la UART se pueden implementar importándolos desde las librerías de Litex. No obstante, el periférico GIPO (botones) y el I2S se deben hacer para su implementación. A continuación se analizan estos periféricos que debieron ser creados.

## GPIO 

A partir del periférico GPIO proporcionado por Litex, se usa el módulo de GPI para recibir la información del boton "Play" que activa la reproducción del audio.

## I2S

El modulo DAC para el audio se controla a partir del protocolo I2S y se le envían datos por medio del Software. Específicamente, el modulo de audio es un decodificador PCM5102 con sonido estéreo y funcionamiento en 16,24 o 32 bits. El funcionamiento de este periférico se divide en varios submodulos, los cuales se listan a continuación. También es pertinente resaltar la importancia de haber consultado el datasheet del I2S para tener cierta familiaridad con el funcionamiento del código y cómo se lleva a cabo la descripción de Hardware y el envío de datos por software.


### Submodulo Clock

El primer paso para la configuración del periférico es dar cuenta de su reloj, que se ve reflejado en los pines físicos del modulo. Los párametros del Clock son un contador, que debe llegar hasta cierto máximo; un nivel de ciclo, que determina cuándo el clock cambia de estado, siempre que este nivel sea menor que el contador; y finalmente, un fase que que invierte el reloj si está en alto, aunque su estado normal es bajo (0).


### Submodulo Configuración

En este modulo se realiza la configuración inicial del modulo DAC donde, teniendo en cuenta las estipulaciones del protocolo I2S, se tienen los siguientes parametros donde los cuales se traducen en pines físicos del modulo. De tal manera, se tiene el parametro flt, que es el selector de filtro que trabaja en latencia normal (en bajo) y latencia baja (en alto) donde se usa la latencia normal, para la cual se implementa el pin en 0. El siguiente parametro, dmp, es un énfasis de control en frecuencia de 44.1KHz, el cual se deja desactivado teniendo en cuenta que la frecuencia puede variar. Posteriormente se tiene el parámetro fmt, el cual elige el formato de procesamiento de audio I2S (en bajo) o left justified (en alto), donde claramente se escoge la opción de I2S. Finalmente, se tiene el parámetro xmt, que activa un soft mute(en bajo) o lo desactiva(en alto), de lo cual se escoge la opción de desactivarlo.


### Submodulo I2S

Este es submodulo principal del DAC, donde se describe la lógica combinacional y secuencial, se hace el llenado de memoria, se realiza la serialización de los datos que vienen del Software y se tienen las máquinas de estado. Los parametros del submodulo son: width_word, que es una señal de 6 bits para codificación en 16 o 32; bck, que es el reloj principal del modulo, que se calcula como la razón del reloj de la FPGA (100MHz) y la frecuencia muestreo por 2(dos canales, izquierdo y derecho) por 16(tamaño de palabra), para lo cual se tiene una señal de 7 bits. El siguiente parámetro es el reloj scl, que es un reloj que pide especificamente el modulo para realizar un control de la señal a traves de un filtro FIR, el cual se calcula por una tabla de factores que brinda el datasheet según el muestreo, donde la señal es de 5 bits. Posteriormente se tiene una señal de incio, un contador para el bck, uno para slc y otro para el selector de palabra. Luego se tiene el buffer para los dos canales de tamaño de palabra de 16, por lo cual es de 32, un cargador de datos al buffer, un contador de palabra, una carga de muestreo y el selector de canal. Algunos otros parámetros se mencionan en los siguientes literales.

#### Lógica combinacional

En la lógica combinacional del submodulo I2S se describen los funcionamientos de los flancos de carga de bit, buffer y muestreo, los cuales se ven como "enables". El enable de carga de bit se activa cuando el contador de reloj del bck desborde al estar contando hasta el valor máximo del reloj bck en los canales; el enable de la carga de buffer se activa cuando el contador de palabra desborde el tamaño de la palabra y el finalmente el enable de la carga de muestreo se activa cuando el selector de palabra se desborde el tamaño de la palabra en los dos canales y el enable de la carga de bit esté activo. Posteriormente se decide en qué canal se van a cargar los datos con el selector de palabra y el ancho de palabra. El diagrama de bloques combinacional del modulo DAC se puede visualizar en la siguiente figura.

![](https://user-images.githubusercontent.com/50491191/61857359-a4ca8880-ae89-11e9-8e5a-2e923b2dfcc0.png)

#### Lógica secuencial

Para la lógica secuencial se inicializan los contadores de los relojes del bck y del scl. Posteriormente se elige la memoria en la que se desee empezar a guardas los datos que vienen del Software; cabe decir que si una memoria está recibiendo datos la otra no puede estar haciendo lo mismo, por lo que una de las memorias se encuentra negada.


#### Memorias del submodulo I2S

La idea principal de las memorias es que mientras que una esté recibiendo los datos provenientes del I2S, la otra esté mandando los datos al modulo para reproducirlos y cuando se llegué a la mitad del tamaño de palabra, éstas intercambien sus funciones. De tal manera se tienen los siguientes parámetros: habilitar lectura, habilitar guardado en 1 ó 2, los datos (señal de 32 bits), un selector de memoria con reset, un control de memoria 1 ó 2(que serán los que se mandarán a los registros de memoria del SoC) y enable de comienzo. Posteriormente, se crean dos memorias que tienen un ancho 32 y una profundidad de 44100(frecuencia de muestreo), cada una con sus debidos puertos.

#### Máquina de estados 1: 

En la primera máquina de estados se lleva a cabo el proceso de guardar en las memorias. Si las lecturas están activas, se guardan los datos en la memoria que diga el selector de memoria. Esto se puede observar en el siguiente diagrama de estados. 

![FMS_1](https://user-images.githubusercontent.com/50490584/61930209-ba4fb900-af42-11e9-902d-798f16b4f6b5.png)

#### Máquina de estados 2:

En la segunda máquina de estados se establece la configuración de Hardware del periférico. El diagrama se puede observar a continuación:

![FMS_2](https://user-images.githubusercontent.com/50490584/61930463-6abdbd00-af43-11e9-8cb7-d8b00887be18.png)
