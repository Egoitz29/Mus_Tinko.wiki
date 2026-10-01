# TDD - Arquitectura general

## Enfoque técnico

La arquitectura de Mus TINKO será modular. El proyecto se dividirá en sistemas independientes para facilitar el desarrollo, el mantenimiento y el testing.

La lógica principal no deberá depender directamente de la interfaz ni del sistema online.

---

## Módulos principales

La arquitectura se organizará en módulos como:

- Core.
- Cards.
- Players.
- Teams.
- Rules.
- Turns.
- Bets.
- Score.
- Bots.
- Networking.
- Reconnection.
- UI.
- Tests.

---

## Separación de responsabilidades

Cada módulo tendrá una responsabilidad clara.

Ejemplos:

- Cards gestiona cartas y baraja.
- Rules valida acciones y fases.
- Score calcula puntuación.
- Networking sincroniza la partida.
- UI muestra información y recoge acciones.
- Bots generan acciones automáticas.
- Tests comprueban reglas y casos especiales.

---

## Objetivo técnico

El objetivo es evitar una clase central gigante. El proyecto deberá ser ampliable, testeable y fácil de depurar.