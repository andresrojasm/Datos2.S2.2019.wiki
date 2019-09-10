<ul>
    <dl>
        <dt>Busqueda Secuencial</dt>
        <dd>O(n)</dd>
        <dt>Busqueda Binaria</dt>
        <dd>O(log(n))<br>middle = (inicio+ final) / 2</dd>
        <dt>Busqueda por Interpolacion</dt>
        <dd>O(n)<br>middle = low + ((number - array[low]) *(high - low)) / (array[high] - array[low])</dd>
        <dt>Hash</dt>
        <dd>Existe una llave que pasa por una funcion que la asigna a aun <i>slot (tambien denominado 
        bucket) 
        </i><br>
        La funcion mas basica es la funcion identidad, sin embargo no es la mas eficiente.<br>
        <b>Tipos de Funcion</b>
            <ul>
                <li><b>Restas Sucesivas.</b></li>
                <li><b>Aritmetica modular.</b></li>
                <li><b>Mid-Square.</b> </li>
                <li><b>Truncation Method.</b></li>
                <li><b>Folding Method</b></li>
        </dd>
    </dl>
</ul>