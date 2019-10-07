# EC3882 - Laboratorio de Proyectos 2 
   ##  Proyecto A
   Se desea realizar un osciloscopio utilizando un sistema de adquisición de señales analógicas, que posteriormente serán procesados por un microcontrolador, y seguido a esto se visualizara en una interfaz gráfica.

### Objetivos
 - Construir el sistema de adquisición 
 - Procesar la señal analógica en el micro-controlador
 - Recibir y graficar la entrada serial en la interfaz gráfica para poder observar las señales

### Materiales
 - MC9S08QE128: Micro-Controlador junto con la plataforma DEMOQE128. Viene junto con: Cable USB, Cable Serial

  ![](https://raw.githubusercontent.com/USB-EC3882-III-2019/EC3882-G03/master/docs/Micro-Controlador.jpg)
 - Componentes
      - Bolsa 1. (Con sus las mediciones de las resistencias, se colocan de arriba hacia abajo en el protoboard para no confundir unos con los otro):
           - Resistencia 4x15 KOhm 5% 
             - 15,95 KOhm
             - 15,8 KOhm
             - 15,94 KOhm
             - 16 KOhm    
           - Capacitor  2x10 uF
           - Resistencia 4x200 Ohm 1%  
             - 21,4 KOhm
             - 22 KOhm
             - 22 KOhm
             - 22 KOhm        
           - Zener (x4)
           - Resistencia 4x22 KOhm 5%   
             - 200 Ohm
             - 200 Ohm
             - 201 Ohm
             - 200 Ohm       
           - HD74SO4P
           - LM324
         

  ![](https://raw.githubusercontent.com/USB-EC3882-III-2019/EC3882-G03/master/docs/Componentes%201.jpg)
      - Bolsa 2.
           - LED Verde                       
           - Capacitor  100uF
           - Diodo N5819                    
           - Capacitor   10uF 50V
           - Resistencia 330   Ohm 5% 
             -Medidad : 326 Ohm       
           - LM294OCT
           - Resistencia
   ![](https://raw.githubusercontent.com/USB-EC3882-III-2019/EC3882-G03/master/docs/Componentes%202.jpg)

### Planteamiento del Problema

Para el montaje del osciloscopio se presenta el siguiente diagrama 

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Diagrama.JPG)

### Sistema de adquisición de señales

![](https://github.com/USB-EC3882-III-2019/EC3882-G03/blob/master/docs/Sistema%20de%20adquisicion%20de%20se%C3%B1ales.JPG)

### Firmware inicial

Para familiarizarse con el microcontrolador DEMOQE realizamos un codigo prueba en el Codewarrior, donde en este caso realizamos un codigo simple en donde un led (especificamente el puerto PTC0) se prende y apaga al presionar un boton (puerto PTA2) y el led siguiente (PTC1) tiene intervalos de apagado y prendido

[Firmware](https://github.com/USB-EC3882-III-2019/EC3882-G03/tree/master/firmware/Anteproyecto%201)

## Sistema de acondicionamiento de canales
El montaje a realizar consta de cuatro canales: dos analógicos y dos digitales.
