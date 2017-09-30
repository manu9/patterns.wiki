## Los Microservicios tienes los siguientes rasgos:

**1. Los Microservicios tienen un único propósito funcional**
  
Estos tienen una única responsabilidad de negocio, y deben hacerlo bien. Por lo cual si existen cambios en el negocio/funcionalidad/responsabilidad, esto afectaría solo a un pequeño numero de servicios, preferentemente a un único servicio. Si afecta a muchos, es una buena señal de que nuestros micro-servicios no están bien definidos, si un simple cambio en las definiciones requiere un gran numero de despliegue de micro-servicios, algo anda mal.

El micro-servicio debería ser auto-suficiente y autónomo. Representa una completa unidad de trabajo que puede ser ejecutado en cualquier contexto siempre y cuando sus insumos sean correctos y sus recursos disponibles.

Todos los micro-servicios tienen preocupaciones transversales no funcionales, como revisión de estado (health check), control de excepciones/errores, logging, y métricas de rendimiento. Estas preocupaciones son externas a la responsabilidad del micro-servicio, y debieran ser proporcionadas por la arquitectura de la aplicación y reutilizadas de servicio en servicio.

**2. **

dslksdl

