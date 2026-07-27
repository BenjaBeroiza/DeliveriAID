# Guía de contribución

Convenciones de trabajo del repositorio DeliveriAID. Derivadas de las secciones
7.3 y 7.4 del SRS v2.0.

## Modelo de ramas (GitFlow)

| Rama | Origen | Destino de fusión | Propósito y reglas |
| --- | --- | --- | --- |
| `main` | — | — | Solo versiones liberadas. Protegida: sin escritura directa, requiere PR aprobado y CI en verde. Cada fusión se etiqueta con una versión SemVer. |
| `develop` | `main` | — | Rama de integración; estado acumulado de la próxima versión. Protegida: requiere PR con al menos una aprobación del otro integrante. |
| `feature/*` | `develop` | `develop` | Una rama por requisito o grupo cohesionado. Vida corta: idealmente menos de cinco días. |
| `fix/*` | `develop` | `develop` | Corrección de un defecto detectado en integración, aún no liberado. |
| `release/*` | `develop` | `main` y `develop` | Estabilización previa a la entrega: congelación de alcance, corrección de defectos, versión y changelog. Sin funcionalidades nuevas. |
| `hotfix/*` | `main` | `main` y `develop` | Corrección urgente sobre una versión ya liberada. Incrementa la versión de parche. |

### Nomenclatura

Siempre en minúsculas y con guiones. Incluir el identificador del requisito
produce trazabilidad directa entre SRS, rama, pull request y commit.

```
feature/RF-11-llamado-auxilio
feature/RF-13-adaptador-institucional
fix/RF-26-escalamiento-sms
release/1.0.0
hotfix/1.0.1-fallo-cola-envios
```

Las ramas de infraestructura sin requisito asociado usan el prefijo `chore/`
(por ejemplo `chore/ci-cd`).

## Commits

Se adopta [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/),
que permite generar el changelog y derivar la versión SemVer del historial.

| Tipo | Uso | Ejemplo |
| --- | --- | --- |
| `feat` | Nueva funcionalidad | `feat(denuncia): componer payload segun art. 174 CPP` |
| `fix` | Corrección de defecto | `fix(telegram): corregir extension de live_period` |
| `docs` | Documentación | `docs(srs): agregar seccion de marco legal` |
| `refactor` | Cambio interno sin alterar comportamiento | `refactor(adaptador): extraer interfaz comun` |
| `test` | Pruebas | `test(envio): cubrir reintentos con backoff` |
| `chore` | Configuración, dependencias, CI | `chore(ci): agregar workflow de lint` |
| `perf` | Mejora de rendimiento | `perf(mapa): reducir frecuencia de polling GPS` |

El asunto va en imperativo, en minúscula y sin punto final.

## Pull requests

1. Todo cambio ingresa a `develop` mediante pull request. No se permite escritura
   directa en `develop` ni en `main`.
2. Cada PR requiere la aprobación del otro integrante. Con dos personas, esta
   regla es también el mecanismo de transferencia de conocimiento.
3. La descripción referencia los requisitos implementados (por ejemplo
   «Implementa RF-22 y RF-23») y describe cómo se verificó el cambio.
4. La CI debe estar en verde antes de fusionar: lint, compilación y pruebas.
5. **Squash merge** hacia `develop` para mantener un historial legible;
   **merge commit** hacia `main` para preservar la trazabilidad de la versión.
6. Las ramas se eliminan tras la fusión.

## Contrato de API

El contrato OpenAPI vive en `packages/contracts/` y **se acuerda antes de
escribir el código** de cada módulo. Con dos personas trabajando en extremos
opuestos del sistema, el contrato es el único punto de sincronización necesario;
mientras se respete, ambos pueden avanzar sin bloquearse.

> La sección 7.1 del SRS ubica `openapi.yaml` en `/docs` y la 7.2 en
> `/packages/contracts`. Se resuelve a favor de `packages/contracts/`, porque
> desde ahí se generan los tipos TypeScript. Corregir la sección 7.1 del SRS.

## Antes de abrir un pull request

```bash
git checkout develop && git pull --ff-only origin develop
git checkout tu-rama && git rebase develop
```

Traer `develop` antes de abrir el PR evita conflictos acumulados y garantiza que
la CI evalúe el código contra el estado real de integración.

## Reglas que no se negocian en revisión

Derivadas del marco legal (sección 3 del SRS). Un PR que las incumpla se rechaza
sin discusión:

- Ningún endpoint, permiso ni dependencia relacionada con captación o
  almacenamiento de audio (D-01).
- Los datos del presunto agresor no aparecen en logs, notificaciones, respuestas
  a la app ni mensajes a la red de apoyo (D-04, RNF-13).
- Ningún secreto, credencial ni token se versiona. Solo `.env.example` con
  claves vacías.
- Ningún dato sensible se persiste en el dispositivo (RNF-02).
