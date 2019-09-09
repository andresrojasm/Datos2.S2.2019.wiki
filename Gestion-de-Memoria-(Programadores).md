<li><i>Memory Layout</i></li>

![Memory Layout in C/C++](https://he-s3.s3.amazonaws.com/media/uploads/383f472.png)

<dl>
    <dt>Stack:</dt>
        <dd>Estructura L.I.F.O. (<i>Last in First out</i>) Contiene <b>Stack frames</b>, cada staack frame es una lllamada a una funcion.<br>Cuando una funcion hace <i>return</i>, el stack frame se elimina y el espacio es liberado.</dd>
    <dt>Stack Frame:</dt>
        <dd>Contiene:
            <ul>
                <li>Espacio para variables automaticas de la funcion llamada.</li>
                <li>Numero de linea al cual retornar.</li>
                <li>Argumentos o parametros de la funcion llamada.</li>
        </dd>
</dl>

>El Stack es tu amigo. Es transparente al programador.<br>Hay un limite establecido para los tamannos de las variables.

<table>
    <caption>Tabla 1.1 Comparativa entre Heap y Stack, Pros y Cons de cada uno.</caption>
    <tr>
        <th></th>
        <th>Pros</th>
        <th>Cons</th>
    </tr>
    <tr>
        <th>Heap</th>
        <td>
            <li>El programador controla cuando se asigna o elimina la memoria.</li>
            <li>Sirve para almacenar estructuras de datos complejas.</li>
            <li>Controla el tamanno asignado a memoria.</li>
        </td>
        <td>
            <li>Gran responsabilidad por parte del programador.</li>
            <li>Bugs: El programador puede cometer errores o dejar <i>leaks</i>.</li>
        </td>
    </tr>
    <tr>
        <th>Stack</th>
        <td>
            <li>Eficiente en tiempo y espacio.</li>
            <li>Copias locales, evita dannos colaterales.</li>
            <li>Memoria temporal e inidependiente.</li>
        </td>
        <td>
            <li>Solo existe en un alcance especifico y tiene un periodo de vida estricto.</li>
            <li>No se comunica con quien llamo a la funcion anteriormente.</li>
        </td>
    </tr>
</table> 