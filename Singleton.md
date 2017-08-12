La idea del patrón Singleton es proveer un mecanismo para limitar el número de instancias de una clase. Por lo tanto el mismo objeto es siempre compartido por distintas partes del código.

Por eso a veces es importante tener sólo una instancia para una clase. Por ejemplo, en un sistema debe haber sólo un gestor de ventanas (o sólo un sistema de archivos o sólo una clase que proporcione conexión a base de datos), por lo tanto cuando la aplicación requiere que solo exista una instancia de un determinado objeto.

> El patrón singleton es uno de los patrones de diseño más simples: implica sólo una clase que es responsable de instanciarse, para asegurarse de que no crea más de una instancia; Al mismo tiempo que proporciona un punto de acceso global a esa instancia. En este caso, la misma instancia se puede utilizar en todas partes, siendo imposible invocar directamente al constructor cada vez.

Dicho de otra manera, esta patrón busca garantizar que una clase sólo cree un objeto y proporcione un punto de acceso global a ella.

Este patrón tiene dos reglas:
```sh
- El constructor debe ser privado para que no se pueda llamar y por lo tanto, no se 
  puedan crear instancias.
- Crear una instancia de la clase y devolverla mediante un método estático.
```
## Donde es Aconsejable este Patron