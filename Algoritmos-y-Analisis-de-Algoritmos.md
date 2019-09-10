<h3>Que es un algorimo?</h3>

Es un conjunto de instrucciones finitas precisas, ordenadas, sin ambiguedades; deben tener entradas y salidas y debe ser efectivo.

<h3>Como se representa?</h3>

<li>Pseudocodigo.</li>
<li>Lenguaje natural: Este es ambiguo, por lo que no es la mejor manera de representarlo.</li>
<li>Lenguaje formal: Este es muy tecnico no todos han de poder entenderlo.</li>
<li>Diagramas de flujo: Son faciles de entender aun sin tener conocimineto profundo</li>

<h3>Que es el analisis de algorimos?</h3>

Es la metodologia para medir y estimar el consumo de recursos.

<b>Por que?</b>

Para evaluar su idoneidad (<i>suitability</i>).

<b>Como?</b>

Por medio de comparaciones.

<b>Para que?</b>

<li>Clasificar problemas y algoritmos por dificultad.</li>
<li>Predecir rendimiento y afinar parametros.</li>
<li>Mejorar el entendimiento del algoritmo para mejorar su eficiencia.</li>
<br>

<b>Factores que afectan</b>

<li>Computadora (CPU, RAM, disco, etc).</li>
<li>Sistema Operativo.</li>
<li>Lenguaje de Programacion.</li>
<li>Compilador.</li>
<li>Desarrollador.</li>
<li>Tamanno del Input.</li>
<li>Aplicaciones que se estan ejecutando.</li>
<br>

<b>Como medirlo?</b>

<ul>
<dl>
    <dt>Tiempo (CPU)</dt>
    <dd>Cuanto tarda en ejecutarse/correr un algoritmo en un computador especifico.</dd>
    <dt>Espacio (En disco o memoria)</dt>
    <dd>Cuanto espacio requiere.</dd>
</dl>
</ul>

>Se puede medir practicamente en cualquier recurso que pueda hacer sus acciones cuantificables, ejeplo: Uso de red, dispositivos de I/O, etc.

<b>Modelos para medir</b>

<ul>
<dl>
    <dt>Empirico</dt>
    <dd>
        <li>Benchmark.</li>
    </dd>
    <dt>Simulacional</dt>
    <dd>
        <li>Test case.</li>
        <li>Datos simulados.</li>
    </dd>
    <dt>Analitico</dt>
    <dd>
        <li>Modelo matematico (tiempo/espacio).</li>
    </dd>
</dl>
</ul>

<b>Complejidad Computacional</b>

<ul>
    <dl>
        <dt>En espacio</dt>
        <dt>En tiempo</dt>
        <dd>
            <li>Clasifica la cantidad de tiempo.</li>
            <li>Se representa en funcion del <i>input</i></li>
            <li>Se cuentan las <b>operaciones primitivas</b>.</li>
            <li>Se identifica la tasa de crecimiento de la funcion.</li>
        </dd>
    </dl>
</ul>

<b>Clock Speed</b>

Frecuencia del CPU, se mide en Hertz (Hz).<br>
Instrucciones por ciclo.<br>
Instrucciones por segundo.<br>
Instrucciones elementales (tiempo constante), de estas obtenemos instrucciones compuestas.<br>

<b>Instrucciones Elementales</b>

Toman siempre el mismo timempo independientemente del tamanno del input.<br>
No nos importran los ciclos, sino cuantas operaciones elementales se hacen.<br>
<b><i>T</b></i> es una vavriable que depende de la arquitectura y el hardware. Denota el tiempo requerido para ejecutar las instrucciones.<br>

<ul>
    <dl>
        <dt>Instrucciones elementales que cuestan <b><i>1T</b></i></dt>
        <dd>
            <ul>
                <li>Operaciones Aritmeticas Basicas (+,-,*,/).</li>
                <li>Operaciones de Corrimiento (<i>Bitwise</i>) (<<,>>).</li>
                <li>Operadores Logicos (&&, ||, !=, ==,etc.).</li>
                <li>Saltos (return, llamadas a funciones).</li>
                <li>Declaracione y Asigancione de Variables.</li>
                <li>Acceso a una estructura indexada (vectores).</li>
            <ul>
        </dd>
    </dl>
</ul>

>Se puede medir:
    <ul>
        <li>El mejor caso.</li>
        <li>El peor caso.</li>
        <li>El caso promedio.</li>
    </ul>

<b>Notacion aritmetica</b>

Como el tiempo de ejecucion crece cuando el input crece, esta se naliza en el limite.

<b>Big O</b>

Se pone el mayor grado de complejidad. Por ejemplo: <i>f(n) = 6nT + 4T <b>=></b> O(n).</i>

<b>Tipos de Complejidad</b>

![](https://sebasaldivia1992.files.wordpress.com/2013/12/33a03-orden-de-complejidad2.jpg?w=593)