# GA-Pr-ctica-en-clase---Trazado-del-flujo-completo-de-una-petici-n-MVC.
GA — Práctica en clase - Trazado del flujo completo de una petición MVC.

## Tabla de trazado de flujo — PFC: Sistema de Simulación del Comportamiento Vial con IA

| # | Componente | Clase Java (nombre exacto) | Método (nombre exacto) | Paquete |
|---|------------|----------------------------|------------------------|----------|
| 1 | Cliente Angular | EscenarioService | listarEscenarios() | frontend/src/app/services |
| 2 | Tomcat embebido | Gestionado por Spring Boot | Automático | Spring interno |
| 3 | DispatcherServlet | DispatcherServlet | doDispatch() | Spring interno |
| 4 | Filtro JWT | JwtAuthFilter | doFilterInternal() | security |
| 5 | HandlerMapping | RequestMappingHandlerMapping | getHandler() | Spring interno |
| 6 | Controlador | EscenarioController | listarEscenarios() | controller |
| 7 | Servicio | EscenarioService | listarEscenarios() | service |
| 8 | Repositorio | EscenarioRepository | findAll() | repository |
| 9 | Serialización JSON | MappingJackson2HttpMessageConverter | write() | Spring interno |



# Respuestas a las preguntas de análisis

## 1. En el panel Frames del depurador, cuando la ejecución está dentro del `JwtAuthFilter`, aparecen clases de Spring y Tomcat encima de la suya. ¿Qué representa esa pila de llamadas? ¿En qué orden se ejecutaron esas clases?

La pila de llamadas (**Frames**) representa la secuencia de métodos que se ejecutaron hasta llegar al punto actual del programa. Permite observar el recorrido que siguió la solicitud HTTP desde que ingresó al servidor.

El orden de ejecución es el siguiente:

1. El cliente (Angular o Postman) envía la solicitud HTTP.
2. Tomcat recibe la conexión y crea el objeto `HttpServletRequest`.
3. `DispatcherServlet` recibe la solicitud.
4. Se ejecuta la cadena de filtros de Spring Security.
5. `JwtAuthFilter` intercepta la petición, extrae y valida el token JWT.
6. Si el token es válido, la solicitud continúa hacia el `HandlerMapping`.
7. Finalmente se invoca el método del controlador correspondiente.

Las clases que aparecen encima de `JwtAuthFilter`, como `ApplicationFilterChain`, `StandardWrapperValve` y otras de Tomcat y Spring, representan los componentes internos que procesan la solicitud antes de llegar al código del proyecto.

---

## 2. Cuando el depurador entra en el servicio, encima del método del servicio aparecen clases como `TransactionInterceptor` y `CglibAopProxy`. ¿Qué está haciendo Spring en ese momento? ¿Por qué es importante que esas clases se ejecuten antes del método del servicio?

Spring está aplicando el mecanismo de **AOP (Programación Orientada a Aspectos)** para administrar automáticamente la transacción del método del servicio.

- `TransactionInterceptor` inicia la transacción antes de ejecutar la lógica de negocio y decide si debe confirmarla (**commit**) o revertirla (**rollback**) cuando ocurre un error.
- `CglibAopProxy` crea un proxy del servicio para interceptar la llamada y ejecutar primero estas tareas adicionales.

Es importante que estas clases se ejecuten antes del método del servicio porque garantizan la integridad de la base de datos. Si ocurre una excepción durante la ejecución, la transacción se revierte y la información permanece consistente.

---

## 3. Al entrar en el repositorio, el depurador muestra la clase `SimpleJpaRepository` que nunca fue escrita por el equipo. ¿Cómo existe esa clase en tiempo de ejecución si no está en el código fuente del PFC? ¿Qué mecanismo de Spring la genera?

`SimpleJpaRepository` existe porque **Spring Data JPA** la genera automáticamente en tiempo de ejecución.

Cuando un repositorio extiende `JpaRepository`, Spring crea una implementación automática mediante el mecanismo de **Spring Data JPA**, sin necesidad de que el desarrollador escriba esa clase.

Por esta razón es posible utilizar métodos como `findAll()`, `findById()` o `save()` aunque nunca hayan sido implementados manualmente.

---

## 4. Si se envía la solicitud GET sin el encabezado `Authorization: Bearer [token]`, ¿qué paso del flujo detiene la solicitud y qué código HTTP devuelve? ¿En qué clase Java del proyecto ocurre esa decisión?

La solicitud se detiene en el **Paso 4**, correspondiente al **`JwtAuthFilter`**.

Este filtro verifica si el encabezado `Authorization` contiene un token JWT válido. Si el token no existe o es inválido, Spring Security impide que la petición llegue al controlador.

El servidor normalmente responde con el código **HTTP 401 (Unauthorized)**.

La decisión ocurre dentro del método `doFilterInternal()` de la clase `JwtAuthFilter` del proyecto.

---

## 5. Observando el SQL que Hibernate genera en la consola para el endpoint GET de listado: ¿Hibernate genera un `SELECT` con todos los campos de la tabla o solo los que el DTO necesita? ¿Qué implicaciones de rendimiento tiene esto cuando la tabla tiene 50 columnas?

En una consulta estándar como `findAll()`, Hibernate genera un `SELECT` con todos los campos de la entidad asociada a la tabla.

Si posteriormente se convierte la entidad en un DTO, la consulta ya recuperó todas las columnas desde la base de datos.

Cuando la tabla tiene muchas columnas (por ejemplo, 50), esto puede afectar el rendimiento porque:

- Se transfieren más datos desde PostgreSQL.
- Se consume más memoria.
- Aumenta el tiempo de lectura y procesamiento.
- Se incrementa el tráfico entre la aplicación y la base de datos.

Para mejorar el rendimiento es recomendable utilizar **proyecciones**, **consultas personalizadas** o **DTOs** que recuperen únicamente las columnas realmente necesarias.
