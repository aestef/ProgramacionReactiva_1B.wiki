Welcome to the ProgramacionReactiva_1B wiki!

![Captura_de_pantalla_2017-01-29_20.30.32](/uploads/6e747a378afb4cb0b0d5dcd652b59696/Captura_de_pantalla_2017-01-29_20.30.32.png)
![Imagen7](/uploads/8ed2af1911a073b28485cf818312c647/Imagen7.png)
#   ______________________________  JAVA  ______________________________
Java es un lenguaje de programación de alto nivel que tiene las siguientes características: 

* Orientado a objetos 
* Distribuido y dinámico 
* Robusto 
* Seguro 
* Multitarea 
* Portable
La mayoría de los lenguajes de programación se caracterizan por ser interpretados o compilados, lo que determina la manera en como serán ejecutados en una computadora. 

Java tiene la característica de ser al mismo tiempo compilado e interpretado. El compilador es el encargado de convertir el código fuente de un programa en un código intermedio llamado bytecode que es independiente de la plataforma en que se trabaje y que es ejecutado por el intérprete de Java que forma parte de la Máquina Virtual de Java. 

![Imagen11](/uploads/196835a78befd1ef218f882827001843/Imagen11.png)

>  *Objetivo General:*

Determinar el tiempo de ejecución de los Métodos de Ordenamientos en distintos ordenadores 

>  *Objetivos Específicos:*

*  Implementar un programa con los diferentes Métodos de Ordenamiento de gran cantidad de datos

*  Generar 


![Imagen12](/uploads/b9f4cafec8df35ddea05a1513fbf182e/Imagen12.png)
Para la implementación del presente proyecto  es necesario la descripción de lo siguiente

> Instalación de java y Netbeans

![FotorCreated1](/uploads/9d8c5fcbaeec93239aadd1b5abf724ae/FotorCreated1.png)
![FotorCreated2](/uploads/0b5b044147b95743b41dc39b1dc860c7/FotorCreated2.jpg)

>
A continuación se describe los temas relevantes utilizados en esa parte del proyecto
# ________________ CLASES Y OBJETOS ________________
# CLASES
>
Clase es la implementación de un Tipo Abstracto de Datos (TAD), especificando qué propiedades(atributos) y operaciones disponibles(métodos) tendrá.

**Una clase sirve tanto de módulo como de tipo**

**-Tipo:** Descripción de un conjunto de objetos 
(equipados con ciertas operaciones). 

**-Módulo:** Unidad de descomposición del software. 


**COMPONENTES**

**- Atributos:** Definen la estructura de datos que representa a los objetos.

**- Métodos:** Operaciones aplicables sobre los objetos y encargados de acceder a los atributos.

**- Constructores:** Operaciones encargadas de inicializar correctamente los objetos.


## ¿Qué son las clases en Java?
Una clase en Java se puede entender como un prototipo que define las variables y los métodos comunes a un cierto tipo de instancias, una clase define todo lo que caracteriza y pueden hacer una o varias instancias.


**Cada clase en Java:**

* Se define en un fichero independiente con extensión _.java_

* Se carga en memoria cuando se necesita.
 
* Utiliza la palabra reservada _class,_ seguida del nombre de la clase 

**Asignación de un modificador de visibilidad**
?
**public:** Característica pública, accesible desde todas las clases

?**private:** Característica privada, accesible sólo dentro de la clase 
donde se define

Acceso y modificación de los atributos:
?
-Métodos get:para consultar el valor del atributo
?
-Métodos set: para establecer el valor del atributo
?
La implementación de los métodos set/get depende del nivel de acceso de los atributos.

Principio de diseño:
* Todos los atributos de una clase son privados
* Los métodos pueden tener distintos niveles de visibilidad

**En el siguiente código se muestra los componentes de una clase en java:**

?![Componentes de una clase](http://www.hermosaprogramacion.com/wp-content/uploads/2015/08/estructura-de-una-clase-en-java.png)

***
## OBJETOS
>
Los objetos son entes, entidades, sujetos o cosas que encontramos en el dominio del problema de nuestra realidad. 

* Un objeto puede caracterizar una entidad física o una entidad abstracta.
* Todos los objetos son instancias de una clase.
* Todos los objetos de una misma clase comparten ciertas características: sus atributos y el comportamiento que exhiben.

## Objetos en Java
Antes de crear un objeto se debe tener en consdieración 
1. El nombre de la clase para la cual se creará el objeto
2. El constructor que dicha clase posee, es decir, si el constructor recibe o no parámetros.

Para crear objetos en Java, el lenguaje nos proporciona el comando _new_, con este comando se le dice a Java que va a crear un nuevo objeto de una clase en especifico y se le envía los parámetros según el constructor.

## Pasos para crear un objeto de una clase:
* Declarar: Declarar una variable con su nombre y con el tipo de objeto que va a contener.
* Instanciar: La palabra clave _new_ se utiliza para crear el objeto.
* Inicialización: La palabra clave _new_ va seguida de una llamada a un constructor, la cual inicializa el nuevo objeto.

## Ejemplo 
***
```java
   public class Taxi { //El nombre de la clase

    private String ciudad; //Ciudad de cada objeto taxi
    private String matricula; //Matrícula de cada objeto taxi
    private String distrito; //Distrito asignado a cada objeto taxi
    private int tipoMotor; //Tipo de motor asignado a cada objeto taxi. 0 = desconocido, 1 = gasolina, 2 = diesel

    //Constructor: cuando se cree un objeto taxi se ejecutará el código que incluyamos en el constructor
    public Taxi(String valorMatricula, String valorDistrito, int valorTipoMotor) {
        ciudad = "México D.F.";
        matricula = valorMatricula;
        distrito = valorDistrito;
        tipoMotor = valorTipoMotor;
    } //Cierre del constructor

    //Método para obtener la matrícula del objeto taxi
    public String getMatricula() {
        return matricula;
    } //Cierre del método

    //Método para obtener el distrito del objeto taxi
    public String getDistrito() {
        return distrito;
    } //Cierre del método  

    //Método para obtener el tipo de motor del objeto taxi
    public int getTipoMotor() {
        return tipoMotor;
    } //Cierre del método
}
```
***
# EXCEPCIONES EN JAVA

A continuación se describe como Java implementa su propio sistema de gestión de excepciones, o también llamado sistema de tratamiento de errores. 

EL SISTEMA DE GESTIÓN DE EXCEPCIONES     

El control de flujo de un programa Java  lleva a cabo con sentencias del tipo if, while, for, return, break, etc… Estas sentencias forman un conjunto de palabras reservardas que determinan cierta funcionalidad. Pues bien, ninguna de ellas tiene en cuenta que se puedan producir errores en tiempo de ejecución de un programa y por tanto, Java necesita de un conjunto de palabras nuevas para tener en cuenta que cualquier código puede fallar o ser mal interpretado en tiempo de ejecución.
Tres de las palabras reservadas para tratamiento de excepciones:
* Try 
* Catch.
* Finally

De forma introductoria diremos que hay dos formas de tratar errores en Java: capturarlos o lanzarlos. El uso de try – catch – finally corresponde a la captura de errores. Vamos a poner un símil sencillo: un error es algo inesperado, como encontrarte un ladrón dentro de tu casa. 

## BLOQUE TRY
Try en inglés es el verbo intentar, así que todo el código que vaya dentro de esta sentencia será el código sobre el que se intentará capturar el error si se produce y una vez capturado hacer algo con él. Lo ideal es que no ocurra un error, pero en caso de que ocurra un bloque try nos permite estar preparados para capturarlo y tratarlo. Así un ejemplo sería:
***
```java
try {
     System.out.println(“bloque de código donde pudiera saltar un error es este”);
       }
```
***
## BLOQUE CATCH

En este bloque se define el conjunto de instrucciones necesarias o de tratamiento del problema capturado con el bloque try anterior. Es decir, cuando se produce un error o excepción en el código que se encuentra dentro de un bloque try, pasamos directamente a ejecutar el conjunto de sentencias del bloque catch. 

```java
catch (Exception e) {
     System.out.println(“bloque de código donde se trata el problema”);
}
```
***
Después de catch se coloca unos paréntesis  como se muestra anteriormente donde se escribe “Exception e”. Esto significa que cuando se produce un error Java genera un objeto de tipo Exception con la información sobre el error y este objeto se envía al bloque catch.
*** 
## BLOQUE FINALLY

Y para finalizar tenemos el bloque finally que es un bloque donde podremos definir un conjunto de instrucciones necesarias tanto si se produce error o excepción como si no y que por tanto se ejecuta siempre.

```java

finally {
     System.out.println(“bloque de código ejecutado siempre”);
}
```
***
## throws

Si un método es capaz de provocar una excepción que no maneja él mismo, debería especificar este comportamiento, para que todos los métodos que lo llamen puedan colocar protecciones frente a esa excepción. La palabra clave throws se utiliza para identificar la lista posible de excepciones que un método puede lanzar. Para la mayoría de las subclase de la clase Exception, el compilador Java obliga a declarar qué tipos podrá lanzar un método. Si el tipo de excepción es Error o RuntimeException, o cualquiera de sus subclases, no se aplica esta regla, dado que no se espera que se produzcan como resultado del funcionamiento normal del programa. Si un método lanza explícitamente una instancia de Exception o de sus subclases, a excepción de la excepción de runtime, se debe declarar su tipo con la sentencia throws. La declaración del método sigue ahora la sintaxis siguiente:
***
```java
type NombreMetodo( argumentos ) throws excepciones { }
```
***
# ________________  MANEJO DE ARCHIVOS  ________________ 

Los archivos  brindan una forma de guardar permanentemente los datos y resultados de nuestros programas. La mayoría de los sistemas operativos manejan su propio sistema de archivos. Los sistemas de archivos tradicionales proveen métodos para crear, mover, renombrar y eliminar tanto archivos como directorios.
En el presente proyecto se ha utilizado dos tipos de Archivos:

*  Archivos .txt: es un archivo informático que contiene únicamente texto formado solo por caracteres que son legibles por humanos, careciendo de cualquier tipo de formato tipográfico.
*  Archivos .csv: Son un tipo de documento en formato abierto sencillo para representar datos en forma de tabla, en las que las columnas se separan por comas.

En java, para abrir un archivo se usó los siguientes métodos:
***
```java
  // Métodos  para abrir el archivo en la lectura de archivos
    public void abrirFlujoEntrada(Scanner entrada) throws FileNotFoundException {
        entrada = new Scanner(new File("1000.csv"));
    }
```
```java
    // Método para abrir el archivo en la creacion de archivos
    public void abrirFlujoSalida(Formatter salida) throws FileNotFoundException {
        salida = new Formatter("ordenado.csv");
    }
```
***
En java, para cerrar un archivo se usó los siguientes métodos:
***
```java
       // Método para cerrar el archivo en la creacion de archivos
    public void cerrarFlujoSalida(Formatter salida) {
        salida.close();
    }
```
```java
     public void abrirFlujoEntrada(Scanner entrada) throws FileNotFoundException {
        entrada = new Scanner(new File("1000.csv"));
    }
```
***
# ________________  RECURSIVIDAD  ________________
Es una técnica de programación que nos permite que un bloque de instrucciones se ejecute n veces. Remplaza en ocasiones a estructuras repetitivas.
La recursividad es un concepto difícil de entender en principio, pero luego de analizar diferentes problemas aparecen puntos comunes.
En Java los métodos pueden llamarse a sí mismos. Si dentro de un método existe la llamada a sí mismo decimos que el método es recursivo.
## Un método es recursivo
Cuando entre sus instrucciones se encuentra una llamada a sí mismo.
La solución iterativa es fácil de entender. Utiliza una variable para acumular los productos y obtener la solución. En la solución recursiva se realizan llamadas al propio método con valores de n cada vez más pequeños para resolver el problema.
Cada vez que se produce una nueva llamada al método se crean en memoria de nuevo las variables y comienza la ejecución del nuevo método.

## EJEMPLO - Cálculo Factorial
```java
public class CalculoFactorial {

    public double factorial(double numero) {
        if (numero <= 1) {
            return 1;
        } else {
            return numero * factorial(numero - 1);
        }//fin if
    }// fin del metodo factoriall

    //imprime factoral para los valores del 0 al 10
    public void mostrarFactorial() {
        for (int contador = 0; contador <= 10; contador++) {
            System.out.printf("%d! = %.0f\n", contador, factorial(contador));
            //System.out.printf("%.2f ", 4.0);
        }//fin for
    }// fin del metodo mostrarFactoriales
}// fin de la clase CalculoFactorial

```
***
# ________________  ALGORITMOS DE ORDENAMIENTO  ________________  
Para poder ordenar una cantidad determinada de números almacenadas en un vector o matriz, existen distintos métodos (algoritmos) con distintas características y complejidad.
## METODOS ITERATIVOS
Estos métodos son simples de entender y de programar ya que son iterativos, simples ciclos y sentencias que hacen que el vector pueda ser ordenado.
Dentro de los Algoritmos iterativos encontramos:

## Método de Ordenación por Selección.

El método de ordenación por selección consiste en repetir los siguientes pasos:
1. Se busca el elemento más pequeño del array y se coloca en la primera posición.
2. Entre los restantes, se busca el elemento más pequeño y se coloca en la segunda posición.
3. Entre los restantes se busca el elemento más pequeño y se coloca en la tercera posición.
……..
Este proceso se repite hasta colocar el último elemento.
De forma gráfica el proceso sería el siguiente:
***
Array original a ordenar: [50, 26, 7, 9, 15, 27]
![java-ordenacion-seleccion](/uploads/80a541a1bc861ef21817c019a14130ad/java-ordenacion-seleccion.JPG)
***
***
El siguiente código ha sido implementado para realizar el proceso de ordenamiento por selección antes mencionado
```java
public class OrdenamientoSeleccion {

    private int datos[];

    // ordena el arreglo usando el ordenamiento por selecci?n
    public void ordenar(int arreglo[]) {
        datos = arreglo;
        int masPequenio; // ?ndice del elemento m?s peque?o

        // itera a trav?s de datos.length - 1 elementos
        for (int i = 0; i < datos.length - 1; i++) {
            masPequenio = i; // primer ?ndice del resto del arreglo

            // itera para buscar el ?ndice del elemento m?s peque?o
            for (int indice = i + 1; indice < datos.length; indice++) {
                if (datos[indice] < datos[masPequenio]) {
                    masPequenio = indice;
                }
            }

            intercambiar(i, masPequenio); // intercambia el elemento m?s peque?o en la posici?n
            imprimirPasada(i + 1, masPequenio); // imprime la pasada del algoritmo
        } // fin de for exterior
    } // fin del m?todo ordenar

    // m?todo ayudante para intercambiar los valores de dos elementos
    public void intercambiar(int primero, int segundo) {
        int temporal = datos[primero]; // almacena primero en temporal
        datos[primero] = datos[segundo]; // sustituye primero con segundo
        datos[segundo] = temporal; // coloca temporal en segundo
    } // fin del m?todo intercambiar

    // imprime una pasada del algoritmo
    public void imprimirPasada(int pasada, int indice) {
        System.out.print(String.format("despues de pasada %2d: ", pasada));

        // imprime elementos hasta el elemento seleccionado
        for (int i = 0; i < indice; i++) {
            System.out.print(datos[i] + "  ");
        }

        System.out.print(datos[indice] + "* "); // indica intercambio

        // termina de imprmir el arreglo en pantalla
        for (int i = indice + 1; i < datos.length; i++) {
            System.out.print(datos[i] + "  ");
        }

        System.out.print("\n               "); // para alineaci?n

        // indica la cantidad del arreglo que est? almacenada
        for (int j = 0; j < pasada; j++) {
            System.out.print("--  ");
        }
        System.out.println("\n"); // agrega fin de l?nea
    } // fin del método imprimirPasada

    // método para imprimir los valores del arreglo
    public String toString() {
        StringBuilder temporal = new StringBuilder();

        // itera a trav?s del arreglo
        for (int elemento : datos) {
            temporal.append(elemento + "  ");
        }

        temporal.append("\n"); // agrega caracter de nueva línea
        return temporal.toString();
    } // fin del método toString
} // fin de la clase OrdenamientoSeleccion
```
***
## Ordenamiento por Inserción
El método de ordenación por inserción directa consiste en recorrer todo el array comenzando desde el segundo elemento hasta el final. Para cada elemento, se trata de colocarlo en el lugar correcto entre todos los elementos anteriores a él o sea entre los elementos a su izquierda en el array.
Dada una posición actual p, el algoritmo se basa en que los elementos A[0], A[1], ..., A[p-1] ya están ordenados.
De forma gráfica el proceso que sigue el método de inserción directa es el siguiente:
![Ordenamiento-Insercion-Directa-Java](/uploads/e8faf9ad10e093ade69a6fbabc506723/Ordenamiento-Insercion-Directa-Java.jpg)
***
## Ordenación por combinación (MergeSort)
Es un algoritmo que utiliza la recursividad de un conjunto de elementos que se dividen entre dos. Se ordena cada parte de forma separada y al final se combinan los dos resultados en el arreglo original. También utiliza en principio “Divide y vencerás”.
De forma resumida el funcionamiento del método MergeSort es el siguiente:
- Si la longitud del array es menor o igual a 1 entonces ya está ordenado.
- El array a ordenar se divide en dos mitades de tamaño similar.
- Cada mitad se ordena de forma recursiva aplicando el método MergeSort.
- A continuación las dos mitades ya ordenadas se mezclan formando una secuencia ordenada.
La ordenación mergesort se puede implementar en Java de la siguiente forma:


![Imagen13](/uploads/604ebe4a84f4b6b8b6e2b6d25a7270ce/Imagen13.png)

![Imagen14](/uploads/064439300bca6f5f184c7d3f37ed33a1/Imagen14.png)




*************************************************************************


![Captura_de_pantalla_2017-01-29_20.30.32](/uploads/6e747a378afb4cb0b0d5dcd652b59696/Captura_de_pantalla_2017-01-29_20.30.32.png)
![Imagen7](/uploads/8ed2af1911a073b28485cf818312c647/Imagen7.png)

![Imagen11](/uploads/196835a78befd1ef218f882827001843/Imagen11.png)

>  *Objetivo General:*

Determinar la eficiencia, en virtud del tiempo, de ejecución de los Métodos de Ordenamientos en distintos máquinas con el lenguaje de programción java

>  *Objetivos Específicos:*

*  Implementar un programa con los diferentes Métodos de Ordenamiento de gran cantidad de datos.

*  Estructurar un código en el lenguaje de programación java con los temas tratados en la asignatura con el fin de ordenar datos.

*  Comparar resultados de ejecución de los distintos Métodos de Ordenamiento.


![Imagen12](/uploads/b9f4cafec8df35ddea05a1513fbf182e/Imagen12.png)
Para la implementación del presente proyecto  es necesario la descripción de lo siguiente
#   ______________________________  JAVA  ______________________________
Java es un lenguaje de programación de alto nivel que tiene las siguientes características: 

* Orientado a objetos 
* Distribuido y dinámico 
* Robusto 
* Seguro 
* Multitarea 
* Portable
La mayoría de los lenguajes de programación se caracterizan por ser interpretados o compilados, lo que determina la manera en como serán ejecutados en una computadora. 

Java tiene la característica de ser al mismo tiempo compilado e interpretado. El compilador es el encargado de convertir el código fuente de un programa en un código intermedio llamado bytecode que es independiente de la plataforma en que se trabaje y que es ejecutado por el intérprete de Java que forma parte de la Máquina Virtual de Java. 

> Instalación de java y Netbeans

![FotorCreated1](/uploads/9d8c5fcbaeec93239aadd1b5abf724ae/FotorCreated1.png)
![FotorCreated2](/uploads/0b5b044147b95743b41dc39b1dc860c7/FotorCreated2.jpg)

>
A continuación se describe los temas relevantes utilizados en esa parte del proyecto
# ________________ CLASES Y OBJETOS ________________
# CLASES
>
Clase es la implementación de un Tipo Abstracto de Datos (TAD), especificando qué propiedades(atributos) y operaciones disponibles(métodos) tendrá.

**Una clase sirve tanto de módulo como de tipo**

**-Tipo:** Descripción de un conjunto de objetos 
(equipados con ciertas operaciones). 

**-Módulo:** Unidad de descomposición del software. 


**COMPONENTES**

**- Atributos:** Definen la estructura de datos que representa a los objetos.

**- Métodos:** Operaciones aplicables sobre los objetos y encargados de acceder a los atributos.

**- Constructores:** Operaciones encargadas de inicializar correctamente los objetos.


## ¿Qué son las clases en Java?
Una clase en Java se puede entender como un prototipo que define las variables y los métodos comunes a un cierto tipo de instancias, una clase define todo lo que caracteriza y pueden hacer una o varias instancias.


**Cada clase en Java:**

* Se define en un fichero independiente con extensión _.java_

* Se carga en memoria cuando se necesita.
 
* Utiliza la palabra reservada _class,_ seguida del nombre de la clase 

**Asignación de un modificador de visibilidad**
?
**public:** Característica pública, accesible desde todas las clases

?**private:** Característica privada, accesible sólo dentro de la clase 
donde se define

Acceso y modificación de los atributos:
?
-Métodos get:para consultar el valor del atributo
?
-Métodos set: para establecer el valor del atributo
?
La implementación de los métodos set/get depende del nivel de acceso de los atributos.

Principio de diseño:
* Todos los atributos de una clase son privados
* Los métodos pueden tener distintos niveles de visibilidad

**En el siguiente código se muestra los componentes de una clase en java:**

?![Componentes de una clase](http://www.hermosaprogramacion.com/wp-content/uploads/2015/08/estructura-de-una-clase-en-java.png)

***
## OBJETOS
>
Los objetos son entes, entidades, sujetos o cosas que encontramos en el dominio del problema de nuestra realidad. 

* Un objeto puede caracterizar una entidad física o una entidad abstracta.
* Todos los objetos son instancias de una clase.
* Todos los objetos de una misma clase comparten ciertas características: sus atributos y el comportamiento que exhiben.

## Objetos en Java
Antes de crear un objeto se debe tener en consdieración 
1. El nombre de la clase para la cual se creará el objeto
2. El constructor que dicha clase posee, es decir, si el constructor recibe o no parámetros.

Para crear objetos en Java, el lenguaje nos proporciona el comando _new_, con este comando se le dice a Java que va a crear un nuevo objeto de una clase en especifico y se le envía los parámetros según el constructor.

## Pasos para crear un objeto de una clase:
* Declarar: Declarar una variable con su nombre y con el tipo de objeto que va a contener.
* Instanciar: La palabra clave _new_ se utiliza para crear el objeto.
* Inicialización: La palabra clave _new_ va seguida de una llamada a un constructor, la cual inicializa el nuevo objeto.

## Ejemplo 
***
```java
   public class Taxi { //El nombre de la clase

    private String ciudad; //Ciudad de cada objeto taxi
    private String matricula; //Matrícula de cada objeto taxi
    private String distrito; //Distrito asignado a cada objeto taxi
    private int tipoMotor; //Tipo de motor asignado a cada objeto taxi. 0 = desconocido, 1 = gasolina, 2 = diesel

    //Constructor: cuando se cree un objeto taxi se ejecutará el código que incluyamos en el constructor
    public Taxi(String valorMatricula, String valorDistrito, int valorTipoMotor) {
        ciudad = "México D.F.";
        matricula = valorMatricula;
        distrito = valorDistrito;
        tipoMotor = valorTipoMotor;
    } //Cierre del constructor

    //Método para obtener la matrícula del objeto taxi
    public String getMatricula() {
        return matricula;
    } //Cierre del método

    //Método para obtener el distrito del objeto taxi
    public String getDistrito() {
        return distrito;
    } //Cierre del método  

    //Método para obtener el tipo de motor del objeto taxi
    public int getTipoMotor() {
        return tipoMotor;
    } //Cierre del método
}
```
***
# EXCEPCIONES EN JAVA

A continuación se describe como Java implementa su propio sistema de gestión de excepciones, o también llamado sistema de tratamiento de errores. 

EL SISTEMA DE GESTIÓN DE EXCEPCIONES     

El control de flujo de un programa Java  lleva a cabo con sentencias del tipo if, while, for, return, break, etc… Estas sentencias forman un conjunto de palabras reservardas que determinan cierta funcionalidad. Pues bien, ninguna de ellas tiene en cuenta que se puedan producir errores en tiempo de ejecución de un programa y por tanto, Java necesita de un conjunto de palabras nuevas para tener en cuenta que cualquier código puede fallar o ser mal interpretado en tiempo de ejecución.
Tres de las palabras reservadas para tratamiento de excepciones:
* Try 
* Catch.
* Finally

De forma introductoria diremos que hay dos formas de tratar errores en Java: capturarlos o lanzarlos. El uso de try – catch – finally corresponde a la captura de errores. Vamos a poner un símil sencillo: un error es algo inesperado, como encontrarte un ladrón dentro de tu casa. 

## BLOQUE TRY
Try en inglés es el verbo intentar, así que todo el código que vaya dentro de esta sentencia será el código sobre el que se intentará capturar el error si se produce y una vez capturado hacer algo con él. Lo ideal es que no ocurra un error, pero en caso de que ocurra un bloque try nos permite estar preparados para capturarlo y tratarlo. Así un ejemplo sería:
***
```java
try {
     System.out.println(“bloque de código donde pudiera saltar un error es este”);
       }
```
***
## BLOQUE CATCH

En este bloque se define el conjunto de instrucciones necesarias o de tratamiento del problema capturado con el bloque try anterior. Es decir, cuando se produce un error o excepción en el código que se encuentra dentro de un bloque try, pasamos directamente a ejecutar el conjunto de sentencias del bloque catch. 

```java
catch (Exception e) {
     System.out.println(“bloque de código donde se trata el problema”);
}
```
***
Después de catch se coloca unos paréntesis  como se muestra anteriormente donde se escribe “Exception e”. Esto significa que cuando se produce un error Java genera un objeto de tipo Exception con la información sobre el error y este objeto se envía al bloque catch.
*** 
## BLOQUE FINALLY

Y para finalizar tenemos el bloque finally que es un bloque donde podremos definir un conjunto de instrucciones necesarias tanto si se produce error o excepción como si no y que por tanto se ejecuta siempre.

```java

finally {
     System.out.println(“bloque de código ejecutado siempre”);
}
```
***
## throws

Si un método es capaz de provocar una excepción que no maneja él mismo, debería especificar este comportamiento, para que todos los métodos que lo llamen puedan colocar protecciones frente a esa excepción. La palabra clave throws se utiliza para identificar la lista posible de excepciones que un método puede lanzar. Para la mayoría de las subclase de la clase Exception, el compilador Java obliga a declarar qué tipos podrá lanzar un método. Si el tipo de excepción es Error o RuntimeException, o cualquiera de sus subclases, no se aplica esta regla, dado que no se espera que se produzcan como resultado del funcionamiento normal del programa. Si un método lanza explícitamente una instancia de Exception o de sus subclases, a excepción de la excepción de runtime, se debe declarar su tipo con la sentencia throws. La declaración del método sigue ahora la sintaxis siguiente:
***
```java
type NombreMetodo( argumentos ) throws excepciones { }
```
***
# ________________  MANEJO DE ARCHIVOS  ________________ 

Los archivos  brindan una forma de guardar permanentemente los datos y resultados de nuestros programas. La mayoría de los sistemas operativos manejan su propio sistema de archivos. Los sistemas de archivos tradicionales proveen métodos para crear, mover, renombrar y eliminar tanto archivos como directorios.
En el presente proyecto se ha utilizado dos tipos de Archivos:

*  Archivos .txt: es un archivo informático que contiene únicamente texto formado solo por caracteres que son legibles por humanos, careciendo de cualquier tipo de formato tipográfico.
*  Archivos .csv: Son un tipo de documento en formato abierto sencillo para representar datos en forma de tabla, en las que las columnas se separan por comas.

En java, para abrir un archivo se usó los siguientes métodos:
***
```java
  // Métodos  para abrir el archivo en la lectura de archivos
    public void abrirFlujoEntrada(Scanner entrada) throws FileNotFoundException {
        entrada = new Scanner(new File("1000.csv"));
    }
```
```java
    // Método para abrir el archivo en la creacion de archivos
    public void abrirFlujoSalida(Formatter salida) throws FileNotFoundException {
        salida = new Formatter("ordenado.csv");
    }
```
***
En java, para cerrar un archivo se usó los siguientes métodos:
***
```java
   // divide el arreglo, ordena los subarreglos y los combina en un arreglo ordenado
    private void ordenarArreglo(int inferior, int superior) {
        // eval?a el caso base; el tama?o del arreglo es igual a 1
        if ((superior - inferior) >= 1) // si no es el caso base
        {
            int medio1 = (inferior + superior) / 2; // calcula el elemento medio del arreglo
            int medio2 = medio1 + 1; // calcula el siguiente elemento arriba

            // imprime en pantalla el paso de divisi?n
            System.out.println("division:   " + subarreglo(inferior, superior));
            System.out.println("            " + subarreglo(inferior, medio1));
            System.out.println("            " + subarreglo(medio2, superior));
            System.out.println();

            // divide el arreglo a la mitad; ordena cada mitad (llamadas recursivas)
            ordenarArreglo(inferior, medio1); // primera mitad del arreglo
            ordenarArreglo(medio2, superior); // segunda mitad del arreglo

            // combina dos arreglos ordenados despu?s de que regresan las llamadas de divisi?n
            combinar(inferior, medio1, medio2, superior);
        } // fin de if
    } // fin del m?todo ordenarArreglo
```
***
# ________________  ALGORITMOS DE ORDENAMIENTO  ________________  
Para poder ordenar una cantidad determinada de números almacenadas en un vector o matriz, existen distintos métodos (algoritmos) con distintas características y complejidad.
## METODOS ITERATIVOS
Estos métodos son simples de entender y de programar ya que son iterativos, simples ciclos y sentencias que hacen que el vector pueda ser ordenado.
Dentro de los Algoritmos iterativos encontramos:

## Método de Ordenación por Selección.

El método de ordenación por selección consiste en repetir los siguientes pasos:
1. Se busca el elemento más pequeño del array y se coloca en la primera posición.
2. Entre los restantes, se busca el elemento más pequeño y se coloca en la segunda posición.
3. Entre los restantes se busca el elemento más pequeño y se coloca en la tercera posición.
……..
Este proceso se repite hasta colocar el último elemento.
De forma gráfica el proceso sería el siguiente:
***
Array original a ordenar: [50, 26, 7, 9, 15, 27]
![java-ordenacion-seleccion](/uploads/80a541a1bc861ef21817c019a14130ad/java-ordenacion-seleccion.JPG)
***
***
El siguiente código ha sido implementado para realizar el proceso de ordenamiento por selección antes mencionado
```java
public class OrdenamientoSeleccion {

    private int datos[];

    // ordena el arreglo usando el ordenamiento por selecci?n
    public void ordenar(int arreglo[]) {
        datos = arreglo;
        int masPequenio; // ?ndice del elemento m?s peque?o

        // itera a trav?s de datos.length - 1 elementos
        for (int i = 0; i < datos.length - 1; i++) {
            masPequenio = i; // primer ?ndice del resto del arreglo

            // itera para buscar el ?ndice del elemento m?s peque?o
            for (int indice = i + 1; indice < datos.length; indice++) {
                if (datos[indice] < datos[masPequenio]) {
                    masPequenio = indice;
                }
            }

            intercambiar(i, masPequenio); // intercambia el elemento m?s peque?o en la posici?n
            imprimirPasada(i + 1, masPequenio); // imprime la pasada del algoritmo
        } // fin de for exterior
    } // fin del m?todo ordenar

    // m?todo ayudante para intercambiar los valores de dos elementos
    public void intercambiar(int primero, int segundo) {
        int temporal = datos[primero]; // almacena primero en temporal
        datos[primero] = datos[segundo]; // sustituye primero con segundo
        datos[segundo] = temporal; // coloca temporal en segundo
    } // fin del m?todo intercambiar

    // imprime una pasada del algoritmo
    public void imprimirPasada(int pasada, int indice) {
        System.out.print(String.format("despues de pasada %2d: ", pasada));

        // imprime elementos hasta el elemento seleccionado
        for (int i = 0; i < indice; i++) {
            System.out.print(datos[i] + "  ");
        }

        System.out.print(datos[indice] + "* "); // indica intercambio

        // termina de imprmir el arreglo en pantalla
        for (int i = indice + 1; i < datos.length; i++) {
            System.out.print(datos[i] + "  ");
        }

        System.out.print("\n               "); // para alineaci?n

        // indica la cantidad del arreglo que est? almacenada
        for (int j = 0; j < pasada; j++) {
            System.out.print("--  ");
        }
        System.out.println("\n"); // agrega fin de l?nea
    } // fin del método imprimirPasada

    // método para imprimir los valores del arreglo
    public String toString() {
        StringBuilder temporal = new StringBuilder();

        // itera a trav?s del arreglo
        for (int elemento : datos) {
            temporal.append(elemento + "  ");
        }

        temporal.append("\n"); // agrega caracter de nueva línea
        return temporal.toString();
    } // fin del método toString
} // fin de la clase OrdenamientoSeleccion
```
***
## Ordenamiento por Inserción
El método de ordenación por inserción directa consiste en recorrer todo el array comenzando desde el segundo elemento hasta el final. Para cada elemento, se trata de colocarlo en el lugar correcto entre todos los elementos anteriores a él o sea entre los elementos a su izquierda en el array.
Dada una posición actual p, el algoritmo se basa en que los elementos A[0], A[1], ..., A[p-1] ya están ordenados.
De forma gráfica el proceso que sigue el método de inserción directa es el siguiente:
![Ordenamiento-Insercion-Directa-Java](/uploads/e8faf9ad10e093ade69a6fbabc506723/Ordenamiento-Insercion-Directa-Java.jpg)
```java
public class OrdenamientoInsercion {
    private int datos[];
    // ordena el arreglo usando el ordenamiento por inserci?n
    public void sort(int arreglo[]) {
        datos = arreglo;
        int insercion; // variable temporal para contener el elemento a insertar

        // itera a trav?s de datos.length - 1 elementos
        for (int siguiente = 1; siguiente < datos.length; siguiente++) {
            // almacena el valor en el elemento actual
            insercion = datos[siguiente];

            // inicializa ubicaci?n para colocar el elemento
            int moverElemento = siguiente;

            // busca un lugar para colocar el elemento actual
            while (moverElemento > 0 && datos[moverElemento - 1] > insercion) {
                // desplaza el elemento una posici?n a la derecha
                datos[moverElemento] = datos[moverElemento - 1];
                moverElemento--;
            } // fin de while

            datos[moverElemento] = insercion; // coloca el elemento insertado
            imprimirPasada(siguiente, moverElemento); // imprime la pasada del algoritmo
        } // fin de for
    } // fin del m?todo ordenar

    // imprime una pasada del algoritmo
    public void imprimirPasada(int pasada, int indice) {
        System.out.print(String.format("despues de pasada %2d: ", pasada));

        // imprime los elementos hasta el elemento intercambiado
        for (int i = 0; i < indice; i++) {
            System.out.print(datos[i] + "  ");
        }

        System.out.print(datos[indice] + "* "); // indica intercambio

        // termina de imprimir el arreglo en pantalla
        for (int i = indice + 1; i < datos.length; i++) {
            System.out.print(datos[i] + "  ");
        }

        System.out.print("\n               "); // para alineaci?n

        // indica la cantidad del arreglo que est? ordenado
        for (int i = 0; i <= pasada; i++) {
            System.out.print("--  ");
        }
        System.out.println("\n"); // agrega fin de l?nea
    } // fin del m?todo imprimirPasada

    // m?todo para mostrar los valores del arreglo en pantalla
    public String toString() {
        StringBuilder temporal = new StringBuilder();

        // itera a trav?s del arreglo
        for (int elemento : datos) {
            temporal.append(elemento + "  ");
        }

        temporal.append("\n"); // agrega car?cter de fin de l?nea
        return temporal.toString();
    } // fin del m?todo toString
} // fin de la clase OrdenamientoInsercion
```
***
## Ordenación por combinación (MergeSort)
Es un algoritmo que utiliza la recursividad de un conjunto de elementos que se dividen entre dos. Se ordena cada parte de forma separada y al final se combinan los dos resultados en el arreglo original. También utiliza en principio “Divide y vencerás”.
De forma resumida el funcionamiento del método MergeSort es el siguiente:
- Si la longitud del array es menor o igual a 1 entonces ya está ordenado.
- El array a ordenar se divide en dos mitades de tamaño similar.
- Cada mitad se ordena de forma recursiva aplicando el método MergeSort.
- A continuación las dos mitades ya ordenadas se mezclan formando una secuencia ordenada.
La ordenación mergesort se puede implementar en Java de la siguiente forma:
![java-mergesort](/uploads/6269d882a0474fadd70ddf33c0d33b8a/java-mergesort.jpg)
```java
public class OrdenamientoCombinacion {
    private int[] datos; // arreglo de valores

    // llama al m?todo de divisi?n recursiva para comenzar el ordenamiento por combinaci?n
    public void ordenar(int arreglo[]) {
        datos = arreglo;
        ordenarArreglo(0, datos.length - 1); // divide todo el arreglo
    } // fin del m?todo ordenar

    // divide el arreglo, ordena los subarreglos y los combina en un arreglo ordenado
    private void ordenarArreglo(int inferior, int superior) {
        // eval?a el caso base; el tama?o del arreglo es igual a 1
        if ((superior - inferior) >= 1) // si no es el caso base
        {
            int medio1 = (inferior + superior) / 2; // calcula el elemento medio del arreglo
            int medio2 = medio1 + 1; // calcula el siguiente elemento arriba

            // imprime en pantalla el paso de divisi?n
            System.out.println("division:   " + subarreglo(inferior, superior));
            System.out.println("            " + subarreglo(inferior, medio1));
            System.out.println("            " + subarreglo(medio2, superior));
            System.out.println();

            // divide el arreglo a la mitad; ordena cada mitad (llamadas recursivas)
            ordenarArreglo(inferior, medio1); // primera mitad del arreglo
            ordenarArreglo(medio2, superior); // segunda mitad del arreglo

            // combina dos arreglos ordenados despu?s de que regresan las llamadas de divisi?n
            combinar(inferior, medio1, medio2, superior);
        } // fin de if
    } // fin del m?todo ordenarArreglo

    // combina dos subarreglos ordenados en un subarreglo ordenado
    private void combinar(int izquierdo, int medio1, int medio2, int derecho) {
        int indiceIzq = izquierdo; // ?ndice en subarreglo izquierdo
        int indiceDer = medio2; // ?ndice en subarreglo derecho
        int indiceCombinado = izquierdo; // ?ndice en arreglo de trabajo temporal
        int[] combinado = new int[datos.length]; // arreglo de trabajo

        // imprime en pantalla los dos subarreglos antes de combinarlos
        System.out.println("combinacion:" + subarreglo(izquierdo, medio1));
        System.out.println("            " + subarreglo(medio2, derecho));

        // combina los arreglos hasta llegar al final de uno de ellos
        while (indiceIzq <= medio1 && indiceDer <= derecho) {
            // coloca el menor de dos elementos actuales en el resultado
            // y lo mueve al siguiente espacio en los arreglos
            if (datos[indiceIzq] <= datos[indiceDer]) {
                combinado[indiceCombinado++] = datos[indiceIzq++];
            } else {
                combinado[indiceCombinado++] = datos[indiceDer++];
            }
        } // fin de while

        // si el arreglo izquierdo est? vac?o
        if (indiceIzq == medio2) // copia el resto del arreglo derecho
        {
            while (indiceDer <= derecho) {
                combinado[indiceCombinado++] = datos[indiceDer++];
            }
        } else // el arreglo derecho est? vac?o
        // copia el resto del arreglo izquierdo
        {
            while (indiceIzq <= medio1) {
                combinado[indiceCombinado++] = datos[indiceIzq++];
            }
        }

        // copia los valores de vuelta al arreglo original
        for (int i = izquierdo; i <= derecho; i++) {
            datos[i] = combinado[i];
        }

        // imprime en pantalla el arreglo combinado
        System.out.println("            " + subarreglo(izquierdo, derecho));
        System.out.println();
    } // fin del m?todo combinar

    // m?todo para imprimir en pantalla ciertos valores en el arreglo
    public String subarreglo(int inferior, int superior) {
        StringBuilder temporal = new StringBuilder();

        // imprime en pantalla espacios para la alineaci?n
        for (int i = 0; i < inferior; i++) {
            temporal.append("   ");
        }

        // imprime en pantalla el resto de los elementos en el arreglo
        for (int i = inferior; i <= superior; i++) {
            temporal.append(" " + datos[i]);
        }

        return temporal.toString();
    } // fin del m?todo subarreglo

    // m?todo para imprimir los valores en el arreglo
    public String toString() {
        return subarreglo(0, datos.length - 1);
    } // fin del m?todo toString 
} // fin de la clase OrdenamientoCombinacion
```

***
![Imagen13](/uploads/604ebe4a84f4b6b8b6e2b6d25a7270ce/Imagen13.png)
***
En cuanto a la parte práctica llevada a cabo en el presente proyecto se tiene que, se ha implementado los códigos de los tres tipos de ordenamientos antes expuestos, además de una clase llamada Achivos y una clase ejecutora que se presentará a continuacion: 
![Captura_de_pantalla_2017-01-30_03.33.49](/uploads/bad3fe986b6a9de583010a23dd537597/Captura_de_pantalla_2017-01-30_03.33.49.png)
De la ejecución realizada con la clase anterior se obtuvieron los siguientes tiempos
***

***
![I2](/uploads/0f7b88fd7fd210e383b68c44ab3091a0/I2.png)
***
![I3](/uploads/f8e10b8214bcd9b64acd5d30afd1fee6/I3.png)
***
![Imagen14](/uploads/064439300bca6f5f184c7d3f37ed33a1/Imagen14.png)
Para la interpretación de resultados se hace en base a las tables antes mostradas.
##Conclusiones:
* Se logró implementar adecuadamente el programa en java para el manejo de archivos de 1000, 100000, 100000 y 1000000 de datos puesto que se ejecutó sin mayos inconveniente.
* Se pudo comprobar que el método más efectivo es el Método de Ordenamiento por Inserción debido a que presenta los tiempos más bajos.
