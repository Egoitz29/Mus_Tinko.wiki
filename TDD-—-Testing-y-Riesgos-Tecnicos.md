# TDD - Testing y riesgos técnicos

## Testing

Mus TINKO necesita pruebas porque el Mus tiene muchas reglas, fases y casos especiales.

El testing ayudará a comprobar que el motor de reglas funciona correctamente antes de depender de la interfaz o del online.

---

## Sistemas a probar

Se plantearán pruebas para:

- Creación de baraja.
- Reparto.
- Descarte.
- Grande.
- Chica.
- Pares.
- Juego.
- Punto.
- Envites.
- Órdagos.
- Puntuación.
- Acciones inválidas.
- Bots.
- Reconexión.

---

## Riesgos técnicos

Los principales riesgos del proyecto son:

- Complejidad de las reglas.
- Sincronización online.
- Gestión de desconexiones.
- Bots poco fiables.
- Interfaz móvil confusa.
- Scope demasiado grande.
- Dificultad para probar casos especiales.

---

## Estrategia de reducción de riesgos

Para reducir riesgos se seguirá una estrategia progresiva:

1. Primero desarrollar reglas en local.
2. Después añadir interfaz.
3. Después probar bots.
4. Después integrar networking.
5. Finalmente añadir reconexión y testing más amplio.

---

## Objetivo

El objetivo del testing es detectar errores en la lógica antes de que aparezcan en partida online.