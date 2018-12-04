## No reactivo

Para comenzar vamos a ver un ejemplo de algo que no es reactivo. Comencemos por un arreglo de datos String:

## Ejemplo 
***
```java
package com.mycompany.ejemplo1;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Iterator;
import java.util.List;

/**
 *
 * @author
 */
public class Parte1 {
    public static void main(String[] args) {
        List<String> lista = new ArrayList<String>(Arrays.asList("hola", "que", "tal"));
        Iterator<String> i = lista.iterator();
        while (i.hasNext()) {
            System.out.println(i.next());

        }
    }

}
```
***
> Al ejecutarlo obtendremos algo como esto:
> 
![cap](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/4-6.PNG)
> Como podemos visualizar tenemos un arreglo y sacamos los valores de él para imprimirlos a consola.
>
***
## Algo reactivo
Comenzaremos por convertir nuestros datos a un flujo de datos, para esto nos ayudaremos con el uso de RxJava y Observables.
>  
### PASOS
> 1. Para usar RxJava en nuestro proyecto Maven, necesitaremos agregar la siguiente dependencia a nuestro pom.xml:
***
![POM](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/pom.PNG)
***
![POM2](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/pom2.PNG)
***
En un proyecto de Gradle se debe agregar lo siguiente:
![gradle](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/gradle.PNG)

> Una vez instaladas las dependencias vamos a descargar las dependencias 

***
***

2. Descarga de dependencia de rxjava
> 
![desc](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/4-9.png)

***
 Una de las ventajas de usar las RxJava es que podemos suscribirnos usando Subscribe especificando únicamente las acciones que vamos a realizar cada vez que se llame al método “call”.

Ahora vamos a crear un Observable y subscribirnos a él, como se puede observar en el siguiente código
```java
package com.mycompany.ejemplo1;
import java.util.Arrays;
import rx.Observable;
import rx.functions.Action1;

/**
 *
 * @author 
 */
public class Parte2 {

    public static void main(String[] args) {

        Observable<String> o = Observable.from(Arrays.asList("hola", "que", "tal"));

        o.subscribe(new Action1<String>() {

            public void call(String arg0) {
                System.out.println(arg0);
            }
        });
    }
}
```