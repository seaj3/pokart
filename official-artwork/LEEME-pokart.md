# Artes oficiales — qué sale de PokéAPI y qué no

Casi todo lo de `official-artwork/` y de `shiny/` viene de **PokeAPI/sprites** tal cual,
con el mismo lienzo de 475×475 y convertido a WebP sin pérdida. Aquí se anota lo que **no**.

Los archivos van en minúsculas, con el patrón `número-forma.webp`. **Cuando PokéAPI
publique el arte oficial de alguno, se reemplaza el archivo y se borra su fila de aquí.**
La app no hay que tocarla.

---

## De otras fuentes

Están en la carpeta principal.

| Archivo | Qué es | De dónde sale |
|---|---|---|
| `25-pokopia.webp` | Palidachu | Pokémon Pokopia |
| `143-pokopia.webp` | Musgorlax | Pokémon Pokopia |
| `235-pokopia.webp` | Maestro Smeargle | Pokémon Pokopia |
| `465-pokopia.webp` | Profesor Tangrowth | Pokémon Pokopia |
| `479-pokopia.webp` | DJ Rotom | Pokémon Pokopia |
| `820-pokopia.webp` | Chef Greedent | Pokémon Pokopia |
| `959-pokopia.webp` | Tinkaton Manitas | Pokémon Pokopia |
| `869-pokopia.webp` | LaKremie | Pokémon Pokopia, DLC «Accesorios Asombrosos» |
| `25-windychu.webp` | Sr. Vientachu | Pokémon Pokopia |
| `25-wavychu.webp` | Sra. Olachu | Pokémon Pokopia |
| `172-ukulele.webp` | Pichu Kelele | Fuera de PokéAPI |
| `521-female.webp` | Unfezant hembra | pokemon.com (`521_f2.png`); PokéAPI no tiene arte de hembra |
| `shiny/521-female.webp` | Unfezant hembra variocolor | Igual, fuera de PokéAPI |

---

## Creados para este repositorio

No existen en ninguna otra parte: se fabricaron aquí.

| Archivo | Qué es | Cómo está hecho |
|---|---|---|
| `shiny/25-pokopia.webp` | Palidachu variocolor | Pokopia no tiene variocolor. Rampa de cinco violetas aplicada por luminancia, siguiendo el lore |
| `shiny/143-pokopia.webp` | Musgorlax variocolor | Musgo más fresco y flor de la cabeza rosa |
| `shiny/235-pokopia.webp` | Maestro Smeargle variocolor | Con el salto de color del Smeargle variocolor oficial |
| `shiny/465-pokopia.webp` | Profesor Tangrowth variocolor | Con el salto de color del Tangrowth variocolor oficial |
| `shiny/479-pokopia.webp` | DJ Rotom variocolor | Con el salto de color del Rotom variocolor oficial |
| `shiny/820-pokopia.webp` | Chef Greedent variocolor | Con el salto de color del Greedent variocolor oficial |
| `shiny/959-pokopia.webp` | Tinkaton Manitas variocolor | Con el salto de color del Tinkaton variocolor oficial |
| `shiny/172-ukulele.webp` | Pichu Kelele variocolor | Con el salto de color del Pichu variocolor. El ukelele azul NO se tiñe: es un objeto |
| `shiny/869-pokopia.webp` | LaKremie variocolor | Con el salto de color del Alcremie variocolor oficial, aplicado SOLO a la nata y al chocolate |

### PROVISIONAL — sustituir cuando PokéAPI lo publique

| Archivo | Qué es | De dónde sale |
|---|---|---|
| `shiny/10318.webp` | Mega-Magearna vetusta variocolor | Imagen de Seaj, fuera de PokéAPI. **Provisional** |
| `shiny/10322.webp` | Mega-Tatsugiri curvada variocolor | Teñido aquí a partir de `10324`. **Provisional** |
| `shiny/10323.webp` | Mega-Tatsugiri lánguida variocolor | Teñido aquí a partir de `10324`. **Provisional** |
| `shiny/10309.webp` | Mega-Garchomp Z variocolor | Teñido aquí con una captura de Seaj. **Provisional** |

Venía a 384×384 con márgenes; aquí está **escalada ×1,34 y centrada en 475×475**,
sin recortar nada, para que la figura quede a la misma altura que en el arte normal.
Es el arte variocolor de verdad, pero **de otro render**: su iluminación es más
apagada que la del normal y los engranajes salen a otro ángulo, así que al alternar
normal/variocolor en la ficha se nota un pequeño salto.

Se descartó teñir el arte normal con sus colores: al estar el render más oscuro, el
teñido arrastraba la penumbra a todo el dibujo y el dorado se perdía.

**Los dos Tatsugiri**, en cambio, salieron bien y sin imagen de fuera. El truco: el
**Mega-Tatsugiri recto SÍ tiene su variocolor** (`shiny/10324.webp`), y los tres son el
MISMO dibujo con otro Tatsugiri delante. De ese par se saca el mapa de color —encajan
píxel a píxel— y se aplica a los otros dos: el rosa pasa a blanco, el amarillo a naranja
y el marrón se queda.

Buscar el equivalente de cada color POR COLOR dio tres versiones malas seguidas, todas
por lo mismo: dos objetos distintos pueden compartir el mismo tono y el oficial tratarlos
al revés. El naranja de las huevas (234,77,37) **se queda igual** y el de la franja del
pez (236,103,51) **se vuelve marrón**, y están a trece puntos. Decidiéndolo píxel a
píxel, media zona cae de un lado y media del otro: eso es el punteado que se veía.

El método bueno trabaja POR ZONAS, y está en `rehacer.py` y `zonas.py`, fuera del
proyecto. Por orden:

1. **Partir el dibujo en zonas.** Cada mancha cercada por su contorno, que para eso es
   arte de línea. El corte está en un salto de color de 80: con 90 las huevas quedaban
   dentro de la mancha del pez de debajo, y con 75 **se volvía blanco medio charco**.
2. **Emparejar cada zona con la suya del par** por su color dominante, y darle a la zona
   entera el mismo trato: o cambia entera o se queda entera.
3. **Una mancha pequeña que no se parezca a nada del par** —un brillo del lomo— no se
   empareja sola: hace lo que haga la mancha grande que la contiene. Sin esto salían
   lunares rosas en el pez blanco.
4. **Base provisional para todo lo que no sea zona**: lo que el par haga de media con un
   color así, pesando por cuántos píxeles respaldan cada respuesta. Lo importante es que
   ningún píxel quede crudo, para que todos sirvan de apoyo en el paso siguiente.
5. **Las mezclas, en dos pasadas.** A cada píxel de contorno se le busca qué mezcla de
   dos vecinos explica su color y se le da esa misma mezcla de lo que les tocó a ellos.
   Primero apoyándose SOLO en las manchas, que es lo fiable; después, lo que quede, con
   todo lo que tenga al lado. Esa segunda pasada es la que cierra los contornos: el filo
   exterior de la línea malva de las huevas es mezcla de malva y del rosa del pez, y
   hasta que el malva no está resuelto no hay con qué mezclarlo.
6. **Las líneas siguen siendo líneas.** Un píxel que en el original es más oscuro que
   todo lo que tiene al lado tiene que seguir siéndolo.

Lo que se probó y NO funciona, para no repetirlo:

- **Un solo mapa de color**, por cercanía: confunde las huevas con la franja del pez.
- **Aplanar el filo** con la mezcla justa de los dos lados: quita el punteado pero deja
  el borde liso, y el oficial lo tiene oscuro —en ese sitio los dos lados están en
  luminancia 134 y 135 y el filo baja a 119—.
- **Dejar crudo** lo que no se sepa resolver: un amarillo del filo se queda amarillo
  sobre un fondo ya naranja y la línea sale moteada.
- **Moverlo lo mismo que su entorno** (sumarle el salto medio de los vecinos): al malva
  del contorno le hunde el verde y lo saca magenta.

Medido: aplicando el método al propio arte del que sale y comparándolo con su variocolor
real, el error medio es de **3,45 sobre 255** (las primeras versiones daban 5,5). Y el
ruido respecto al arte normal —píxeles que se despegan de su entorno— queda en **388** y
**526**, por debajo de los **609** que tiene el propio arte oficial. El canal alfa queda
idéntico al del arte normal.

Queda un resto conocido: en la lánguida hay **48 píxeles** algo apagados dentro de una
bolita de hueva. A tamaño real son dos píxeles, y el único ajuste que lo arreglaba
estropeaba el charco.

**El Mega-Garchomp Z** necesitó otro método, porque su referencia era una captura con
los dos modelos uno al lado del otro y las dos mitades **no encajan**: superpuestas, las
siluetas solo coinciden al 66 %, así que copiar color por color dejaba la mitad del
dibujo sin teñir. Se resolvió trasladando el **giro de tono**, no el color: se aprende en
qué tono se convierte cada tono y cuánta viveza gana, y al arte se le respeta su propio
brillo, que es lo que dibuja el volumen.

Tres cosas que hubo que añadir, cada una porque algo salía mal:

- **Suavizar e interpolar el mapa.** Aprendido a saltos, cada tramo teñía un poco
  distinto y en los degradados salían manchas. Se rellenan los tramos sin datos pesando
  por cuántos píxeles tenían y se interpola entre los dos vecinos.
- **El cuerpo apagado va con UN SOLO TINTE**, el tono del cuerpo variocolor, variando
  solo el brillo. Girarle el tono píxel a píxel sacaba a la luz las diferencias de
  tinte de la iluminación y el muslo salía a parches. Se probaron y se descartaron un
  factor por canal y una recta por canal: ajustados al cuerpo oscuro, extrapolaban y
  disparaban las garras a magenta.
- **Lo claro no se tiñe** (viveza < 0,22 y brillo > 0,70). Los pinchos son blancos en
  las dos versiones, pero son finos y ahí las mitades no encajan, así que el blanco de
  una caía sobre la aleta magenta de la otra y el programa aprendía a teñirlos de crema.

**LaKremie** es el primero al que el salto de color NO se le aplica entero. El variocolor
oficial de Alcremie hace una sola cosa: **apagar la nata**, de `(249,248,219)` a
`(167,167,155)`. Las fresas no se mueven. Pasado tal cual, el dibujo se rompía por dos
sitios, y los dos arreglos valen para cualquier otro con adornos encima:

1. **El brillo va en PROPORCIÓN, no en resta.** El salto oficial baja 0,33 de brillo
   sobre una nata que está en 0,98; el cuerpo de LaKremie es chocolate y parte de 0,55,
   así que restarle lo mismo lo manda casi a negro. Y como las líneas del contorno van
   protegidas para que no se apaguen, acababan MÁS CLARAS que el relleno, al revés que
   en el original. Multiplicando (×0,66) baja igual pero nada revienta y el contorno
   guarda su relación con el relleno.
2. **El mapa de cambio se promedia en el espacio.** Cada píxel se empareja con los
   colores de la tabla más cercanos; en un degradado, píxeles vecinos caen en parejas
   distintas y el salto escalona. En el cuerpo salían **bandas horizontales**. Se
   promedian los mapas de tono, viveza y brillo —no la imagen—, y el escalón desaparece
   sin tocar el dibujo.

**Y los adornos se quedan quietos**: confites, flores, fresas, corazón, estrella y
trébol. Separarlos por color NO SE PUEDE, y se intentó tres veces: el rosa de los
pétalos es el mismo rosa de las sombras de la nata, y la viveza tampoco los separa
porque las sombras del chocolate son igual de vivas. El lineart tampoco cierra las
piezas, así que partir el dibujo por sus contornos deja flores, fresas y confites
fundidos en una sola isla.

Lo que sí funciona, en dos pasos:

- **Los confites** (verde, azul, amarillo) se cogen solos por tono: lo que no está en el
  arco 300°–60° del cuerpo. Se cierra y se rellenan los huecos, de modo que un confite
  rosa del que solo se ve el contorno amarillo entra entero, y se tira lo que baje de
  12 píxeles, que es ruido del antialias.
- **Las flores, las fresas, el corazón y la estrella**, a mano: un crecimiento desde
  unas semillas puestas EN CADA PIEZA, que avanza mientras el vecino se parezca al
  píxel del que viene (tolerancia 20 sobre la suma de los tres canales). Así sigue el
  degradado de la pieza y se para en su contorno, y la sombra del cuerpo no se marca
  porque no tiene semilla. Once piezas, ninguna se fuga.

Entre las dos cosas queda quieto el 29 % del dibujo y cambia el 71 %. El borde de la
máscara se difumina dos píxeles para que no haya corte duro. Medido: en el cuerpo el
color se mueve 126 sobre 765 de media y en los adornos **2,3**.

---

## Reservados, todavía sin archivo

El nombre ya está decidido y la app ya lo busca.

| Archivo | Qué sería |
|---|---|
| `775-form-1.webp` | Komala pálido |
| `1026.webp` … `1033.webp` | Décima generación, sin anunciar |

Y a estos les falta solo el variocolor:

| Archivo | Qué sería |
|---|---|
| `shiny/10158.webp` | Pikachu inicial de Let's Go |
| `shiny/10159.webp` | Eevee inicial de Let's Go |
| `shiny/10277.webp` | Terapagos Astral |
| `shiny/25-windychu.webp` | Sr. Vientachu |
| `shiny/25-wavychu.webp` | Sra. Olachu |

Las cuatro megas de Leyendas Z-A —Garchomp Z, Magearna vetusta y los dos Tatsugiri—
tampoco las tiene PokéAPI: comprobado el 10-dic-2026, dan 404. Son las únicas cuatro
filas de la Pokédex Nacional que piden un arte que no existe.

---

## Ya resueltos

Estaban apuntados como reservados y **ya tienen archivo**, así que no hay nada que esperar:
`716-neutral.webp` (Xerneas modo relajado), `791-radiant-sun.webp` (Solgaleo fase sol
ascendente) y `792-full-moon.webp` (Lunala fase luna llena).

**OJO con el nombre en español de esas dos últimas**: el archivo se llama `radiant-sun`
porque así lo nombra PokéAPI en inglés, pero en la app la coletilla es
**«fase sol ascendente»**, no «sol radiante».
