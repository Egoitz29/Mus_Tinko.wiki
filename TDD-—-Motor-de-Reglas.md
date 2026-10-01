# TDD - Motor de reglas

## Descripción

El motor de reglas será uno de los núcleos técnicos del proyecto. Se encargará de validar acciones, controlar fases, gestionar turnos, resolver lances y calcular resultados.

Este sistema estará separado de la interfaz. La UI podrá solicitar una acción, pero no decidirá si esa acción es válida.

---

## Responsabilidades

El motor de reglas deberá comprobar:

- Si el jugador puede actuar.
- Si es su turno.
- Si la acción pertenece a la fase actual.
- Si existe un envite pendiente.
- Si se puede aceptar o rechazar una apuesta.
- Qué pareja gana cada lance.
- Cuántos puntos deben sumarse.
- Si la partida debe continuar o finalizar.

---

## Fases principales

El motor deberá controlar fases como:

- Reparto.
- Mus.
- Descarte.
- Grande.
- Chica.
- Pares.
- Juego o Punto.
- Puntuación.
- Fin de mano.
- Fin de partida.

---

## Importancia

El motor de reglas será clave para evitar errores y para que el sistema online funcione de forma fiable.