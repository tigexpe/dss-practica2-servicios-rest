# Práctica 2 — Orquestación de servicios REST con BPMN 2.0 y Flowable

**Máster en Desarrollo de Software (DSS) · Curso 2026/27**

Aplicación Spring Boot que orquesta servicios REST mediante procesos **BPMN 2.0**
ejecutados por **Flowable**. Incluye dos procesos ejecutables:

- **`flightBooking`** — reserva de vuelos. Comprueba la autorización del empleado y,
  si procede, pide cotización a Iberia y Vueling con una apertura paralela, eligiendo
  la oferta válida más barata y tolerando el fallo HTTP de una aerolínea.
- **`priceNegotiation`** — regateo de precios. Negociación por rondas entre comprador y
  vendedor hasta alcanzar un acuerdo, agotar las rondas o estancarse el precio.

## Requisitos

- Java 21
- Maven 3.9+
- Puerto 8080 libre

## Arranque

```bash
mvn spring-boot:run
```

(o ejecutar `es.ugr.dss.flight.FlightApplication` como *Spring Boot App*). Ejemplo de petición:

```bash
curl -i -X POST http://localhost:8080/api/bookings \
  -H "Content-Type: application/json" \
  --data-binary @requests/authorized.json
```

## Pruebas

```bash
mvn test
```

Detén la aplicación antes de ejecutarlas: las pruebas de integración usan `DEFINED_PORT`
y levantan su propio servidor en el 8080.

## Ejercicio 1 — reserva de vuelos

Tarifa `(base + recargo) × factor` · bases AMS=250, FCO=180, resto=120 · recargos IBERIA=50,
VUELING=25 · factor BUSINESS=2, ECONOMY=1.

| Petición          | Empleado / Destino | Resultado esperado                 |
| ----------------- | ------------------ | ---------------------------------- |
| `authorized.json` | EMP001 / AMS       | QUOTED · VUELING · 275 €            |
| `rejected.json`   | EMP999 / AMS       | REJECTED (sin cotizaciones)         |
| `no-offer.json`   | EMP001 / NONE      | NO_OFFER (sin aerolínea ni precio)  |
| `outage.json`     | EMP001 / FAIL      | QUOTED · IBERIA · 170 €             |
| —                 | EMP002 / AMS       | QUOTED · VUELING · 550 €            |

## Ejercicio 2 — regateo de precios

Catálogo (importes en céntimos):

| Producto | Stock | P0     | Pmin   |
| -------- | ----- | ------ | ------ |
| CAMISA   | 10    | 10000  | 6000   |
| TRAJE    | 3     | 20000  | 16000  |
| ZAPATOS  | 0     | 8000   | 5000   |

Casos de aceptación (producto; presupuesto; maxRondas → resultado):

| Entrada            | Resultado                               |
| ------------------ | --------------------------------------- |
| CAMISA; 10000; 6   | ACUERDO; 6561; 5 rondas                 |
| CAMISA; 7000; 4    | SIN_ACUERDO; 7290; 4; MAX_RONDAS        |
| CAMISA; 6000; 10   | ACUERDO; 6000; 6 rondas                 |
| TRAJE; 20000; 10   | SIN_ACUERDO; 16000; 4; PRECIO_ESTANCADO |
| ZAPATOS; 10000; 6  | ERROR; SIN_EXISTENCIAS; 0 evaluaciones  |
| LIBRO; 10000; 6    | ERROR; PRODUCTO_DESCONOCIDO             |
| CAMISA; 7000; 11   | ERROR; ENTRADA_INVALIDA                 |

El regateo se inicia desde `NegotiationIntegrationTest` con `RuntimeService` y se consulta
el historial al finalizar.

## Estructura

```
src/main/java/es/ugr/dss/flight/
  FlightApplication · Models · BookingController · ProvidersController · HttpPartners · WorkflowDelegates
  negotiation/  NegotiationServices · NegotiationDelegates
src/main/resources/
  application.properties
  processes/  flight-booking.bpmn20.xml · price-negotiation.bpmn20.xml
src/test/java/es/ugr/dss/flight/
  FlightIntegrationTest · ChooseOfferUnitTest
  negotiation/  NegotiationServicesUnitTest · NegotiationIntegrationTest
requests/  authorized.json · rejected.json · no-offer.json · outage.json
```

## Versiones

Java 21 · Spring Boot 3.4.5 · Flowable 7.2.0 · H2 (base de datos en memoria) · Maven 3.9+

## Documentación

La memoria (arquitectura, variables, sincronización, terminación del bucle, manejo de
errores de negocio y los diagramas BPMN) se entrega como documento aparte.