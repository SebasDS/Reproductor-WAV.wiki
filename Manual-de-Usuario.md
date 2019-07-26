# Descripción 

El proyecto corresponde a la implementación de un dispositivo reproductor de archivos de audio .wav, cuyo software se puede programar en lenguaje C. Su implementación está realizada en una tarjeta Nexys 4 utilizando el procesador LM32. Para la descripción de hardware se hizo uso de la herramienta Litex basada en Migen y sintetizadas en lenguaje Python, una herramienta bastante útil que permite la implementación del System On Chip de manera rápida. 

# Especificaciones

El proyecto esta diseñado para alojarse en una FPGA, principalmente Artyx7 de la Tarjeta Nexys 4, en la que podemos conectar nuestro modulo conversor digital-análogo (DAC) PCM5102 por medio de pines digitales. Este conversor tiene una salida de audio Estéreo por un conector Jack. La información que se le comunica al DAC debe ser controlada con el protocolo I2S, ademas se manejan salidas digital adicionales para controlar el filtro digital que posee la placa PCM en el puerto de Salida. El DAC trabaja con una Modulación de pulsos codificados (PCM), justamente la modulación en la que esta codificada la información de Audio en un archivo WAV. 

# Funcionamiento

El Reproductor de audio primero debe hacer una lectura de la información guardada en los archivos wav, estos archivos de audio deben estar en formato estéreo de 16 bits a una frecuencia de muestreo de 44100 Hz para su correcto funcionamiento. Parte de la compilación del programa incluye obtener la información relevante del archivo y almacenarla en una arreglo de datos que puedan ser leídos por el Software. Cabe recalcar que debido a que la codificación en PCM no tiene ningún tipo de compresión de datos, se requiere una memoria de tamaño considerable para poder cargar la totalidad de la información de un típico archivo de audio wav. Al tener la información disponible, solo resta inicializar los periféricos, enviando al periférico I2S la información de la frecuencia a la que saldrán los datos (1411 Kbps) y el tamaño en bits de cada muestra. 
Una vez inicializado el programa queda en espera, cuando se presiona el botón de "Play", el programa entra en un ciclo recurrente de envío de datos que se almacenan en una memoria ram cada segundo aproximadamente. Una vez la primer memoria este llena la reproducción toma lugar y por la salida del PCM5102 se debe escuchar el audio.

# Descripción del SoC

El System on Chip requiere de algunos periféricos para su funcionamiento, algunos son cargados directamente de la librería proporcionada por Litex a excepción del I2S, este último fue construido específicamente para este proyecto. Remítase al [Manual Técnico](https://github.com/SebasDS/Proyecto-Digital-2/wiki/Manual-T%C3%A9cnico) para ampliar la descripción interna del SoC y sus correspondientes periféricos. A continuación se introduce el uso de cada uno de ellos.

## UART
Este periférico tiene como función cargar el Software en la BIOS, la implementación es incluida automáticamente por Litex al usar el LM32 como procesador.

## Timer
Este periférico se encarga de hacer la temporización del programa, la cual se usa para hacer la interrupciones de espera en el procesamiento del Software. El periférico se añade desde la librería de Litex.

## GPIO - Botón y Configuración DAC
Este periférico se utiliza para la lectura del Botón que inicia la reproducción del Audio, se implementa a partir de la librería de Litex. 

También lo usamos para enviar señales constantes a los pines XMT, FMT, DMP y FLT del DAC PCM5102 para la configuración del Mute, formato (I2S), modulación de énfasis (desactivado) y Latencia respectivamente.

## I2S - Audio

Este periférico se usa como protocolo de comunicación para enviar los datos de audio hacia el DAC PCM5102. Es construido desde cero. Requiere como información de inicialización un divisor de frecuencia para los datos, 35 por defecto; un divisor de frecuencia para el filtro digital, 9 por defecto y un tamaño en bits por muestra, 16 por defecto.

![pcm5102](https://user-images.githubusercontent.com/50490584/61957873-d6287e80-af85-11e9-8f56-0ba7ce0eb4a5.jpg)

# Compilación del Software

## Procesamiento del archivo wav

Como primer paso se debe ubicar el archivo de audio wav que se quiera reproducir en la carpeta firmware, una vez allí por  consola se debe compilar el archivo song_load.py para que éste cree aquí mismo un archivo .h con el mismo nombre del audio .wav. Una vez se haya sintetizado el hardware, el nuevo archivo .h se debe colocar dentro de la carpeta build/software/include/. En el i2s.c se debe hacer el "include" del nuevo archivo creado.

`#include <name_audio.h>`

## Reproducción del Audio

Inicialmente se pone en espera el programa para que reciba el botón que inicia la reproducción "gpio_play". Cuando se presione el botón de Play, el software carga los registros de configuración de I2S y envía por GPIO las señales para configurar el funcionamiento del DAC. Típicamente en config_dac_out se debe escribir b1000, en este registro el bit más significativo se puede modificar en cualquier parte del programa para poner un Mute en la salida de audio del DAC. Posteriormente se procede a iniciar la carga de datos a la memoria del periférico I2S.

`void cargar_datos(){
  int j=0;
  i2s_Start_save_write(1);
  while(j<44099){
      //i2s_to_memory_write(song[frame]);
      i2s_to_memory_write(sen_1kHz_2c_16b[j%89]);
      i2s_r_en_write(1);
      j++;
      frame++;
  }
  printf("una memoria cargada\n");
  i2s_Start_save_write(0);
}`

La función `cargar_datos()` se encarga de poner la información en el registro to_memory para que el periférico los pueda leer. En el argumento de to_memory_write se debe poner el nombre del arreglo que almacena la información del wav en el archivo .h.
Una vez termina de cargar la primer memoria, podemos enviar un bit activo por `i2s_Play_write()` para inciar la reproducción.

Luego el  programa entra en un nuevo ciclo indefinido donde lee recurrentemente los registros begin_save_1 y begin_save_2 para cargar las memorias con la misma función `cargar_datos()`. Después de cada carga se debe esperar al menos un milisegundo con `wait_ms()` para evitar la recarga consecutiva de la misma memoria.


