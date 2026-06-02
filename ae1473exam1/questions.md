# Preguntas — Arquitectura en Capas

## 1. ¿Qué es un controlador y de qué se encarga?
Es la capa de entrada, se encarga de recibir las peticiones HTTP

## 2. ¿Qué responsabilidad tiene la capa de servicio?
Contiene toda la lógica de negocio

## 3. ¿Qué hace el repositorio y de qué se encarga?
Es la capa encargada de acceder a la base de datos en primera instancia

## 4. ¿Qué es una entidad y a qué se mapea en la base de datos?
Es una clase que representa un modelo de datos y se mapea directamente a una tabla en la base de datos

## 5. ¿Para qué sirve un DTO y por qué no devolvemos la entidad directamente?
Un DTO sirve para transportar datos entre el cliente y el servidor. No se devuelve la entidad para no exponer información sensible 

## 6. ¿Cuál es la diferencia entre un Request y un Response?
El Request es el objeto de transferencia de datos que envía el cliente al servidor y el response es el objeto que el servidor construye y envía de vuelta al cliente.

## 7. ¿Por qué separamos la aplicación en capas? Menciona una ventaja.
Para mantener el principio de responsabilidad única. Una ventaja sería que facilita el mantenimiento y la escalabilidad

## 8. ¿Qué anotación se usa para marcar un controlador REST? ¿Y un servicio?
Para un controlador REST se utiliza @RestController. Para la capa de servicio se utiliza @Service.

## 9. ¿Qué hace `@RequestBody` en un endpoint?
Indica que debe tomar el cuerpo de la petición HTTP y mapearlo a un objeto en Kotlin

## 10. ¿Cuál es el flujo que sigue un request desde que llega hasta que se guarda en la base de datos?
El cliente envía la petición al Controller, El Controller la recibe y se la pasa al Service, El Service aplica la lógica de negocio necesaria y llama al Repository , El Repository guarda la Entidad en la base de datos H2.