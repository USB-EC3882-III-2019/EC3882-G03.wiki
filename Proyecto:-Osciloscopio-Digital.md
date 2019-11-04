# Proyecto – Osciloscopio  
### Objetivos
-	Construir un Osciloscopio Digital con 2 canales Analógicos y 2 Digitales, con un ancho de banda de 2KHz.
-	Utilizar un Micro-Controlador para obtener el patrón de una señal analógica, transformarla en digital y enviarla por puerto Serial.
-	Crear una Interfaz en Processing para recibir la señal y graficarla, con sus respectivas escalas de voltaje y tiempo.
 
## Primera parte: Micro-Controlador

Para esta parte del proyecto se configura el micro-controlador para que pueda recibir una señal, bien sea analógica o digital, y que a su vez sea capaz de enviarlo por comunicación Serial, para que la misma sea tratada por la interfaz gráfica. Por lo tanto la señal recibida por el micro-controlador debe estar bien acondicionada y dentro del rango de voltaje adecuado para que pueda ser captada, sin causar mayores daños al dispositivo.

## Sistema de Acondicionamiento de señales

### Fuente Reguladora 

Primeramente, se debe diseñar un regulador de voltaje, de modo que a la hora de trabajar con el micro procesador, el voltaje de entrada este regulada entre 3V y 5V

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Fuente%20Reguladora.jpg)

Realizamos la simulación en multisim, y el circuito mantiene una salida de 5V cuando la entrada esta entre los 6.5V y 26V.
Ahora usando los componentes de la bolsa 2, realizamos el montaje en el protoboard, y la medición en el voltimetro, a una entrada de V= 7.7V fue de 4.9V.

### Circuito de Protección

Se realizará el circuito de adquisición y de protección para el osciloscopio 

Para entrada analógica:

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Circuito%20de%20Proteccion%201.png)

Para entrada digital:

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Circuito%20de%20Proteccion%202.png)

Para esto se usaran todos los materiales de la bolsa 1

Realizamos una prueba colocando una señal del generador de funciones de un voltaje pico a pico 2 V mas un voltaje DC de entrada de 1.5, en donde teóricamente debería dar 4 V sin Zener y 3.92 con Zener (debido a que le cae un voltaje de 80 mV) . Al colocar la entrada practica, la entrada da un voltaje de 3.44 V y la salida de 1.6 V.

Seguido a esto utilizamos el puerto TTL/CMOS para probar la entrada digital, y en efecto la salida de los canales muestra una negación, tal y como se esperaba.

Y de esta manera queda entonces el circuito armado como se muestra en la foto

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Protoboard.jpg)

### Configuración del Micro-Controlador (MC9S08QE128)

Nuestras señales de entrada consisten en:
-	Dos canales analógicos de 12-bits cada uno, un total de 24-bits
-	Dos canales digitales, de 1 bit cada uno, dando la suma de 2-bits.
-	La suma total de los bits a leer va a ser de 26-bits.
-	El programa utilizado para realizar la configuración es CodeWarrior, utilizando la configuración de Processor Expert. Una vez realizado el acondicionamiento de la señal de entrada, necesitamos definir los puertos a los cuales el micro-controlador captará la señal de entrada. En la figura se muestran los puertos disponibles para ser utilizados. En nuestra configuración utilizamos los puertos **PTF0** y **PTF1** para los canales analógicos, y los puertos **PTD7** y **PTC7** para los canales digitales.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/configuracion%20de%20pines%20DEMOQE.jpg)

   Dentro del CodeWarrior se definen tres componentes que utilizarán estos puertos para realizar la lectura de la señal.
-	Se definen dos componentes de 1 bit, llamados D1 y D2, correspondientes a los canales digitales 1 y 2, respectivamente. Cada bit está configurado de tal forma que reciban la señal digital, colocados como input.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/puerto%20digital%201.png)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/puerto%20digital%202.jpg)

-	Para los canales analógicos utilizamos el **ADC**, el cual consiste de dos canales de 12-bits, correspondientes a los dos canales a medir, utilizando los puertos **PTF0** y **PTF1**.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/adc.png)

Antes de entrar en detalle sobre el código en CodeWarrior hay que aclarar la forma en la que la data será enviada por puerto serial. Este puerto envía únicamente valores en bytes a otros dispositivos, y puesto que los canales analógicos son de 12 bits, es necesario segmentar esta información en 8 bits, esto incluye a su vez ambos canales digitales.

### Empaquetado de la información

Utilizaremos un protocolo de 5 bytes para poder enviar la data al processing. Llamaremos al empaquetado B[5]

B[0]		B[1]		B[2]		B[3]		B[4]
00000000	00000000	00000000	00000000	00000000

Nuestro protocolo deberá finalizar con el siguiente empaquetado

B[0]		B[1]		B[2]		B[3]		B[4]
11111111	000DXXXX	XXXXXXXX	000VYYYY	YYYYYYYY
	
En donde:        
                                                                                                                                           
D= Data digital 1

V= Data digital 2

X= Canal 1	Y= Canal 2

En el byte B[1] estarán los bits (11-8) del Canal 1, mientras que en B[2] estaran los otros 8 bits del canal 1 (los 8 menos significativos). Lo mismo ocurrirá para los bytes B[3] y B[4]. Los digitales irán en la posición 5 (es decir, el bit 5) de B[1] y B[3].

**Byte B[0]**

Para este nos interesa mostrar solamente puros 1, o 0xFF o el numero 255 (0b11111111). Para lograr esto realizamos una operación OR con el byte B[0] y el bit 0b11111111.

B[0] |= 0b11111111  >>> que es equivalente a >>>> B[0]= B[0] | 0b11111111;

**Byte B[1]**

Para este byte debemos ver  0 0 0  D X X X X, donde D  es el digital 1 y X los ultimos 4 bits de la medicion del canal 1. EL carácter Valor[1] posee los datos que requerimos del canal 1, por lo que debemos realizar una operación OR para agregarlos a B[1].

B[1] |= Valor[1]

Luego debemos añadirle el digital D. puesto que este valor es un número entre 0 o 1, podemos utilizar un Condicional para realizar esto.

**Si el digital D1 posee un valor igual 1**, realizamos un OR con el B[1] y con un byte que tenga un 1 en el bit 5  (es decir, 0b00010000), de esta forma se agregara ese 1 al valor del B[1] en la 5ta posición.

**En caso de que el valor sea 0** no se realiza ninguna operación.

**Byte B[2]**

Para este byte, el Valor[0] Tiene la informacion que queremos colocar aquí, por lo que directamente realizaremos un OR con B[2]

B[2] |= Valor[0]

Para los bytes  **B[3]** y **B[4]** se realizaran las mismas operaciones, utilizando Valor2.

### Codificación del Demoqe

Variables utilizadas:
-	**Medir:** Esta variable representa nuestro flag, la cual limitará al micro-controlador a medir con una frecuencia de 2Khz (es decir, cada 500us). En el evento del temporizador esta variable valdra 1 cada vez que pasen 500us, mientras que dentro del código en general, una vez activada la flag y luego de medir las señales, esta variable se ajustara en 0 nuevamente.
-	**Valor y Valor2:** Arreglos de dos caracteres que se usaran para almacenar los valores medidos de los canales analógicos.
-	**B[5]:** Arreglo de Bytes empaquetados para ser enviados por comunicación serial.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/mainc1.png)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/mainc2.png)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/mainc3.jpg)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/mainc4.png)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/event.jpg)

## Segunda Parte: Interfaz Gráfica

La segunda parte del proyecto consiste en captar la señal enviada por el micro-controlador a través de comunicación serial y procesarla de tal forma de poder observar el funcionamiento de un osciloscopio digital. Para esta interfaz gráfica utilizamos el programa Processing 3.0.

**Codificación de la Interfaz gráfica**

Para este código se consideraron las siguientes funciones:

a)	**Lectura de la entrada Serial:** Como primera función primordial de nuestra codificación se tiene la lectura de la data recibida por el puerto serial utilizando la función serialEvent. Esta función se activará cada vez que el puerto serial esté habilitado, de forma tal que es importante mantener siempre el micro-controlador conectado, en caso contrario el sistema no realizará la gráfica de la señal.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/entrada%20serial.png)

El funcionamiento de esta función es bastante sencillo. Cada vez que el puerto serial pueda recibir una data, realizara un pequeño ciclo leyendo el primer byte, hasta que consiga el encabezado, colocado en nuestro caso como un byte  lleno de números 1 (o el número 255, en decimal). La función de este ciclo es orientar la lectura serial para no alterar la gráfica. Una vez leído el encabezado procederá a leer los próximos 4 bytes y almacenarlos en el arreglo de bytes “leer”, que serán utilizados más adelante

b)	**Función Desempaquetado:** Esta función se encargará de organizar los bytes recibidos en cada uno de las variables correspondientes a los 4 canales a graficar. Los bytes recibidos vendrán en el siguiente orden:

11111111  000D1**XXXX**   **XXXXXXXX**   000D2**YYY**   **YYYYYYYY**

  Leer[0]	  Leer[1]	   Leer[2]	  Leer[3]	  Leer[4]

En donde D1 y D2 corresponden a los canales digitales 1 y 2, respectivamente, además de:

**X**= Bits del Canal analógico 1. Leer[1] Tendra los bits (11-8), y Leer[2] los bits (7-0)

**Y**= Bits del Canal analógico 2. Leer[3] Tendra los bits (11-8), y Leer[4] los bits (7-0)

Para esta función se definen cuatro variables:

Int Ch1[ ];
Int Ch2[ ];
Int D1[ ];
Int D2[ ];

Estas variables son las encargadas de almacenar los cuatro canales que se van a graficar. Ch1 y Ch2 tendran los 12-bits correspondientes a los canales analógicos, mientras que D1 y D2 valdrán 1 bit, para los Canales digitales. A su vez definimos una variable auxiliar Aux[ ] que nos ayudará a realizar el movimiento de bits.

	Una vez entendido esto, procedemos a su codificación. Para los canales analógicos se realizaran los siguientes pasos:

-	Se tomará una de los auxiliares y se almacenara la data correspondiente a los cuatro últimos bits de Leer[1] (Leer[3] para el canal analógico 2). Para esto decimos que Aux[0] = Leer[1] & byte(15) (Leer[3] para el canal analógico 2). Esta operación AND se realiza para poder filtrar únicamente los últimos 4 bits del byte leer, de tal forma de solamente almacenar en el auxiliar los bits correspondientes a los canales analógicos

-	Se mueven estos 4 bits a la parte superior del int, ya que constituyen los más significativos de los 12 bits que se almacenaran. Para rodarlos hacemos Aux[0]= Aux[0] << 8.

-	En el segundo auxiliar guardamos los últimos 8 bits de cada canal. Para eso Aux[1]= Leer[2] (Leer[4] para el canal analógico 2). **Nota:** durante la ejecución de esta función se observó que este segundo auxiliar no inicializa en cero, y a la hora de realizar esta operación, el numero observado no corresponde a lo que se encuentra en el byte “Leer”. Por lo tanto esta ejecución se modificó y se obtiene que:
Aux[1] = Leer[2] & 255. Esta operación se realiza para nuevamente filtrar únicamente los valores correspondientes a lo que queremos graficar.

Con estos pasos obtenemos el Desempaquetado para ambos canales analógicos.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/desempaquetado.png)

Para los canales digitales, se toma únicamente el bit correspondiente a D1, y para el segundo canal digital se toma D2. Para esto Aux[0]= Leer[1] & byte(16). Con esto realizamos una compuerta AND con el byte 00010000, por lo que se tomará únicamente el valor de D1 (para D2 se usa Leer[3]).

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/asignacion%20de%20canales.png)

Ya una vez organizado cada canal, se guardaran en sus correspondientes variables, y mediante una iteración con un numero de repeticiones igual a la medida en X de la pantalla, se guardaran todos los puntos necesarios para poder observar la gráfica en el osciloscopio.

c)	**Dibujado del Osciloscopio:** Abarca el 70% de la codificación del osciloscopio, pero no es muy relevante en términos de aprendizaje para este proyecto. Sin embargo es importante mencionar el diseño de la interfaz gráfica utilizada. 

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/osciloscopio%20ejemplo.png)

Este osciloscopio consiste en:
-	Una pantalla de dimensiones 800x600, con una división por cuadros cada 100 coordenadas.
-	Cuatro canales para mostrar, correspondiente a los dos canales analógicos y a los digitales.
-	Escala de Voltaje por división de 0.5 V/div, 1 V/div, 2 V/div y 5V/div para cada canal
-	Escala en el tiempo desde 50ms hasta 500us.
-	LEDs para mostrar la ubicación actual en cada escala. 

## Resultados

### Analogico

100 Hz 

Para este caso se mostrara que funcionan ambos canales, se puede ver que las escalas y el tiempo de muestreo concuerdan

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20osciloscipio%20digital/Canal%201%20100%20Hz.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20osciloscipio%20digital/Canal%202%20100%20Hz.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20Osciloscopio/100%20Hz.jpg)

200 Hz

Para esta frencuencia, no hay ningun problema en el muestreo

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20osciloscipio%20digital/Canal%202%20200%20Hz.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20Osciloscopio/200%20Hz.jpg)

500 Hz

Ya a partir de esta frecuencia, sucede el efecto de la envolvente, que es cuando se superponen las ondas

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20osciloscipio%20digital/Canal%202%20500%20Hz.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20Osciloscopio/500%20Hz.jpg)

1000 Hz

A partir de aca, el efecto de la envolvente se puede notar claramente, donde a una escala mayor, se nota como se superponen las ondas

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20osciloscipio%20digital/Canal%202%201000%20Hz.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20Osciloscopio/1%20Khz%20-%2050mS.jpg)

1000 Hz con 500 uS

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20osciloscipio%20digital/Canal%202%201000%20Hz%20con%20500us.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20osciloscipio%20digital/Canal%202%201000%20Hz%20con%20500us%202.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20Osciloscopio/1%20Khz%20-%20250%20uS.jpg)

2000 Hz

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20osciloscipio%20digital/Canal%202%202000%20Hz.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20Osciloscopio/2%20Khz%20-%20250uS.jpg)

### Digital 

En la captacion digital, se demuestra que las escalas estan correctas y el tiempo de muestreo tambien

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20osciloscipio%20digital/Canal%203.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20osciloscipio%20digital/Canal%204.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Imagenes%20Osciloscopio/Digital.jpg)

## Conclusion

### EL proyecto fue todo un exito
