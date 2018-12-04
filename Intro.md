**Introducción**

![RX_JAVA](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/1_HDxfd3bSPwgdQ9A3TthVYA.png)

Los orígenes de la programación reactiva probablemente se remontan a la década de 1970 o incluso antes, por lo que no hay nada nuevo acerca de la idea, pero ahora está resonando en la empresa moderna. Esta resonancia ha llegado al mismo tiempo que el auge de los microservicios y la ubicuidad de los procesadores multi-core. Estos cambios están sucediendo porque los requisitos de las aplicaciones han cambiado drásticamente en los últimos años. Hace solo unos años, una aplicación grande tenía decenas de servidores, segundos de tiempo de respuesta, horas de mantenimiento sin conexión y gigabytes de datos [1]. 

Hoy las aplicaciones se implementan en todo, desde dispositivos móviles hasta clusters basados en la nube que ejecutan miles de procesadores multi-core. Los usuarios esperan tiempos de respuesta de milisegundos y un tiempo de actividad del 100%. Los datos se miden en Petabytes y las arquitecturas de software de ayer simplemente no satisfacen las demandas de hoy [1]. El flujo de datos manejados por estas aplicaciones, de hoy en día, es gestionado por la Programación Reactiva misma que evita retrasos en las consultas hechas por usuarios.

Marco Teórico

La programación reactiva es un paradigma de programación orientado al flujo de datos (streams) finitos e infinitos y la propagación del cambio, todo de forma asíncrona [2]. Ayudando de esta forma a que la aplicación no se “congele”, mientras se espera la carga de un flujo de datos. Esto quiere decir, que la programación reactiva se sustenta en la programación funcional, en el patrón de diseño Observer, donde se tiene un Observable y uno o más Observers (mediante los suscribers) que reciben notificaciones cuando el Observable emite nuevos datos. 
A continuación, se describe los principales componentes de la Programación Reactiva:

Observable:  son los objetos que emiten un flujo de datos.
Observers: son objetos a los que se les notifican los cambios en el flujo de datos que emite el Observable.
Schedulers: componente que administra la concurrencia. Se encarga