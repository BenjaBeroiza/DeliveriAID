# panel — Central de Turno

SPA autenticada donde el funcionario de turno recibe la denuncia, la visualiza
en mapa, registra el acuse de recibo y gestiona su estado hasta el cierre
(CU-09).

Mientras no exista convenio institucional, este panel emula al receptor real y
permite validar el ciclo completo de la denuncia, incluido el acuse.

Responsable: **Benjamín Beroiza**.

## Stack

React 19 · Vite · TypeScript · Tailwind · Vitest. Consume los tipos generados
desde `packages/contracts/`.

## Alcance

| Pantalla | Requisitos |
| --- | --- |
| Bandeja de denuncias entrantes, ordenadas por prioridad y antigüedad | RF-28 |
| Detalle con ubicación en mapa y acuse de recibo | RF-29 |
| Transición de estados: recibida, en despacho, atendida, cerrada | RF-30 |

## Puesta en marcha

Pendiente: se define en la rama `feature/panel-base`.

## Reglas del módulo

- Es la **única** superficie autorizada para mostrar los datos del presunto
  agresor, y solo al funcionario autenticado (D-04, RNF-13).
- Toda acción sobre una denuncia queda en la bitácora de auditoría con actor,
  marca temporal y origen (RF-31).
