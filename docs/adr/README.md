# Decisiones de arquitectura (ADR)

Un archivo por decisión, numerado y en orden cronológico:
`0001-titulo-en-minusculas.md`.

Una ADR se escribe cuando una decisión es costosa de revertir o cuando alguien
podría preguntar más adelante «¿por qué está hecho así?». No se edita una vez
aceptada: si se revierte, se escribe una nueva ADR que la supersede y se marca
la anterior como *Superseded by ADR-XXXX*.

## Plantilla

```markdown
# ADR-XXXX — Título

- **Estado:** Propuesta | Aceptada | Rechazada | Superseded by ADR-YYYY
- **Fecha:** AAAA-MM-DD
- **Decide:** nombre

## Contexto
Qué problema obliga a decidir. Restricciones aplicables.

## Decisión
Qué se decidió, en una frase.

## Alternativas consideradas
Qué más se evaluó y por qué se descartó.

## Consecuencias
Qué se gana, qué se pierde, qué queda pendiente.
```

## Decisiones ya tomadas en el SRS

Las decisiones D-01 a D-05 (sección 3.7 del SRS v2.0) ya están documentadas y
fundamentadas en el propio documento. No se replican aquí; las ADR cubren las
decisiones técnicas posteriores al SRS.
