# Proyecto: Guitarra de Aire

 ## Objetivos


 * Diseñar una guitarra utilizando sensores, en específico un acelerómetro y un ultrasonido.
 * Crear un programa en Processing donde se pueda escuchar los diferentes acordes de una guitarra.
 * Utilizar el Micro-Controlador para cambiar entre un bajo y una eléctrica.

## Introducción

Una guitarra de Aire es un dispositivo que simula la función del instrumento pero sin tenerlo físicamente, es decir, a partir de ciertos componentes electrónicos se puede recrear el sonido que emite una guitarra eléctrica o un bajo. 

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

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/main%20CW.JPG)

- Para el ultrasonido se definieron dos componentes: un pulso PWMN, el cual emite un pulso cada 50ms al Trigger. Con esta onda el ultrasonido podrá enviar una señal que sera recibida por el segundo componente, Capture, el cual tomara la anchura del dicha señal recibida, y la convertira a un valor de 10 bits, que sera guardado en otro arreglo de caracteres, definido como capture.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/PWM%20Caracteristicas.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/void%20capture.JPG)

- Se define también un botón del DEMOQE para cambiar el tipo de guitarra a sonar, entre el bajo o la guitarra eléctrica. Para esto se define un KBI, que al ser utilizado, cambiará el valor del bit boton.
-Estos valores serán empaquetados y enviados por puerto serial al processing, lugar donde se realizará la segunda parte de este proyecto.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/KBI%20event.JPG)

### Empaquetado 

Para el empaquetado de este proyecto se utiliza un protocolo muy similar al pasado.
![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Empaquetado.png)
Donde:
 - X son los bits correspondientes al ADC.
 - Y son los bits de la funcion capture.
 - D el bit del botón.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/empaquetado%20CW.JPG)

## Processing
La codificación de processing esta segmentado en tres secciones: Asignación de los sonidos, Desempaquetado y lectura de las señales correspondientes al ultrasonido y acelerómetro.

### Asignación de los sonidos

Los sonidos a emplear para cada guitarra corresponden a dos canciones definidas:
 - Para el bajo, se definieron 5 tonos de la canción Seven Nation Army - The White Stripes. 
 - Para la guitarra eléctrica, se definen 5 tonos de la canción Smoke in the World
![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/Soundfile%201.JPG)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/Soundfile%202.JPG)

### Desempaquetado
 - Asignamos los 12 bits del Canal ADC en una variable ACEL, que representa los valores del acelerometro
 - El bit del boton lo colocamos en un booleano j, que será el que permita cambiar entre el bajo y la guitarra eléctrica.
 - los bits Y son asignados al Ultrasonido, que medira la salida obtenida por el sensor.

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/Desempaquetado%20Guitarra%20aire.JPG)

### Procedimiento
 El booleano j, cuando valga 0, colocaremos los sonidos del bajo. En cambio cuando valga 16, colocamos la guitarra eléctrica.
Los valores del ultrasonido estan divididos por escalas, y dependiendo de donde este localizado, se reproducira uno de los 5 sonidos asociados a cada guitarra.
 De la variable ACEL, a partir de un valor estimado (para nuestro caso, 1900), el programa va a emitir el sonido de la guitarra.


![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/void%20acel1.JPG)


![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/void%20acel2.JPG)

## Resultados

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/IMG_20191209_124903.jpg)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/IMG_20191209_124908.jpg)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/IMG_20191209_124915.jpg)

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/IMG_20191209_124924.jpg)

[Descargar video del funcionamiento del acelerometro y ultrasonido](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Guitarra/VID_20920205_222346_621.mp4)

## Conclusión

El proyecto fue satisfactorio, tuvimos aprendizaje del funcionamiento de los sensores, asi como mayor conocimiento del sistema micro-controlador DEMOQE. Dichos conocimientos seran de utilidad para futuros proyectos. Gracias por pasar por nuestra GIT HUB.

Julio Barrios 14-10078
Jacobo Rosales 14-10982