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
Byte B[0]
Para este nos interesa mostrar solamente puros 1, o 0xFF o el numero 255 (0b11111111). Para lograr esto realizamos una operación OR con el byte B[0] y el bit 0b11111111.
B[0] |= 0b11111111  >>> que es equivalente a >>>> B[0]= B[0] | 0b11111111;
Byte B[1]
Para este byte debemos ver  0 0 0  D X X X X, donde D  es el digital 1 y X los ultimos 4 bits de la medicion del canal 1. EL carácter Valor[1] posee los datos que requerimos del canal 1, por lo que debemos realizar una operación OR para agregarlos a B[1].
B[1] |= Valor[1]
Luego debemos añadirle el digital D. puesto que este valor es un número entre 0 o 1, podemos utilizar un Condicional para realizar esto
Si el digital D1 posee un valor igual 1, realizamos un OR con el B[1] y con un byte que tenga un 1 en el bit 5  (es decir, 0b00010000), de esta forma se agregara ese 1 al valor del B[1] en la 5ta posición.
En caso de que el valor sea 0 no se realiza ninguna operación.
Byte B[2]
Para este byte, el Valor[0] Tiene la informacion que queremos colocar aquí, por lo que directamente realizaremos un OR con B[2]
B[2] |= Valor[0]

Para los bytes  B[3] y B[4] se realizaran las mismas operaciones, utilizando Valor2.

Codificación del Demoqe
Variables utilizadas:
-	Medir: Esta variable representa nuestro flag, la cual limitará al micro-controlador a medir con una frecuencia de 2Khz (es decir, cada 500us). En el evento del temporizador esta variable valdra 1 cada vez que pasen 500us, mientras que dentro del código en general, una vez activada la flag y luego de medir las señales, esta variable se ajustara en 0 nuevamente.
-	Valor y Valor2: Arreglos de dos caracteres que se usaran para almacenar los valores medidos de los canales analógicos.
-	B[5]: Arreglo de Bytes empaquetados para ser enviados por comunicación serial.
