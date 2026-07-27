# app — Aplicación móvil DeliveriAID

Aplicación Flutter (Android) con fachada de plataforma de pedidos de comida.
Bajo esa fachada permite activar un llamado de auxilio en un máximo de tres
toques.

Responsable: **Luis Jaramillo**.

## Stack

Flutter 3.x (Dart) · Firebase Auth · Google Maps Platform · flutter_test +
integration_test.

## Alcance

| Área | Requisitos |
| --- | --- |
| Fachada de delivery y sistema de skins | RF-05 a RF-09 |
| Autenticación en cliente | RF-03 |
| Gestión de contactos de confianza | RF-10 |
| Llamado de auxilio y regla de tres toques | RF-11, RNF-04 |
| Geolocalización y mapa | RF-08, RF-24 |
| Estados disfrazados e historial | RF-14, RF-21 |
| Minimización de permisos | RNF-16 |

## Puesta en marcha

Pendiente: se define en la rama `feature/app-base` (Sprint 1).

## Reglas del módulo

- **RNF-01:** ningún ícono, texto, notificación ni nombre puede insinuar una
  función de seguridad o emergencia. Aplica también al nombre del paquete.
- **RNF-02:** ningún dato sensible se almacena localmente. Sin caché de
  denuncias, contactos ni ubicación en disco.
- **RNF-16:** el manifiesto no declara `RECORD_AUDIO`, `CAMERA` ni
  `READ_CONTACTS`. Cualquier dependencia que los exija se rechaza.
- **RNF-04:** el llamado de auxilio no puede superar los tres toques desde la
  apertura de la aplicación.
- Los datos del presunto agresor nunca se muestran en la interfaz (D-04).
