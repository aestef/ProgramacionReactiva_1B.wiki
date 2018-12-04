![tittle](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/Imagen4.png) 

![objetivos](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/Imagen4-1.png)

>  ## *Objetivo General*

Conocer el funcionamiento de la Programación Reactiva y donde se aplica.

>  ## *Objetivos específicos*
* Conocer cómo se maneja el flujo de datos para aplicaciones receptivas.
* Usar Reactive Extensions (Rx) en Java para componer y consumir secuencias de datos.
* Realizar un instructivo  explicando la funcionalidad de la programación reactiva.

![intro](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/Imagen4-2.png)

Los orígenes de la programación reactiva probablemente se remontan a la década de 1970 o incluso antes, por lo que no hay nada nuevo acerca de la idea, pero ahora está resonando en la empresa moderna. Esta resonancia ha llegado al mismo tiempo que el auge de los microservicios y la ubicuidad de los procesadores multi-core. Estos cambios están sucediendo porque los requisitos de las aplicaciones han cambiado drásticamente en los últimos años. Hace solo unos años, una aplicación grande tenía decenas de servidores, segundos de tiempo de respuesta, horas de mantenimiento sin conexión y gigabytes de datos [1]. 

Hoy las aplicaciones se implementan en todo, desde dispositivos móviles hasta clusters basados en la nube que ejecutan miles de procesadores multi-core. Los usuarios esperan tiempos de respuesta de milisegundos y un tiempo de actividad del 100%. Los datos se miden en Petabytes y las arquitecturas de software de ayer simplemente no satisfacen las demandas de hoy [1]. El flujo de datos manejados por estas aplicaciones, de hoy en día, es gestionado por la Programación Reactiva misma que evita retrasos en las consultas hechas por usuarios.


> ## *Marco Teórico*
>
La programación reactiva es un paradigma de programación orientado al flujo de datos (streams) finitos e infinitos y la propagación del cambio, todo de forma asíncrona.

Esto quiere decir, que la programación reactiva se sustenta en la programación funcional, en el patrón de diseño Observer, donde se tiene un Publisher y uno o más Suscribers que reciben notificaciones cuando el Publisher emite nuevos datos.

En la programación reactiva, el Publisher es el que se encarga de emitir el flujo de datos y propaga el cambio (notifica) a los Suscribers.

***
**Por lo tanto, podemos decir que la programación reactiva se basa en 3 conceptos clave**

* **Publisher:** También llamados Observables. Estos objetos son los que emiten el flujo de datos.
* **Suscriber:** También llamados Observers. Estos objetos son a los que se les notifican los cambios en el flujo de datos que emite el Publisher.
* **Schedulers:** Es el componente que administra la concurrencia. Se encarga de indicarle a los Publishers y Suscribers en qué thread deben ejecutarse.

***

Su concepción y evolución ha ido ligada a la publicación del Reactive Manifesto, que establecía las bases de los sistemas reactivos, los cuales deben ser:
* **Responsivos:**  aseguran la calidad del servicio cumpliendo unos tiempos de respuesta establecidos.
* **Resilientes:** se mantienen responsivos incluso cuando se enfrentan a situaciones de error.
* **Elásticos:** se mantienen responsivos incluso ante aumentos en la carga de trabajo.
Orientados a mensajes: minimizan el acoplamiento entre componentes al establecer interacciones basadas en el intercambio de mensajes de manera asíncrona [1].

***

Este paradigma tiene dos objetivos principales:
1. Propagar los cambios en un sistema requiriendo la menor cantidad de esfuerzo.
2. Hacer más sencillo el trabajar con flujos asíncronos de datos.

El modelo de programación reactiva ha evolucionado de manera significativa desde su concepción en 2010. Las librerías que lo implementan se clasifican en generaciones de acuerdo a su grado de madurez:
* **Generación 0:** java.util.Observable/Observer proporcionaban la base de uso del patrón Observer del Gang of Four. Tienen los inconvenientes de su simplicidad y falta de opciones de composición.
* **1ª Generación:** en 2010 Microsoft publica RX.NET, que en 2013 sería portado a entorno Java a través de la librería RxJava. Evolucionó el concepto de Observable/Observer incorporando la composición de operaciones, pero presentaba limitaciones arquitectónicas.
* **2ª Generación:** se solucionan los problemas de backpressure y se introducen dos nuevas interfaces: Subscriber y Producer.
* **3ª y 4ª Generación:** se caracterizan principalmente por haber eliminado la incompatibilidad entre las múltiples librerías del ecosistema reactive a través de la adopción de la especificación Reactive Streams, que fija dos clases base Publisher y Subscriber. Entran dentro de esta generación proyectos como RxJava 2.x, Project Reactor y Akka Streams.

La Programación reactiva, nos brinda la posibilidad de convertir casi cualquier cosa a flujos (como variables, propiedades, entradas de usuario, cachés, etc.) para administrarla de forma asíncrona. Además de eso, también nos da una manera fácil de manejar los errores. Una tarea que suele ser una tarea difícil dentro de la programación asíncrona. La programación reactiva hace que nuestro código sea más flexible, legible, fácil de mantener y fácil de escribir.

# Beneficios de la programación reactiva
> 
* **Escalabilidad:**
Usando programación reactiva obtenemos una implementación débilmente acoplada escalable y que tiende a aislar los fallos. La escalabilidad se refiere a la capacidad de escalar horizontalmente y de forma rápida, anticipándose al manejo del número de eventos asociados con big data – de millones a billones de eventos entrantes.
* **Ahorro:**
La utilización eficiente de los recursos, deriva en gastar menos dinero en servidores y centros de datos. La promesa de la programación reactiva es que se puede hacer más con menos. Específicamente puedes procesar cargas de trabajo más altas con menos hilos. Para el problema correcto, los efectos son drásticos.


# RxJava
RxJava es una implementación de Java VM de ReactiveX (Reactive Extensions) : una biblioteca para componer programas asíncronos y basados ​​en eventos mediante el uso de secuencias observables.

Cuando se realiza una subscripción , se crea un objeto Subscription que nos da acceso al control sobre el flujo de la información, permitiendo saber si hay elementos subscritos o terminar la conexión.

RxJava trata de ser muy ligero. Se implementa como un solo JAR que se enfoca solo en la abstracción observable y en las funciones relacionadas de orden superior.

## Suscripción
Cuando se realiza una subscripción , se crea un objeto Subscription que nos da acceso al control sobre el flujo de la información, permitiendo saber si hay elementos subscritos o terminar la conexión.


#  Bibliografía

 **[1]** https://profile.es/blog/que-es-la-programacion-reactiva-una-introduccion/
