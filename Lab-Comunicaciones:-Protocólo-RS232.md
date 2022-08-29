Grupo  

Edgar Delgadillo,>
Laura Pineda,
Juan Vargas, 
Sebastián Pérez.
***
Resumen - Para este informe, se realizó un programa donde se lograba configurar la la comunicación entre un sistema embebido y un computador por RS232 donde se interactuaba dando clic a la pantalla del computador y este fuera capaz de permitir la lectura continua del valor de la variable de acuerdo al botón seleccionado. En uno de los botones se tiene el ajuste personalizado y debe actualizar las 3 variables de una vez.

Palabras clave -Sensor, Comunicación, transmisión de datos,  Portátil  y procesamiento de información.

Abstract  - For this report, a program was developed to configure the communication between an embedded system and a computer via RS232 where the user could interact by clicking on the computer screen and the computer was able to allow the continuous reading of the value of the variable according to the selected button. One of the buttons has the custom setting and should update all 3 variables at once.

Keywords -Sensor, Communication, data transmission, Portable and information processing.

***
I.	INTRODUCCIÓN 
Se presentan en diversos protocolos de comunicación por ejemplo, existen muchos protocolos al establecer una conexión a internet y según el tipo que    
se necesite establecer, dichos protocolos van a variar. Además, la comunicación a internet no es el único tipo de comunicación cuando hablamos de transmisión de datos e intercambio de mensajes en redes. En todos los casos, los protocolos de red definen las características de la conexión.
A diario usamos los diferentes tipos de protocolos de comunicación para la transmisión de datos, desde enviar un correo hasta escuchar música online.

***
II. 	Objetivos
Desarrollar un protocolo que permita la comunicación entre dos sistemas para intercambiar datos de manera ordenada entre un computador y un sistema embebido.
Analizar cada línea de código y cumplir con el protocolo RS232.
Determinar la interfaz correcta para enviar y recibir la transmisión de datos

***
 III. 	Marco Teórico
Dentro del concepto de telecomunicaciones podemos hallar hoy en día numerosas desde la radio, televisión, telefonía,  hasta la radionavegación, GPS y telemetría.[3]
Hablemos de los sistemas dotados:
Un emisor: Que codifica y transmite la señal mediante distintos medios o canales.
Uno o más receptores. Que reciben y decodifican la señal, donde se pueda a su vez (o no) servir de emisores, Repetidores, enrutadores y conmutadores. Son aparatos diseñados para intensificar, modificar, canalizar o repetir la señal enviada por el emisor.

Los protocolos para la transmisión de datos en internet más importantes son TCP (Protocolo de Control de Transmisión) e IP (Protocolo de Internet). De manera conjunta (TCP/IP) podemos enlazar los dispositivos que acceden a la red, algunos otros protocolos de comunicación asociados a internet son POP, SMTP y HTTP. [1]
Protocolos de seguridad de red: implementan la seguridad en las comunicaciones de red entre servidores, incluye HTTPS, SSL y SFTP.
Protocolos de gestión de red: proporcionan mantenimiento y gobierno de red, incluyen SNMP e ICMP.
El modelo OSI (Open System Interconnection) organiza conceptualmente a las familias de protocolos de red en capas de red específicas. Este Sistema de Interconexión Abierto tiene por objetivo establecer un contexto en el cual basar las arquitecturas de comunicación entre diferentes sistemas.[2]
¿Qué es el protocolo RS232? 
La especificación formal del protocolo RS232 lo define como una interfaz de transmisión de datos binarios en serie entre el equipo DTE y el equipo DCE. Un DTE o equipo de terminal de datos, como un ordenador, se encuentra en un extremo de la conexión serie RS232. El equipo de comunicación de datos (DCE), como un módem, se encuentra en el otro extremo de la conexión. 

![](https://www.serial-port-monitor.org/images/upload/articles/products/spm/rs232/1.jpg)

Fig.[1] Comunicación Fuente: www.concepto.de/canal-de-comunicacion

Este diagrama muestra la conexión entre un DTE RS232 (ordenador) y un DCE RS232 (módem). En el ejemplo, el DTE envía datos binarios "11011101" al DCE y el DCE transmite la secuencia binaria "11010101" al dispositivo DTE. RS232 define los estándares eléctricos, los modos operativos, los niveles de voltaje comunes y la cantidad de bits que se transfieren entre un DTE y un DCE.[3]

***
VI. 	Procedimiento y Materiales 
Para la Práctica se utilizaron los siguientes materiales:

El grupo de trabajo debe desarrollar un protocolo que permita la comunicación entre un sistema embebido y un computador por RS232. De acuerdo a lo ilustrado en la figura.

![image](https://user-images.githubusercontent.com/111610135/185704119-a3fa4eae-dd38-4675-9b16-2457192d9394.png)

Fig.[2]. Ejercicio Fuente: Guía
1. La manifestación del museo fue gracias a la empresa llamada Telecom una empresa estatal colombiana de [telecomunicaciones](https://es.wikipedia.org/wiki/Telecomunicaci%C3%B3n) creada en [1947](https://es.wikipedia.org/wiki/1947) como consecuencia de la nacionalización de la telecomunicación.

El protocolo debe permitir la lectura continua del valor de la variable de acuerdo al botón seleccionado (B1, B2, B3 y B4). Cuando se seleccione el botón B4, se debe actualizar las tres variables continuamente. Para acceder a los botones, es necesario desarrollar una interfaz gráfica en Python que permita hacer la selección y visualización de cada una de las variables de acuerdo a su correspondiente botón. Los sensores deben ser análogos y de elección de grupo de trabajo. En el mismo sentido, el sistema embebido debe ser seleccionado de acuerdo al criterio de diseño de los proponentes.

***
Análisis y Resultados
Se realiza el siguiente montaje reteniendo los sensores a utilizar el potenciómetro, Sharp y el de temperatura:

![image](https://user-images.githubusercontent.com/111610135/186976325-2537764a-3a8c-4fa5-8a74-ce0df393aa91.png)
Fig.[3]. Montaje real

Mediante el protocolo de comunicación RS232 se realiza la transferencia de datos de los sensores; de temperatura, ángulo y posición, enviando de esta forma los datos leídos por Arduino a una interfaz grafica en Matlab utilizando el puerto serial para tal comunicación.
Se parametrizo el sensor Sharp se hace la lectura del voltaje y se multiplica por el numero de bits que maneja el adc del Arduino, en seguida se configura la caracterización del potenciómetro para la visualización del valor del ángulo mediante la ecuación para su correcto funcionamiento multiplicando el valor que nos entrega la salida del potenciómetro por cien y se divide por el numero de bits que maneja el adc del Arduino. Se realiza el diagrama de tal forma que se logre a hacer las comunicaciones propuestas en la guía:
Programación y Gui Implementada: git@github.com:laupin/Laboratorio-Comunicaci-n.git
 

![WhatsApp Image 2022-08-18 at 8 59 52 PM](https://user-images.githubusercontent.com/111610135/186963686-6392af89-6be5-4372-8682-778222f5d0c0.jpeg)
Fig.[2]. Diagrama de comunicación

Se realizo la comunicación serial desde Arduino a Matlab cumpliendo con el requisito de de los tres botones en la interfaz serial cuando se interacciona con cada botón debe mostrar el valor de los datos a comunicar, y por ultimo se añadió un botón para la apertura de los datos y otro botón para el cierre de transmisión de datos, como lo veremos en la siguiente foto:




***

IV.	Conclusiones 
Se logro cumplir con los requerimientos de la interfaz con la interacción de los botones aunque se encontraron algunos percances con la transmisión de datos ya que al comunicar Arduino a Matlab se logra conectarse mediante el protocolo RS232 pero no lo identifica teniendo estos problemas se realiza la demostración de los datos y demostrando los diferentes valores de cada sensor en el graficador de Arduino, gracias a ello podemos identificar la importancia de implementar funciones que nos faciliten el proceso de la transmisión de datos que logre recibir y enviar.


Las Telecomunicaciones siempre han merecido elogios y acortado distancias en el avance de los oficios que el hombre está desempeñando en la tierra y en el espacio. De manera sencilla, las telecomunicaciones son una forma de comunicación electrónica a distancia, que satisface las necesidades de enlace rápido que requiere el mundo para la solución de sus infinitos problemas y la entrega oportuna del conocimiento de la ciencia y sus novedades.


***
