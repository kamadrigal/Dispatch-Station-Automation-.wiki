# Uso de la estructura datatable en C# para el manejo de datos.
<dd>La datatable es una estructura integrada en el lenguaje de programación C#. Dicha estructura es una tabla dinámica, que nos permite agrupar datos en una gran cantidad de maneras diferentes para  poder obtener la información que necesitamos. 
Las ventajas de utilizar tablas dinámicas son: se puede trabajar en distintas  dimensiones, es fácil filtrar la información, optimiza los recursos, aplicar funciones y procedimientos sobre ella es de fácil manipulación.  
Para usar dicha estructura en C# debe crearse una instancia con el tipo de información y etiqueta que usara. Una vez realizado dicho paso, usted como programador definirá cual será el algoritmo a seguir para manipular los datos.
</dd>
## Procedimiento
<dd>Por ejemplo, en el proyecto ‘Dispatch Station Automation’ realizado en Intel, utiliza la estructura datatable para manipular la información. Ya que lo que recibirá como parámetros será una tabla de Excel con una cantidad grande datos.
</dd>
<dd>Primeramente, se define cual será la estructura de la tabla, para poder instanciarla (Figura 1), es importante agregar una variable contador para agregar un ‘ID’ por cada fila, y la búsqueda sea más fácil (Figura 2). Luego, se define el algoritmo para poder procesar dicha información de la mejor manera, en el cual consiste en pasar una tabla de Excel a datatable, pero antes debe ser filtrada, usando la distintas funcionalidades que proporciona la estructura datatable en C# (Figura 3). Una vez procesada la información se generara la tabla esperada.
</dd>
## Conclusión 
<dd>Mediante este experimento nos dimos cuenta que el rendimiento es mucho mejor que el uso de listas, ya que proporciona, más rapidez a la hora de generar resultados y es más fácil manipular la información por las funciones proporcionadas por C#.
</dd>
## Bibliografía 