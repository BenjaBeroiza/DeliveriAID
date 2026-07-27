# DeliveriAID

Aplicación móvil de apoyo a personas en situación de violencia de género, bajo
fachada de plataforma de pedidos de comida a domicilio.

Proyecto de Ingeniería Civil en Informática — Universidad de La Frontera.
Especificación completa en [`docs/DeliveriAID_SRS_IEEE830_v2.docx`](docs/DeliveriAID_SRS_IEEE830_v2.docx) (SRS IEEE 830, v2.0).

> El repositorio contiene el SRS y describe la función real del sistema. Si la
> fachada debe sostenerse frente a terceros, el repositorio debe permanecer
> privado.

## Equipo

| Integrante | Rol | Alcance |
| --- | --- | --- |
| Benjamín Beroiza | Backend, integraciones y panel institucional | `backend/`, `packages/contracts/`, adaptador institucional, bot de Telegram, bitácora de auditoría |
| Luis Jaramillo | Desarrollo móvil y experiencia de usuario | `app/`, fachada de delivery, flujo de llamado de auxilio, geolocalización |
| Compartido | Definición y control | Contrato OpenAPI, modelo de datos, CI/CD, revisión cruzada de todo PR, DPIA |

> Esta asignación invierte la de la sección 7.1 del SRS v2.0. El documento debe
> actualizarse para que especificación y repositorio no se contradigan.

## Estructura del monorepo

| Ruta | Contenido | Responsable |
| --- | --- | --- |
| `app/` | Aplicación Flutter (Android) con fachada de delivery | Luis |
| `backend/` | API NestJS, Prisma, colas BullMQ y adaptadores institucionales | Benjamín |
| `panel/` | Panel web React de Central de Turno | Benjamín |
| `packages/contracts/` | Esquema OpenAPI y tipos TypeScript compartidos | Compartido |
| `docs/` | SRS, diagramas, DPIA y decisiones de arquitectura (ADR) | Compartido |
| `.github/workflows/` | Integración y despliegue continuo | Compartido |

## Stack

- **Móvil:** Flutter 3.x (Dart), Android
- **Backend:** Node.js 22 LTS + TypeScript + NestJS
- **Base de datos:** PostgreSQL 16 + PostGIS, ORM Prisma
- **Colas:** BullMQ sobre Redis
- **Autenticación:** Firebase Authentication
- **Panel:** React 19 + Vite + TypeScript + Tailwind
- **Canales:** Telegram Bot API (grammY) · WhatsApp Business Cloud API · Twilio (SMS + Voz)
- **Cartografía:** Google Maps Platform
- **Infraestructura:** Railway/Render · Neon (PostgreSQL) · Upstash (Redis)
- **CI/CD:** GitHub Actions · **Pruebas:** Vitest, flutter_test · **Observabilidad:** Sentry + Pino

Justificación de cada elección y alternativas descartadas: sección 6.2 del SRS.

## Modelo de ramas

Se aplica GitFlow. `main` refleja exclusivamente versiones liberadas; `develop`
es la rama de integración; el trabajo diario ocurre en ramas `feature/*`.

Las convenciones completas —nomenclatura de ramas, Conventional Commits y reglas
de pull request— están en [CONTRIBUTING.md](CONTRIBUTING.md).

## Puesta en marcha

Cada componente documenta su propio arranque en su README:
[`app/`](app/README.md) · [`backend/`](backend/README.md) · [`panel/`](panel/README.md) · [`packages/contracts/`](packages/contracts/README.md)

## Restricciones de diseño no negociables

Derivadas del marco legal (sección 3 del SRS). No son configurables:

1. **Sin captación de audio.** El sistema no graba, transcribe ni almacena audio
   ni comunicaciones. La app no declara `RECORD_AUDIO` (D-01, art. 161-A CP).
2. **Datos del presunto agresor solo por el canal institucional.** Nunca a la red
   de apoyo, nunca en la interfaz, nunca en logs (D-04, art. 4 CPP).
3. **Sin datos sensibles en el dispositivo.** Todo reside en el backend (RNF-02).
4. **Ningún elemento visual revela la función real** de la aplicación (RNF-01).
5. **Bitácora de auditoría de solo anexado**, encadenada por hash (RNF-14).
