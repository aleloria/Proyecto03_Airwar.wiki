# AirWar

## Descripción del Problema

AirWar es un juego de guerra aérea. Cuando el jugador inicia AirWar, se muestra un mapa del mundo. Se
generarán aleatoriamente aeropuertos y portaaviones en distintas posiciones del mapa. De igual forman
entre aeropuertos y portaaviones, se generarán rutas aleatorias con distintos pesos, por ejemplo:

1. Una ruta tendrá un peso general dado por la distancia entre los puntos que conecta
2. El peso de una ruta considerará también el destino que conecta. Es más caro aterrizar en un
portaaviones que en un aeropuerto y es más caro seguir una ruta interoceánica que una continental
3. El peso de la ruta considerará el peligro. Cada vez que el usuario destruye un avión, dicha ruta
aumentará en peligro. Conforme el tiempo pasa y el usuario no destruye aviones en dicha ruta, el
peligro se ajustará nuevamente.

Cada cierto tiempo, los aeropuertos generan nuevos aviones. Cuando un avión va a despegar, decide a
dónde quiere ir aleatoriamente y calcula la ruta óptima, considerando los pesos anteriormente dados.
Cuando un avión aterriza, dura una cantidad aleatoria de segundos antes de retomar una nueva ruta.

En el fondo de la pantalla hay una batería anti aérea operada por el jugador. La batería se mueve de lado a
lado con una velocidad cambiante y aleatoria. Cuando el usuario presiona un botón, la batería dispara. El
objetivo del juego es destruir la mayor cantidad de aviones en el tiempo que dura el juego. A más presión
del botón más velocidad tendrá el tiro de la batería anti aérea.

Todos los datos relevantes del juego se deben mostrar. Por ejemplo, se deben mostrar los caminos
calculados por los aviones, los pesos de cada ruta, los atributos de los aviones, entre otros.