![MarcoT](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/Imagen4-3.png)

La programación reactiva es un paradigma de programación orientado al flujo de datos (streams) finitos e infinitos y la propagación del cambio, todo de forma asíncrona [2]. Ayudando de esta forma a que la aplicación no se “congele”, mientras se espera la carga de un flujo de datos. Esto quiere decir, que la programación reactiva se sustenta en la programación funcional, en el patrón de diseño Observer, donde se tiene un Observable y uno o más Observers (mediante los suscribers) que reciben notificaciones cuando el Observable emite nuevos datos. 

***

**A continuación, se describe los principales componentes de la Programación Reactiva:**

* **Observable:**  son los objetos que emiten un flujo de datos.
* **Observers:** son objetos a los que se les notifican los cambios en el flujo de datos que emite el Observable.
* **Schedulers:** componente que administra la concurrencia. Se encarga de indicarle a los Observables y Observers en qué hilo (thread) deben ejecutarse.

![P-reactiva](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/Imagen4-4.png)

Su concepción y evolución ha ido ligada a la publicación del **Manifiesto Reactivo** [3], que establece los principios de los sistemas reactivos, mismos que son:
Reaccionan a los usuarios (Responsivos): aseguran la calidad del servicio cumpliendo unos tiempos de respuesta establecidos.

***

* **Reaccionan a los fallos (Resilientes):** se debe aplicar tanto un diseño como arquitectura adecuados para garantizar la capacidad de respuesta ante cualquier evento, incluso cuando se enfrentan a situaciones de error.
* **Reaccionan a la carga (Elásticos):** calidad de respuesta ante aumentos en la carga de trabajo.
* **Reaccionan a los eventos (Orientados a mensajes):** los sistemas establecen interacciones basadas en el intercambio de mensajes de manera asíncrona, para garantizar un acoplamiento flojo.

***

* **Beneficios de la programación reactiva**

> 
* _**Escalabilidad**_
Usando programación reactiva obtenemos una implementación débilmente acoplada escalable y que tiende a aislar los fallos. La escalabilidad se refiere a la capacidad de escalar horizontalmente y de forma rápida, anticipándose al manejo del número de eventos asociados con big data – de millones a billones de eventos entrantes.
* _**Ahorro**_
La utilización eficiente de los recursos, deriva en gastar menos dinero en servidores y centros de datos. La promesa de la programación reactiva es que se puede hacer más con menos. Específicamente puedes procesar cargas de trabajo más altas con menos hilos. Para el problema correcto, los efectos son drásticos.




