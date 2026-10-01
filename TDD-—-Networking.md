# TDD - Networking y salas online

## Descripción

El sistema online permitirá que cuatro jugadores participen en una misma partida mediante salas privadas.

Cada sala tendrá un código que otros jugadores podrán introducir para unirse.

---

## Funciones principales

El sistema deberá permitir:

- Crear sala.
- Generar código.
- Unirse mediante código.
- Mostrar jugadores conectados.
- Sincronizar estado de lobby.
- Iniciar partida.
- Enviar acciones de jugador.
- Recibir actualizaciones de partida.
- Mantener el estado sincronizado.

---

## Autoridad lógica

La partida deberá tener una autoridad lógica encargada de validar acciones y evitar estados inconsistentes.

Esto significa que los clientes no deberán decidir por separado el resultado de las reglas. Las acciones se enviarán al sistema responsable y se validarán antes de aplicarse.

---

## Riesgos principales

Los principales riesgos del networking son:

- Desincronización.
- Pérdida de conexión.
- Acciones duplicadas.
- Orden incorrecto de eventos.
- Jugadores que actúan fuera de turno.
- Dificultad para probar todos los casos.

---

## Objetivo

El objetivo no es crear una infraestructura online compleja, sino un prototipo estable que demuestre salas privadas, acciones sincronizadas y gestión correcta del estado de partida.