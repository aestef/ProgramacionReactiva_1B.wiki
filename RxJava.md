![](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/1_HDxfd3bSPwgdQ9A3TthVYA.png)
RxJava es una implementación de Java VM de ReactiveX (Reactive Extensions), se define como una librería para componer programas asíncronos y basados ​​en eventos mediante el uso de secuencias observables. RxJava trata de ser muy ligero. Se implementa como un solo JAR que se enfoca solo en la abstracción observable y en las funciones relacionadas de orden superior.

ReactiveX (mediante el uso de Observables y operadores) nos ofrece una API flexible para crear y actuar sobre los flujos de datos. Además, simplifica la programación asíncrona, como la creación de hilos y los problemas de concurrencia.

Las 2 clases principales son: Observable y Subscriber.
**El funcionamiento estándar**: Un (objeto de la clase) Observable emite 1 o más elementos, y luego se completa (con éxito o con algún error).

* Un Observable puede tener varios Subscribers, y cada elemento emitido por el Observable, será enviado al método _**Subscriber.onNext()**_ para ser "usado en lo que se requiera".
* Una vez que un Observable ha terminado de emitir elementos, invocará al método _**Subscriber.onCompleted().**_ O en caso que haya ocurrido algún error, el Observable invocará el método _**Subscriber.onError()**_.

![iter/rec](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/4-8.png)

## Versiones
![VERSIONES](https://github.com/aestef/ProgramacionReactiva_1B/blob/master/recursos/4-7.PNG)

***
A continuación un [Ejemplo](https://github.com/aestef/ProgramacionReactiva_1B/wiki/No-reactivo---Reactivo) 