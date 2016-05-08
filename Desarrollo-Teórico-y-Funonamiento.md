<H1>Notas teóricas necesarias</H1>
<H2>Domótica</H2>
<p>
Se define domótica al conjunto de sistemas capaces de automatizar un inmueble (aportando servicios de gestión energética, seguridad, bienestar, comunicación y accesibilidad), los cuales, deben estar integrados por medio de redes interiores y/o exteriores de comunicación, cableadas o inalámbriacas, cuyo control goza de cierta ubicuidad desde dentro y fuera del recinto.<p>
<H2>Especificaciones Generales</H2>
<p>Los productos realizados por varios fabricantes pueden ser combinados entre sí, acarreando con esto la traquilidad de tener basto soporte de productos compatibles de cientos de empresa.<p>
<p>
Garantizar el mantenimiento y las amplificiones futuras de la instalación con productos de total continuidad en el mercado y en constante evolución.<p>
<H2>Arquitectura</H2>
<p>
La arquitectura, se define desde el punto de vista de dónde reside la inteligencia del sistema domótico.
Para este caso es centralizada, ya que un controlador central (en este caso el Rasberry Pi) decide el comportamiento de varios periféricos que a su vez procesan (si el controlador central se lo permite) la lectura de los sensores  para generar la acción de los actuadores.<p>
<p>
Existen otros tipos de arquitectura, sean distribuida y mixta.<p>
<H2>Topología</H2>
<p>
La topología se refiere a la forma en que está diseñada la red, sea físicamente o lógicamente.<p>
<p>
La topología empleada es estrella extendida, ya que del controlador central salen varios dispositivos (arduinos) que a su vez, de estos se despliega los sensores y actuadores.<p>
<p>
Otras topologías conocidas son estrella, anillo, bus, malla, árbol.<p>
<H1>Enlaces</H1>
<p>
Se refiere en la manera en que los componenetes están conectados entre sí.<p>
<p>
Una forma es por medio de <b>cableado</b>, por medio de: línea eléctrica, par trenzado, UTP. Además Inalámbrico, Óptico, Mixto.<p>
<H2>Protocolo</H2>
<p>
Un protocolo es un conjunto de reglas normalizadas para la representación, señalización, autentificación y detección de errores necesario para enviar información a través de un canal de comunicación.<p>
<H2>Diagrama Lógico</H2>
<p>
Indica los símbolos de los componentes bus utilizados y la conexión física (cableado) a la línea.<p>
<H2>Diagama Funcional</H2>
<p>
Muestra la conexión funcional entre cada componente y los efectos que produce sobre los demás.<p>
<H2>Bloques de Parámetros</H2>
<p>
Representan un resumen de componentes + aplicaciones + objetos de comunicación + parámetros.<p>
<H1>Funcionamiento</H1>
<p>El sistema se puede comportar de dos maneras: forma automáticamente o forma manual.<p>
<p>
Cuando es de forma manual, el sistema acepta la condición dada sin imporatar las condiciones del ambiente existentes, por ende las medidas de los sensores. Esto es, apagar o encender un actuador un tiempo indefinido hasta que el usuario lo halla especificado o cambie el estado.<p>
<p>
De manera automática, es importante conocer qué tan sensible se le dá los valores al sistema para que el actuador realice su acción.<p>
<p>
Para la iluminación, esta se encenderá si y sólo si, es de noche y se detecta movimiento dentro de la habitación. Con respecto a la ventilación, cuando la temperatura es mayor a la deseada y se apagará cuando la temperatura descienda. Con respecto a la cámara, esta toma una fotografía cuando el usuario así lo requiera.<p>