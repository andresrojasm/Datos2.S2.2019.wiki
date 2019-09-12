<h3>Que es el Sistema Operativo (SO)?</h3>

<li>Es un software.</li>

<li>Se encuentra por encima del Hardware en la jerarquia.</li>

<li>Provee un API para que los desarrolladores abstraigan recursos.</li>

<li>Gestiona todos los recursos de la maquina.</li>

<h3>Cuales son las principales funciones del SO?</h3>

<li>Gestion de procesos.</li>

<li>Gestion de memoria.</li>

>El <i>memory manager<i> es la parte del SO que maneja la memoria

<li>Gestion de I/O (Entradas/Salidas)</li>

***

<h3>Tipos de abstracciones de memoria</h3>

<li>Sin Abstraccion.</li>

<ul>

<dl>

<dt>Swap:</dt>

<dd>Consiste en que, a demanda, se pasaba el programa que se estaba ejecutando actualmente a memoria secundaria y se traia el programa que se estaba solicitando a memoria principal para ejecutarlo, esto tenia un alto costo ya que los tiempos de escritura y lectura de memoria secundaria son (generalmente) muy lentos.</dd> 

<dt>Static Relocation:</dt>

<dd>Si habia espacio suficiente en memoria princpipal para poner 2 programas, el segundo se colocaba donde el primero terminaba, luego se le sumaban a todas las direcciones del segundo programa la posicion donde este iniciaba para que no existieran problemas al hacer llamadas y se buscaran en el primer programa (ya que todo programa asume que inicia en la posicion 0).</dd>

</dl>

</ul>

<li>Espacio de dirreciones</li>
 
<ul>

<dl>

<dt>Dynamic Relocation:</dt>

<dd>Este cuenta con registros <b><i>base y limite</i></b>; el primero es el numero donde inicia el programa en memoria principal y el segundo es el numero donde termina el programa, lo que se hace es que cada vez que se ejecuta una instruccion se le sumaba el registro base y checkeaba que no se saliera del registro limite y luego se procedia con la instruccion. Por lo tanto ya no se tenia que gastar tiempo y recursos recalculanto a todo el programa como se hacia anteriormente con <i>static relocation</i>.</dd> 

</dl>

</ul>

>Para los casos anteriores era obligatorio cargar todo el programa, que se iba a utilizar, en memoria primcipal.

<li>Memoria virtual</li>

<b>Vocabulario:</b>

<ul>
El programa se divide en paginas de las cuales solo algunas son cargadas a memoria para poder ejecutar el programa, el resto se quedan en disco. Cuando se hace referencia a una pagina el CPU interactua con el MMU Para obtener la informacion de esta pagina, si esta no se encuentra en memoria se produce un <i>pagefault</i>, y se trae de disco haciendo swap con alguna pagina que este en memoria principal.<br>
<b>Vocabulario:</b>

<dl>

<dt>M.M.U.:</dt>

<dd>Unidad de Manejo de Memoria (<i>Memory Managment Unit</i>) es una pieza de hardware que se encarga de tradurcir espacios de memoria virtuales a espacios de memoria fisicos</dd> 

<dt>Pagina</dt>

<dd>Segmento del codigo de tamanno constante en el que se divide el programa, Los espacios correspondientes en memoria fisica se llaman marcos de pagina</dd>

</dl>

</ul>