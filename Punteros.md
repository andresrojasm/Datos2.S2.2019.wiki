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

![](https://www.bogotobogo.com/cplusplus/images/pointers1/deep_vs_shallow_copy.png)

***

<h3>Arreglos y Aritmetica de Punteros</h3>

Al hacer <i>int vec[5] = {1,3,5,7}</i> se asigna 5 espacios en memoria principal de forma contigua  y <b>vec</b> contiene la referencia al primer espacio de memoria.

<table>
    <caption>Tabla 1.1 Variable, espacio en memoria al que referencian y valor.
    <tr>
        <td>vec</td>
        <td>0x900</td>
    </tr>
    <tr>
        <td>*(vec+1)</td>
        <td>0x901</td>
        <td>3</td>
    </tr>
    <tr>
        <td>vec[1]</td>
        <td>0x901</td>
        <td>3</td>
    </tr>
</table>

>Notar que en los dos ultimo si se desrefernecio la variable para acceder a su valor, en la primera no.

***
<h3>Paso de Parametros</h3>

><b>Referencias:</b> Casi lo mismo que punteros, es mas usando en contexto de paso de parametros.

<dl>
    <dt>Por Valor:</dt>
    <dd>Se hace una copia local del valor dado por lo que no se ven los cambios realizados</dd>
    <dt>Por Referencia:</dt>
    <dd>Se hace una copia local del puntero por lo que si se ven los cambios realizados</dd>
</dl>