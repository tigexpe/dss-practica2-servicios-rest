# Memoria — Práctica 2: Orquestación de servicios REST con BPMN 2.0 y Flowable

**DSS · Curso 2026/27**

## Arquitectura general

La aplicación orquesta servicios REST mediante procesos BPMN ejecutados por Flowable: el código Java no coordina el flujo, solo lo arranca y recoge su resultado.

Al arrancar, Spring Boot levanta el contenedor y el Tomcat embebido (puerto 8080), y Flowable auto-despliega los modelos `*.bpmn20.xml` de `src/main/resources/processes/`. Cada `serviceTask` del modelo se enlaza con un bean de Spring por su nombre mediante `flowable:delegateExpression="${nombreBean}"`.

El recorrido de una reserva de vuelo es: `POST /api/bookings` → `BookingController` valida campos y fechas y arranca el proceso `flightBooking` con `RuntimeService` → Flowable recorre el modelo y, en cada tarea, ejecuta su delegado Java → al terminar, el controlador recupera las variables del historial (`HistoryService`) y construye el `TravelResult`. El regateo sigue el mismo patrón, pero se inicia desde una prueba de integración con `RuntimeService` y se consulta el historial al finalizar.

La idea de fondo es la inversión de control: el bucle principal lo tiene el motor BPMN, que llama al código Java cuando el flujo pasa por cada caja.

## Estructura y archivos de la solución

Resumen de lo creado y modificado sobre el proyecto de partida.

**Modificados:**

- `WorkflowDelegates.java` — `quoteIberia` adaptado (solo guarda su propia oferta) y añadidos `quoteVueling` y `chooseOffer`.
- `src/main/resources/processes/flight-booking.bpmn20.xml` — el camino autorizado pasa de "solo Iberia" a *split* paralelo → Iberia + Vueling → *join* → `chooseOffer`.
- `FlightIntegrationTest.java` — pruebas reforzadas con aerolínea y precio exactos y el caso de fallo de Vueling.

**Nuevos (paquete `es.ugr.dss.flight.negotiation`):**

- `NegotiationServices.java` — `Catalog`, `Buyer`, `Seller`.
- `NegotiationDelegates.java` — `validateNegotiation`, `checkStock`, `initNegotiation`, `evaluateBuyer`, `nextOffer`, `applyOffer`, `buildAgreement`, `buildMaxRondas`, `buildStalled`.
- `src/main/resources/processes/price-negotiation.bpmn20.xml` — proceso `priceNegotiation` con el bucle.
- `NegotiationServicesUnitTest.java` y `NegotiationIntegrationTest.java` (prueba del profesor), en `src/test/java/es/ugr/dss/flight/negotiation/`.

**Reutilizados sin cambios:** `FlightApplication`, `Models`, `BookingController`, `ProvidersController`, `HttpPartners`, `application.properties` y los `requests/*.json`.

## Variables del proceso de vuelos

Cada aerolínea guarda su oferta en variables propias para que las cotizaciones nunca se pisen entre sí.

- **Conservadas del inicio:** `employeeId`, `destination`, `departureDate`, `returnDate`, `authorized` y `travelClass` (esta última la fija `checkEmployee`).
- **Por proveedor:** `iberiaAvailable`, `iberiaPrice`, `iberiaFailed` y sus equivalentes `vueling*`. Al estar separadas, un fallo de un proveedor no puede sobrescribir la oferta del otro.
- **Tipos:** los importes son `BigDecimal` en euros y se comparan con `compareTo`, no con `long` ni céntimos.

Los delegados son beans *singleton* (una sola instancia para todas las peticiones), así que el estado de cada reserva vive en las variables del proceso (`DelegateExecution`), nunca en campos mutables de la clase; de lo contrario, dos reservas simultáneas se corromperían entre sí.

## Sincronización con compuertas paralelas

La rama autorizada abre las dos cotizaciones con una compuerta paralela y las vuelve a unir antes de elegir.

El `parallelGateway` de apertura (*split*) activa a la vez `quoteIberia` y `quoteVueling`; el de cierre (*join*) espera a que **ambas** ramas terminen antes de pasar a `chooseOffer`. Esa sincronización garantiza que, al elegir, ya existan las variables de los dos proveedores.

Matiz importante para la evaluación: en esta configuración síncrona el paralelismo es de **modelado**, no de **ejecución**. Flowable recorre una rama tras otra en el mismo hilo; no hay dos llamadas HTTP simultáneas. La concurrencia real exigiría tareas asíncronas, *jobs* y transacciones, que quedan fuera del alcance de la práctica.

![Diagrama del proceso flightBooking](flight-booking-diagram.png)

## Selección de oferta y tolerancia a fallos

`chooseOffer` elige la oferta válida más barata y el proceso sobrevive al fallo de una aerolínea.

Una oferta es **válida** si está disponible y tiene precio. Entre dos válidas gana la más barata; en caso de empate se elige IBERIA (comparación `compareTo <= 0`). Si solo una es válida, se devuelve esa; si no hay ninguna, el resultado es `NO_OFFER` con aerolínea y precio a `null`, y el `detail` distingue la *no disponibilidad* del *fallo de consulta HTTP*.

Los empleados y las aerolíneas son endpoints REST de la propia aplicación (`ProvidersController`), invocados por `HttpPartners` con `RestClient` aunque compartan JVM y puerto; se conserva ese mecanismo HTTP. Un empleado desconocido devuelve 404 y `checkEmployee` lo convierte en rechazo.

Tolerancia a fallos: con destino `FAIL`, Vueling responde HTTP 503; `quoteVueling` captura la excepción, marca `vuelingFailed` y deja continuar el proceso hasta `chooseOffer`. Como las variables están separadas, el fallo de Vueling no borra la oferta de Iberia.

| Petición | Empleado / Destino | Resultado |
| --- | --- | --- |
| authorized | EMP001 / AMS | QUOTED · VUELING · 275 € |
| rejected | EMP999 / AMS | REJECTED (sin cotizaciones) |
| no-offer | EMP001 / NONE | NO_OFFER (sin aerolínea ni precio) |
| outage | EMP001 / FAIL | QUOTED · IBERIA · 170 € |
| business | EMP002 / AMS | QUOTED · VUELING · 550 € |

## Variables y catálogo del regateo

El regateo trabaja en céntimos enteros (`long`), una representación independiente de los euros en `BigDecimal` del ejercicio de vuelos.

- **Entrada:** `producto` (String), `presupuestoCentimos` (Long), `maxRondas` (Integer).
- **Estado:** `precioInicial`, `precioMinimo`, `precioActual`, `precioNuevo` (Long); `ronda` (Integer); `aceptable` (Boolean).
- **Salida:** `estado`, `ultimoPrecioCentimos`, `rondasEvaluadas`, `motivo`.

Las variables numéricas se leen con `Number.longValue()` / `intValue()` para no suponer el tipo concreto que devuelve el motor. El catálogo es un bean Java local (`Catalog`) con un `Map` inmutable de producto a `(stock, P0, Pmin)`, que `checkStock` consulta; no hay servicio externo.

| Producto | Stock | P0 (cént.) | Pmin (cént.) |
| --- | --- | --- | --- |
| CAMISA | 10 | 10000 | 6000 |
| TRAJE | 3 | 20000 | 16000 |
| ZAPATOS | 0 | 8000 | 5000 |

## El bucle BPMN y su terminación

Tres compuertas exclusivas encadenadas modelan la negociación por rondas, con un retorno explícito en el diagrama.

La secuencia es: `validateNegotiation` → `checkStock` → `initNegotiation` (fija `precioActual = P0`, `ronda = 1`) → `buyer` (evalúa `aceptable`) → **¿acepta?** → **¿límite de rondas?** → **¿precio estancado?** → `applyOffer`, que aplica el nuevo precio, incrementa `ronda` y **vuelve a `buyer`**. `nextOffer` solo *calcula* `precioNuevo`; `applyOffer` lo *aplica*: esa separación permite preguntar por el estancamiento antes de pisar el precio anterior.

Reglas: el comprador acepta si `precioActual ≤ presupuesto` y `precioActual ≤ (70 × P0) / 100`; el vendedor ofrece `max(Pmin, (90 × precioActual) / 100)`, con división entera. El orden de las preguntas codifica la prioridad: primero la aceptación (ACUERDO), luego el límite (MAX_RONDAS) **antes** que el estancamiento (PRECIO_ESTANCADO).

La terminación está garantizada: hay como máximo `maxRondas` evaluaciones y el precio nunca sube; cuando se topa en `Pmin`, la pregunta del estancamiento corta el bucle. Ejemplo (CAMISA, presupuesto 7000): precios evaluados 10000, 9000, 8100, 7290 y 6561, con acuerdo en la quinta ronda. Cada decisión de continuidad es visible en el modelo BPMN, no escondida en un delegado Java.

![Diagrama del proceso priceNegotiation](price-negotiation-diagram.png)

## Errores de negocio y eventos de borde

Los fallos de negocio se señalan con `BpmnError` y se capturan con eventos de error de borde; no son excepciones Java.

Un `BpmnError` (`org.flowable.engine.delegate.BpmnError`) es una señal controlada que el motor enruta a un evento de error de borde del diagrama. Una excepción Java técnica, en cambio, rompería el proceso y debe quedar visible en el diagnóstico. El modelo declara tres `<error>` con su `errorCode` y un `boundaryEvent` que captura cada uno y lleva a un final de ERROR limpio:

- **ENTRADA_INVALIDA** en `validateNegotiation`: presupuesto ≤ 0 o `maxRondas` fuera de 1–10.
- **SIN_EXISTENCIAS** en `checkStock`: stock 0.
- **PRODUCTO_DESCONOCIDO** en `checkStock`: producto fuera del catálogo.

El delegado fija `estado = ERROR` y `motivo` antes de lanzar el error, y `rondasEvaluadas` se inicializa a 0 al principio, de modo que los casos de error terminan con 0 evaluaciones y sin precio negociado. Un resultado `SIN_ACUERDO`, por el contrario, recorre flujos normales del proceso, no un error.

## Reproducibilidad y pruebas

**Versiones:** Java 21, Spring Boot 3.4.5, Flowable 7.2.0, H2 en memoria, Maven 3.9+.

**Arranque y pruebas:** `mvn spring-boot:run` (o ejecutar `FlightApplication`) con el puerto 8080 libre; `mvn test` para las pruebas. Las de integración usan `DEFINED_PORT` y levantan su propio servidor, así que hay que detener la aplicación antes de ejecutarlas. H2 es en memoria con historial `full`, lo que permite recuperar las variables de una instancia ya finalizada.

**Cobertura:**

- *Vuelos:* 6 pruebas de integración (aerolínea y precio exactos, fallo de Vueling conservando Iberia, fechas inválidas) y 2 unitarias (empate → IBERIA y ausencia de ofertas).
- *Regateo:* `NegotiationIntegrationTest` con los 10 casos de aceptación y trazas por consola (resultado, actividades recorridas y evolución del precio por instancia), más 2 unitarias de las reglas de comprador y vendedor.

**Entrega:** excluir `target/`; incluir ambos modelos con BPMN DI y las capturas de los diagramas.
