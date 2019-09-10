<h3>Que son?</h3>

Un puntero hace referencia a un espacio en memoria donde hay un  valor.<br>Tienen un tipo de dato especial:

<ul>
    <li>int*</li>
    <li>double*</li>
    <li>"struct"*</li>
</ul>

<h3>Cuanto espacio reservo al crear un punter?</h3>

Siempre es del tamanno de un integer, este depende del leguaje (se da en bytes).

>Se especifica el tipo de un puntero para guia y checkeo de erroes.<br>Ademas sirve para lectura de variables, es diferente leer/interpretar un char que un integer.

<h3>Operadores</h3>

<li><b>&</b>, se le conoce pcomo operador de <i>referencia</i>.</li>
<li><b>*</b>, se le conoce pcomo operador de <i>desreferencia</i>.</li>

<dl>
    <dt>Sharing</ddt>
        <dd>Tambien conocido como <b><i>Shallow Copy</i></b>, es cuando mas de un puntero referencia al mismo dato.</dd> 
    <dt>Deep copy</dt>
        <dd>Donde el diferentes punteros guardan cada el mismo dato</dd>
</dl>

>En el shallow copy se ven reflejados los cambios que se hagan en cualquier puntero, en cambio en el deep copy el cambio en uno no es compartido en el otro.

![](https://proxy.duckduckgo.com/iu/?u=http%3A%2F%2Fwww.bogotobogo.com%2Fcplusplus%2Fimages%2Fpointers1%2Fdeep_vs_shallow_copy.png&f=1&nofb=1)