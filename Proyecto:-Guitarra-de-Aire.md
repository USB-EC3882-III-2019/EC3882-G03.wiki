# Proyecto: Guitarra de Aire

 ## Objetivos


 * Diseñar una guitarra utilizando sensores, en específico un acelerómetro y un ultrasonido.
 * Crear un programa en Processing donde se pueda escuchar los diferentes acordes de una guitarra.
 * Utilizar el Micro-Controlador para cambiar entre una guitarra acústica y una eléctrica.

## Introducción

Una guitarra de Aire es un dispositivo que simula la función del instrumento pero sin tenerlo físicamente, es decir, a partir de ciertos componentes electrónicos se puede recrear el sonido que emite una guitarra acústica o eléctrica. 

### Diseño de la guitarra

Para lograr esto se hace empleo de un acelerómetro, el cual al detectar un movimiento este mide la aceleración, el cual será empleado para que a partir de un cierto valor el programa emita un sonido de guitarra; y por otro lado se encuentra el ultrasonido, un dispositivo que utilizaremos para cambiar los acordes de la guitarra de aire.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Introduccion.png)

### Acelerómetro

El acelerómetro a utilizar es el MMA1260 (1 solo eje), con tres conexiones disponibles: Vcc (5V), Tierra y Vout, que sera la señal enviada al protoboard. Con este dispositivo cada vez que se reciba un pulso, el programa va a emitir un sonido de la guitarra.

### Ultrasonido


El ultrasonido a utilizar es el SRF05, un dispositivo capaz de enviar una onda al espacio, para luego recibirla de vuelta una vez haya rebotado con algún objeto, y arroja como valor un pulso de duración proporcional a la distancia del objeto al que la onda ha colisionado. Para poder utilizar correctamente el ultrasonido, debemos enviarle un pulso por lo menos cada 30ms.
Para este pulso utilizaremos una onda PWMN de 50ms Definida en el codeWarrior, el cual es lo suficientemente amplio como para que el ultrasonido funcione.

La función del ultrasonido dentro de la guitarra de aire es hacer colisionar nuestra mano con la onda generada por este para definir el acorde que se va a utilizar. Dependera de la distancia a la que coloquemos nuestra mano el acorde que sonará

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Ultrasonido.jpg)


## Codificación en CodeWarrior
Para la codificación de este código se utilizó la misma base que en el osciloscopio: 
- En primer lugar para poder medir el valor del acelerometro, utilizamos el ADC de 12-bits que se uso en el proyecto anterior, y se define una variable "valor", un arreglo de 2 caracteres, para captar este valor.
+ insertar foto del ADC+

- Para el ultrasonido se definieron dos componentes: un pulso PWMN, el cual emite un pulso cada 50ms al Trigger. Con esta onda el ultrasonido podrá enviar una señal que sera recibida por el segundo componente, Capture, el cual tomara la anchura del dicha señal recibida, y la convertira a un valor de 10 bits, que sera guardado en otro arreglo de caracteres, definido como capture.
- Se define también un botón del DEMOQE para cambiar el tipo de guitarra a sonar, entre acústica o eléctrica. Para esto se define un bit D dentro del empaquetado que, al valer 1 la guitarra a sonar es eléctrica, y  al valer 0 es la acústica.
-Estos valores serán empaquetados y enviados por puerto serial al processing, lugar donde se realizará la segunda parte de este proyecto.

### Empaquetado 

Para el empaquetado de este proyecto se utiliza un protocolo muy similar al pasado.
![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Empaquetado.png)
Donde:
 - X son los bits correspondientes al ADC.
 - Y son los bits de la funcion capture.
 - D el bit del botón.

## Processing

### Desempaquetado

## Conclusion