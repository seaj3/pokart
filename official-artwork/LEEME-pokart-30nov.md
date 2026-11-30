# Artes oficiales — qué sale de PokéAPI y qué no

Casi todo lo que hay en `official-artwork/` (y en su `shiny/`) viene del
repositorio **PokeAPI/sprites**, sin tocar: mismo dibujo, mismo lienzo de
475×475, solo convertido a **WebP sin pérdida**.

Este archivo lista **lo que NO sale de ahí**, para no perderle la pista.

La regla: los archivos de esta lista están en la misma carpeta que los demás,
con el mismo patrón de nombre (`número-forma` en minúsculas). El día que
PokéAPI publique el arte oficial de alguno, **se reemplaza el archivo y se
borra su línea de aquí**. No hay que tocar nada en la app.

---

## De otras fuentes

Arte oficial de Pokémon, pero que PokéAPI no tiene.

| Archivo | Qué es | De dónde sale |
|---|---|---|
| `25-pokopia.webp` | Palidachu | Pokémon Pokopia |
| `143-pokopia.webp` | Musgorlax | Pokémon Pokopia |
| `235-pokopia.webp` | Maestro Smeargle | Pokémon Pokopia |
| `465-pokopia.webp` | Profesor Tangrowth | Pokémon Pokopia |
| `479-pokopia.webp` | DJ Rotom | Pokémon Pokopia |
| `820-pokopia.webp` | Chef Greedent | Pokémon Pokopia |
| `959-pokopia.webp` | Tinkaton Manitas | Pokémon Pokopia |

---

## Creados para este repositorio

No existen en ninguna parte: están hechos a partir del arte de al lado.

| Archivo | Qué es | Cómo está hecho |
|---|---|---|
| `shiny/25-pokopia.webp` | Palidachu variocolor | Pokopia no tiene variocolor. Hecho con una rampa de cinco violetas aplicada por luminancia, siguiendo el lore del personaje (perdió su energía) |
| `shiny/143-pokopia.webp` | Musgorlax variocolor | El musgo, más fresco; la flor de la cabeza, rosa |
| `shiny/235-pokopia.webp` | Maestro Smeargle variocolor | Con el salto de color del Smeargle variocolor oficial |
| `shiny/465-pokopia.webp` | Profesor Tangrowth variocolor | Con el salto de color del Tangrowth variocolor oficial |
| `shiny/479-pokopia.webp` | DJ Rotom variocolor | Con el salto de color del Rotom variocolor oficial |
| `shiny/820-pokopia.webp` | Chef Greedent variocolor | Con el salto de color del Greedent variocolor oficial |
| `shiny/959-pokopia.webp` | Tinkaton Manitas variocolor | Con el salto de color del Tinkaton variocolor oficial |

---

## Reservados, todavía sin archivo

El nombre ya está decidido y la app ya lo busca; falta poner la imagen.

| Archivo | Qué es |
|---|---|
| `791-radiant-sun.webp` | Solgaleo, fase sol |
| `792-full-moon.webp` | Lunala, fase luna llena |
| `716-neutral.webp` | Xerneas, modo relajado |
| `775-form-1.webp` | Komala pálido |
| `1026.webp` … `1033.webp` | Reservados a la décima generación, sin anunciar |

Y a estos les falta solo el variocolor:

| Archivo | Qué es |
|---|---|
| `shiny/10158.webp` | Pikachu inicial |
| `shiny/10159.webp` | Eevee inicial |
| `shiny/10277.webp` | Terapagos Astral |
