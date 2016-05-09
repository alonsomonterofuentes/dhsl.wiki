<img src=https://github.com/alonsomonterofuentes/dhsl/blob/master/logo.png width="150px" height="100px "style="float:Right";>
<h1>Domótica con Herramientas de Software Libre</h1>
<h2> Integrantes </h2>
<ul>
<li>Alonso Montero Fuentes
<li>Brian Morera Madriz
<li>Isaac Eduardo Gómez Sánchez
</ul>
<h2>Introducción</h2>
Un proyecto con el fin de desarrollar un sistema de domótica de bajo costo y a la vez bajo la modalidad DIY(hágalo usted mismo), utilizando herramientas de software libre. En este proyecto se implementa un sistema de domótica  de bajo coste que permite al usuario tener control manual de diversos actuadores a través de un menú único. Para este propósito se emplearon microcontroladores Arduino, los cuales trabajan autónomamente empleando sensores y actuadores para su funcionamiento. Dicha autonomía fue posible gracias a la programación que se le implementó al microcontrolador, empleando el ambiente de desarrollo integrado proporcionado por Arduino. Además se emplea una unidad central de procesamiento, conformada por un Raspberri Pi, la cual permite implementar el control manual.

En esta ocasión se emplean dos Arduinos que tienen adjudicada, cada uno, una funcionalidad específica. En uno de ellos se implementa un sistema que encienda o apague un LED de acuerdo a la lectura de un sensor ultrasónica, mientras que en el otro se implementa un sistema que controla el movimiento de un motor de acuerdo a la lectura de un termistor. Cada uno de estos sistemas de control se conecta al Raspberri Pi, el cual se programa para presentar un menú que permita al usuario imponer su orden sobre la acción que ya hubiera decidido el Arduino. Dicho menú presenta la posibilidad de encender o apagar cada actuador, así como de varia la sensibilidad previamente programada de cada sensor.

