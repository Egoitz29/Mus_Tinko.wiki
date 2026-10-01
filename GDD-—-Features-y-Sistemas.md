# GDD - Features y sistemas

## Sistemas principales

Mus TINKO estará formado por varios sistemas conectados entre sí. Cada sistema tendrá una responsabilidad concreta para evitar una estructura desordenada o difícil de mantener.

---

## Lista de sistemas

Los sistemas principales serán:

- Sistema de cartas.
- Sistema de salas privadas.
- Sistema de lobby.
- Sistema de parejas.
- Motor de reglas.
- Sistema de turnos.
- Fase de Mus.
- Sistema de descarte.
- Sistema de lances.
- Sistema de envites.
- Sistema de órdago.
- Sistema de puntuación.
- Sistema de bots.
- Sistema de reconexión.
- Interfaz de partida.
- Sistema de ayuda.
- Sistema de testing.

---

## Objetivo de los sistemas

El objetivo es que cada sistema pueda desarrollarse, probarse y corregirse de forma independiente.

Por ejemplo, el motor de reglas no debe depender directamente de la interfaz. La UI solicitará acciones, pero será el motor de reglas quien decida si son válidas.

---

## Importancia técnica

Estos sistemas permiten justificar la complejidad del proyecto. Mus TINKO no se basa solo en mostrar cartas en pantalla, sino en construir una arquitectura capaz de gestionar reglas, turnos, online, bots, reconexión y validación automática.