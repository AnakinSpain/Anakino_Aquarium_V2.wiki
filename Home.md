====== Proyecto ======

En esta entrada quiero hacer una pequeña relación de los materiales que hacen falta para montarlo, aunque no está completa.
Con el controlador Anakin_aquarium_2  podrás controlar el acuario con una Placa Robotdyn.


===== Las opciones son =====

  * Encendido y apagado de luces les azul y blanca con efecto amanecer.
  * Control más exacto de la temperatura del agua.
  * Relleno automático de agua
  * Control de temporizadores como el de CO2, lampara UV o Aireador.
  * Sensor de pH de agua y corte de CO2 si está fuera de parámetros.
  * Supervisión de valores mediante aplicación web.
  * Aviso de alarmas en móvil.
  * Control del acuario mediante la app Blynk.
  * Control de bombas peristalticas.
  * Control de comedero.
  * Control de ventilador de refrigeración.
 

Estoy desarrollando una placa base PCB donde aparecerán todos los componentes integrados y sea solamente conectar y listo. De todos modos todavía queda un poco. Si alguien se anima a ayudar todo es bienvenido, ya que es todo código abierto para que el que quiera montarlo pueda hacerlo. Es un proyecto colaborativo.


===== Lista de la compra =====

  * Placa robotdyn Mega-wifi
  * IRF540
  * Reles
  * Pantalla oled
  * DTH22
  * Sensores de temperatura
  * Varios


==== Placa mega-wifi ====

Para eso cuento con una placa la ROBOTDYN MEGA-WIFI. 

![](http://www.atorcha.es/lib/exe/fetch.php/anakino_aquarium_v2:life-arduino-mega-and-esp8266-01.jpg?w=400&tok=7b050f)

![](http://www.atorcha.es/lib/exe/fetch.php/anakino_aquarium_v2:life-arduino-mega-and-esp8266-02.jpg?w=400&tok=53c3fd )


==== IRF540 ====

Tengo pensado usarlo para poder dimmear tanto la luz, como quizás los ventiladores que refrigerará el agua.


==== Reles ====

Se utilizan reles de 5v para controlar los diferentes componentes a 220v.


==== Pantalla oled ====

"1.3 inch IIC I2C Serial 128x64 OLED LCD Display White Screen" esta es la descripción de la pantalla oled que he comprado por Ebay.

Al ser conectada por I2C podemos ahorrar pines aunque con esta placa tenemos de sobra.

{{ :anakino_aquarium_v2:oled.jpg?400 |}}


===== DTH22 =====

Sensor de humedad y de temperatura, utilizado para conocer los parámetros de la habitación del acuario.


===== Sensores de temperatura =====

Utilizaremos dos sensores de temperatura sumergibles pensados, uno para controlar la temperatura del agua y para conocer la de la pantalla de iluminación por si fuera necesario controlar un refrigerador de la misma.

==== Componentes electrónicos ====

Resistencias de XX , condensadores de XX, transitores.

 