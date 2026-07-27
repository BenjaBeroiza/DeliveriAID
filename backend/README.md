# backend — API DeliveriAID

API NestJS que concentra toda la lógica del sistema: usuarias y consentimientos,
catálogo de categorías de riesgo, registro de llamados, composición de la
denuncia conforme al art. 174 CPP, colas de envío y bitácora de auditoría.

Responsable: **Benjamín Beroiza**.

## Stack

Node.js 22 LTS · TypeScript · NestJS · Prisma · PostgreSQL 16 + PostGIS ·
BullMQ sobre Redis · Firebase Admin · grammY (Telegram) · Pino · Vitest.

## Módulos previstos

| Módulo | Requisitos | Descripción |
| --- | --- | --- |
| `auth` | RF-01 a RF-04 | Verificación del token de Firebase, perfil y consentimientos. |
| `catalogo` | RF-07, RNF-08 | Categorías de riesgo y su mapeo a productos, administrable sin desplegar código. |
| `llamado` | RF-11, RF-23 | Registro del llamado, folio único e idempotencia de la solicitud. |
| `denuncia` | RF-22, RF-24, RF-25 | Composición del documento estructurado según art. 174 CPP. |
| `notificacion` | RF-12 | Bot de Telegram, ubicación en vivo con `live_period`. |
| `institucional` | RF-13, RF-26, RF-27 | Adaptador (Strategy) y sus cuatro proveedores, escalamiento y cola persistente. |
| `panel` | RF-28 a RF-30 | Endpoints de la Central de Turno: recepción, acuse y cambio de estado. |
| `auditoria` | RF-31, RNF-14 | Bitácora de solo anexado, encadenada por hash. |

## Adaptador institucional (sección 6.3 del SRS)

Cuatro implementaciones tras una interfaz única. El resto del sistema desconoce
cuál está activa; se selecciona por variable de entorno.

- `MockInstitutionalProvider` — entrega al panel propio. Por defecto en desarrollo y en la demostración académica.
- `WhatsAppCloudProvider` — plantilla aprobada por Meta hacia un número habilitado.
- `TwilioSmsProvider` — primer respaldo automático.
- `TwilioVoiceProvider` — segundo respaldo: llamada con mensaje pregrabado.

## Puesta en marcha

Pendiente: se define en la rama `feature/backend-base` (Sprint 1).

## Reglas del módulo

- El contrato OpenAPI en `packages/contracts/` se acuerda **antes** de implementar.
- Ningún endpoint acepta, procesa ni almacena audio (D-01).
- `tercero_señalado` se cifra con clave independiente y jamás aparece en logs,
  respuestas a la app ni mensajes a la red de apoyo (D-04, RNF-13).
- Sin cola persistente no hay envío: un reinicio no puede perder una denuncia (RF-27).
