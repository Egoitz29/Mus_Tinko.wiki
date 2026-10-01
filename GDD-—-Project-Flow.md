# GDD - Project Flow

## Flujo general

El flujo principal de Mus TINKO será:

Menú principal  
↓  
Crear sala / Unirse a sala  
↓  
Lobby  
↓  
Asignación de jugadores y parejas  
↓  
Reparto de cartas  
↓  
Fase de Mus  
↓  
Descarte si corresponde  
↓  
Lances  
↓  
Envites y órdagos  
↓  
Resolución de puntos  
↓  
Nueva mano o final de partida  

---

## Antes de la partida

El jugador podrá crear una sala privada o unirse a una sala existente mediante un código.

En el lobby se mostrará:

- Código de sala.
- Jugadores conectados.
- Estado de preparación.
- Opción de comenzar partida.
- Posible uso de bots para completar huecos.

---

## Durante la partida

Durante la partida, el sistema controlará la fase activa, el turno correspondiente y las acciones disponibles.

El jugador solo podrá realizar acciones válidas para el estado actual de la partida.

---

## Final de mano y partida

Al terminar una mano, se mostrará un resumen de puntuación. Si ninguna pareja ha alcanzado la puntuación objetivo, comenzará una nueva mano.

Si una pareja alcanza la puntuación objetivo, se mostrará la pantalla final de partida.