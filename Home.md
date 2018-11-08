#  Programación Reactiva 

>  *Objetivo General:*

Conocer el funcionamiento de la Programación Reactiva y en donde se aplica.

>  *Objetivos Específicos:*

*  

Para la implementación del presente proyecto es necesario la descripción de lo siguiente


# Estado del Arte
>
La programación reactiva es un paradigma de programación orientado al flujo de datos (streams) finitos e infinitos y la propagación del cambio, todo de forma asíncrona.

Esto quiere decir, que la programación reactiva se sustenta en la programación funcional, en el patrón de diseño Observer, donde se tiene un Publisher y uno o más Suscribers que reciben notificaciones cuando el Publisher emite nuevos datos.

En la programación reactiva, el Publisher es el que se encarga de emitir el flujo de datos y propaga el cambio (notifica) a los Suscribers.


**Por lo tanto, podemos decir que la programación reactiva se basa en 3 conceptos clave**


1. Publisher: También llamados Observables. Estos objetos son los que emiten el flujo de datos.
2. Suscriber: También llamados Observers. Estos objetos son a los que se les notifican los cambios en el flujo de datos que emite el Publisher
3. Schedulers: Es el componente que administra la concurrencia. Se encarga de indicarle a los Publishers y Suscribers en qué thread deben ejecutarse.