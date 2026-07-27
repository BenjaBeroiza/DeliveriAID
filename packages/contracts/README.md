# packages/contracts — Contrato compartido

Esquema OpenAPI y tipos TypeScript generados desde él, compartidos por
`backend/` y `panel/`. La aplicación Flutter consume el mismo esquema para
generar su cliente Dart.

Responsable: **compartido**.

## Regla de coordinación

El contrato se define y se acuerda **antes** de escribir el código de cada
módulo. Con dos personas trabajando en extremos opuestos del sistema, este es el
único punto de sincronización necesario; mientras se respete, ambos pueden
avanzar sin bloquearse (sección 7.1 del SRS).

Un cambio de contrato y sus implementaciones pueden viajar en un mismo pull
request: para eso se eligió el monorepo.

## Contenido previsto

```
openapi.yaml        Esquema de la API, fuente única de verdad
src/                Tipos TypeScript generados
```

## Puesta en marcha

Pendiente: se define en la rama `chore/contracts-openapi` (Sprint 1).

## Riesgo que este paquete mitiga

«Divergencia entre las dos ramas de trabajo por un contrato de API mal
definido» — impacto medio, sección 7.7 del SRS.
