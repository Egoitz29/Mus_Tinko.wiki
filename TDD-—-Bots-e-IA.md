# TDD - Bots y reconexión

## Bots

Los bots serán jugadores controlados por el sistema. Su función principal será completar partidas o sustituir temporalmente a jugadores desconectados.

El bot deberá ser capaz de actuar según la fase actual de la partida.

---

## Acciones posibles del bot

Un bot podrá:

- Decidir Mus o No hay Mus.
- Seleccionar cartas para descartar.
- Pasar.
- Envidar.
- Querer.
- No querer.
- Reaccionar a un órdago.
- Participar en la puntuación de la mano.

Todas sus acciones deberán pasar por el motor de reglas, igual que las acciones de un jugador humano.

---

## Reconexión

El sistema de reconexión permitirá que un jugador vuelva a la partida después de perder conexión.

Si un jugador se desconecta:

- Se conservará su estado.
- Se avisará al resto de jugadores.
- Se esperará durante un tiempo.
- Se podrá activar un bot temporal.
- Si el jugador vuelve, recuperará su mano, equipo, turno y estado.

---

## Objetivo

El objetivo es que una desconexión no rompa automáticamente la partida. El sistema debe mantener la continuidad y permitir recuperar el control cuando sea posible.