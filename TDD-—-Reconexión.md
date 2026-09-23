# TDD — Reconexión

El sistema debe contemplar la pérdida temporal de conexión de un jugador.

Flujo general:

1. Detectar la desconexión.
2. Mantener el estado del jugador.
3. Informar al resto de jugadores.
4. Esperar una posible reconexión.
5. Utilizar un bot temporalmente si es necesario.
6. Devolver el control al jugador cuando vuelva a conectarse.