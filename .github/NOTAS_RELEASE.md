## Novedades de la versión 0.6.1

Versión de mantenimiento: los resultados no cambian. Las advertencias metodológicas, las diferencias con la
documentación del DANE y la validación pasan del README a la guía, y el README queda con un resumen y los enlaces. La
lista completa está en [Novedades](https://integralindefinida.github.io/DANE-data/novedades.html).

**Al actualizar**
- La caché de cada mes de la GEIH y los resultados guardados año por año (las `serie_*` y las Estadísticas Vitales) se
  vuelven a crear una vez, la primera vez que se piden.

**Cambios**
- El código sigue PEP 8 y se formatea con ruff.
- El aviso de las Estadísticas Vitales sobre 1979, 1980 y 1991 enlaza a la guía *Diferencias con la documentación del
  DANE*, en vez de mandar al README.
