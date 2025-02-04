**Estudiante:** Joel Domínguez Ochoa 
# Recursividad en Programación
La recursividad es un concepto fundamental en la programación que se refiere a la capacidad de una función para llamarse a sí misma durante su ejecución. Este enfoque permite resolver problemas complejos dividiéndolos en subproblemas más simples y manejables, que a su vez pueden resolverse aplicando la misma técnica. La recursividad es especialmente útil en situaciones donde un problema puede descomponerse en instancias más pequeñas del mismo problema.
Características de la Recursividad

![image](https://github.com/user-attachments/assets/7a0d2563-8018-475b-ba14-a3b0edb3645a)


**1. Caso Base:** Es la condición que detiene la recursión. Sin un caso base, la función se llamaría a sí misma indefinidamente, lo que llevaría a un desbordamiento de pila (stack overflow). El caso base proporciona una solución directa para el problema más simple.

**2. Caso Recursivo:** Es la parte de la función donde se realiza la llamada a sí misma, pero con un problema más pequeño o simplificado. El objetivo es acercarse gradualmente al caso base.

**3. Pila de Llamadas:** Cada vez que una función se llama a sí misma, se agrega una nueva instancia de esa función a la pila de llamadas. Esto consume memoria, por lo que es importante asegurarse de que la recursión no sea demasiado profunda.

## Ventajas de la Recursividad
1.	**Simplicidad:** La recursividad puede hacer que el código sea más fácil de entender y escribir, especialmente para problemas que tienen una estructura recursiva natural, como los árboles o las secuencias matemáticas.
2.	**División del Problema:** Permite dividir un problema en subproblemas más pequeños, lo que facilita su resolución.
3.	**Elegancia:** En muchos casos, las soluciones recursivas son más elegantes y concisas que sus equivalentes iterativas.
## Desventajas de la Recursividad
1.	**Consumo de Memoria:** Cada llamada recursiva consume espacio en la pila de llamadas, lo que puede llevar a un desbordamiento de pila si la recursión es demasiado profunda.
2.	**Eficiencia:** En algunos casos, la recursividad puede ser menos eficiente que las soluciones iterativas debido a la sobrecarga de las llamadas a funciones.
3.	**Dificultad de Depuración:** Las funciones recursivas pueden ser más difíciles de depurar debido a la naturaleza anidada de las llamadas.

La recursividad se utiliza en una amplia variedad de aplicaciones, incluyendo:

•	Algoritmos de Ordenación: Como el Merge Sort y el Quick Sort.

•	Estructuras de Datos: Como árboles y grafos, donde la recursividad es útil para realizar recorridos y búsquedas.

•	Problemas Matemáticos: Como el cálculo de números de Fibonacci, la torre de Hanói, y más.


La recursividad es una herramienta poderosa en la programación que permite resolver problemas de manera elegante y eficiente, siempre y cuando se utilice con cuidado. Es esencial comprender bien los conceptos de caso base y caso recursivo para evitar errores comunes como el desbordamiento de pila. Aunque no siempre es la solución más eficiente, en muchos casos ofrece una claridad y simplicidad que la hacen invaluable en el desarrollo de software.
________________________________________
Bibliografía
> Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). Introduction to Algorithms (3rd ed.). MIT Press.

> Sedgewick, R., & Wayne, K. (2011). Algorithms (4th ed.). Addison-Wesley.

> Downey, A. (2016). Think Python: How to Think Like a Computer Scientist (2nd ed.). O'Reilly Media.

> GeeksforGeeks. (n.d.). Recursion. Recuperado de https://www.geeksforgeeks.org/recursion/

> Programarya. (n.d.). Recursividad en programación: Aprende con ejemplos. Recuperado de https://www.programarya.com/Cursos/C++/Estructuras-de-Control/Recursividad
