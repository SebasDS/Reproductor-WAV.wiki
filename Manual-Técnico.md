A continuación, se describe la documentación técnica para la realización del proyecto.

# SoC
![SoC](https://user-images.githubusercontent.com/50490584/61944109-871d2200-af62-11e9-9bb4-402f3950d5b6.jpeg)

El sistema se compone a partir de un System On Chip (SoC), que utiliza como procesador un LM32, un bus Wishbone y una serie de 4 periféricos los cuales son: I2S, Timer, UART y GPIO. Lo anterior se puede observar en la figura del SoC. La sintetización de la parte del Hardware se programa sobre una FPGA-Nexys 4, la cual trabaja a una frecuencia de 100MHz.

# Procesador

El procesador que se usa para el SoC es un soft-processor LM32 el cual funciona a 32 bits. Por medio de una herramienta denominada Tool Chain-elf se puede implementar el procesador y se controla por medio de Litex con un sistema de entradas y salidas BIOS. Gracias al LM32, se puede configurar la parte de Software, codificada en lenguaje C, por medio de la cual se ejecuta el programa del SOC en la BIOS de Litex.

# Periféricos

Como se mencionó anteriormente, el SoC consta de 4 periféricos los cuales manejan diferentes protocolos de comunicación. Algunos de los periféricos que se manejan ya vienen incluidos en las librerías de Litex; el Timer, el GPIO y la UART se pueden implementar importándolos desde las librerías de Litex. No obstante, el periférico I2S se debe hacer desde cero para su implementación. A continuación se analizan estos periféricos.

## GPIO 

A partir del periférico GPIO proporcionado por Litex, se usa el módulo de GPI para recibir la información del boton "Play" que activa la reproducción del audio "gpio_play". Se usa el módulo GPO para transmitir la información de configuración del DAC PCM 5102 "config_dac" por medio de salidas de propósito general.

![GPIO](https://user-images.githubusercontent.com/50490584/61949222-b1291100-af6f-11e9-8514-d6029f28463e.png)
## I2S

El modulo DAC para el audio se controla a partir del protocolo I2S y se le envían datos por medio del Software. Específicamente, el modulo de audio es un decodificador PCM5102 con sonido estéreo y con funcionamiento en 16,24 o 32 bits. Este periférico tiene 9 entradas de datos conectadas por Wishbone:
* **Width_word:** Tamaño en bits de cada muestra del audio.
* **Divisor_BCK:** Cociente entre la frecuencia del sistema (100 MHz) y dos veces la frecuencia de transmisión de datos en bps, por defecto es de 1411000 bps.
* **Divisor SCL:** Cociente entre la frecuencia del sistema (100 MHz) y 256 veces la frecuencia de muestreo, por defecto 44100 Hz.
* **Start_save:** Bit que indica el comienzo de la maquina de estados que controla el almacenamiento de datos en las memorias.
* **r_en:** Bit que indica por su flanco de activación que el periférico tiene permiso de leer el dato en "to_memory"
* **begin_save_1 y begin_save_2:** Bits que indican al software que la carga de datos en memoria puede tomar lugar.

* **Play:** Bit que indica el comienzo de la maquina de estados que controla la reproducción del sonido a partir de la información en las memorias.

El funcionamiento de este periférico se divide en varios submódulos, los cuales se listan a continuación.

### Submodulo I2S

El submódulo principal del DAC es donde se describe la lógica combinacional y secuencial, se hace el llenado de memoria, se realiza la serialización de los datos que vienen del Software y se tienen las máquinas de estado.

#### Lógica combinacional

En la lógica combinacional del submodulo I2S se describen los pulsos carga de bit, buffer, los cuales se ven como "enables". El diagrama de bloques del periférico I2S se puede visualizar en la siguiente figura.

![Diagrama de Flujo](https://user-images.githubusercontent.com/50490584/61957585-34a12d00-af85-11e9-9f03-3b378b2a033c.png)


#### Lógica secuencial

Para la lógica secuencial se inicializan los contadores que dominan los relojes del bck y del scl, reiniciandolos cuando lleguen a 2*Divisor_bck y 2*Divisor_scl respectivamente. De manera secuencial se activan los bits de begin_save_ 1 o 2 dependiendo del selector de memoria "sel_mem". Este bit cambia de acuerdo a la reproducción del audio. Los datos que se reproducen provienen de dos memorias, mientras que en una se ejecuta la reproducción, en la otra se ejecuta el almacenamiento.


#### Memorias del submodulo I2S

Se instancian dos memorias de 32 bits de ancho por 44100 registros de profundidad. La idea principal de las memorias es que mientras que una esté recibiendo los datos provenientes del Software, la otra esté enviando los datos para serializarlos y reproducirlos. Cuando la reproducción consuma la mitad de datos de una memoria, la otra empieza el almacenamiento de datos.
Los puertos de control de la memoria son:

* **adr:** Puntero que indica la posición de lectura/escritura de la memoria, va de 0 a 44100.
* **dat_w:** Puerto en el que se escriben los datos, se ubican de acuerdo a **adr**.
* **dat_r:** Puerto del que se leen los datos, se obtienen de acuerdo a **adr**.
* **we:** Enable que habilita la escritura de la memoria.

#### Máquina de estados - i2s_mem_fsm: 

En la primera máquina de estados se lleva a cabo el proceso de guardar en las memorias. Si las lecturas están activas, se guardan los datos en la memoria que diga el selector de memoria. Esto se puede observar en el siguiente diagrama de estados. 

![FMS_1](https://user-images.githubusercontent.com/50490584/61930209-ba4fb900-af42-11e9-902d-798f16b4f6b5.png)

#### Máquina de estados - i2s_repro_fsm:

En la segunda máquina de estados se realiza la carga del shift register y su correspondiente serialización según el protocolo I2S del periférico. El diagrama se puede observar a continuación:

![FMS_2](https://user-images.githubusercontent.com/50490584/61930463-6abdbd00-af43-11e9-8cb7-d8b00887be18.png)

### Submodulo Clock

Para la comunicación del periférico se configuran los relojes bck y scl, que se ven reflejados en los pines físicos del DAC. El submódulo requiere de una señal sincrónica que funcione como contador, este se compara con divisor_bck y divisor_scl para cambiar de estado. El parámetro phase determina si el cambio de estado es de Alto a Bajo o viceversa.

# Mapa de memoria

En la siguiente figura se puede visualizar el mapa de memoria, donde cada color representa un periférico.

![](https://user-images.githubusercontent.com/50490584/61947628-51c90200-af6b-11e9-834a-d22c6de7465f.png)