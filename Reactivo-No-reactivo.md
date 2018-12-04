No reactivo

Para comenzar vamos a ver un ejemplo de algo que no es reactivo. Comencemos por un arreglo de datos String:

 1
 2
 3
 4
 5
 6
 7
 8
 9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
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

