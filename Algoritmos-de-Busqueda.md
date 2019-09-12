<dl>
    <dt>Busqueda Secuencial</dt>
    <dd>O(n)</dd>
    <dt>Busqueda Binaria</dt>
    <dd>O(log(n))<br>middle = (inicio+ final) / 2</dd>
    <dt>Busqueda por Interpolacion</dt>
    <dd>O(n)<br>middle = low + ((number - array[low]) *(high - low)) / (array[high] - array[low])</dd>
    <dt>Hash</dt>
    <dd>Existe una llave que pasa por una funcion que la asigna a aun <i>slot (tambien denominado bucket).</i><br>
    La funcion mas basica es la funcion identidad, sin embargo no es la mas eficiente.<br>
    <b>Tipos de Funcion</b>
        <ul>
            <li><b>Restas Sucesivas.</b></li>
            <li><b>Aritmetica modular.</b></li>
            <li><b>Mid-Square.</b> </li>
            <li><b>Truncation Method.</b></li>
            <li><b>Folding Method</b></li>
    </dd>
    <dt>Pathfinding</dt>
    <dd>Busca la ruta mas corta entre 2 puntos.<br>
    Se usa para resolver laberintos.<br>
    Basado en el algoritmo de Dijkstra.<br>
    De forma abstracta explora los  puntos adyacentes y relaciona el mas cercano.<br>
    Generalmente corre sobre una matriz.<br>
    <ul>
        <dl>
            <dt>Forma simple</dt>
            <dd>Sin obstaculos.</dd>
            <dt>Random Bouncing</dt>
            <dd><b>NO</b> debe ser usado.<br> Intenta acercarse al objetivo, si hay obstaculos elige de manera aleatoria una celda adyacente.</dd>
            <dt>Object Traicing</dt>
            <dd>Dirigirse a la meta, si se encuentra un obstaculo lo bordea.</dd>
            <dt>Breadh-First Seaerch</dt>
            <dd>Visita todas las celdas q 1 espacio del inicio, si no encontro el objetivo visita todas las celdas a 2 espacios de distancia, si no lo encuentra repite el proceso para 3 espacios y asi sucesivamente.<br>
Si existe una ruta la encuentra.<br>
Ineficiente.</dd>
            <dt>Distance-First Search</dt>
            <dd>La diferencia reside en que hay costos para los movimientos horizontales y verticales, y otro para las diagonales, siendo estas ultimas de mayor costo.</dd>
            <dt>Better Heuristic PathFinding</dt>
            <dd>Basado en la distancia mas corta al objetivo.<br>  El algoritmo hara mejopres deciciones, procesara menos celdas, tomara menos tiempo para realizar calculos y dara una ruta mas inteligente.<br>  No siempre encuentra la ruta optima.
                <ul>
                    <dl>
                        <dt>A*</dt>
                        <dd>Preciso.<br> Rapido.<br> Muy usando en juegos.<br> Extremadamente configurable.<br> Tiene una lista abierta de elementos que se deben analizar, el actual es padre de los adyacentes, y luego pasaa un close list que son los ya visitados, si se encuentra un padre mejor que anterior este es sustituido.<br> Costo para cada celda <b>F = G + H</b>.<br>
                            <ul>
                                <b>G:</b> Costo desde el inicio a un punto en el grid.<br>
                                <b>H:</b> Costo desde un nodo al objetivo. Existen dos formas para calcular esta distancia.<br>
                                <ul>
                                    <li>Euclideana: H = √(dx²+dy²)</li>
                                    <li>Manhattan: H = dx+dy</li>
                                </ul>
                            </ul>

>Se elige la celda con menor costo de F.

</dd>
                    </dl>
                </ul>
</dd>
        </dl>
    </ul>
    </dd>
</dl>