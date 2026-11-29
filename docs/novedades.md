# Novedades

## 0.6.1 (29 de noviembre de 2026)

* Las advertencias metodológicas, las diferencias con la documentación del DANE y la validación quedan en esta guía
  ({doc}`guia/advertencias`, {doc}`guia/diferencias`, {doc}`guia/validacion`); el README las resume y enlaza aquí. El
  aviso de las Estadísticas Vitales sobre 1979, 1980 y 1991 da el enlace a {doc}`guia/diferencias`, en vez de mandar
  al README.
* El código sigue PEP 8 y se formatea con ruff. Nada cambia en los resultados, pero la caché de cada mes de la
  GEIH y los resultados guardados año por año (la caché de `serie_*` y de las Estadísticas Vitales) se vuelven a
  crear una vez, la primera vez que se piden después de actualizar.

## 0.6.0 (25 de noviembre de 2026)

**Al actualizar**

* Los parámetros de toda la API pública se llaman igual en todas las encuestas, en español salvo `years`. Antes se
  mezclaban (`dd.geih.load(years, months, columns, modules)` frente a `dd.geih.serie_indicadores(anios, meses)`; la
  GEIH pedía `modules` y la EMICRON y la ECV, `modulos`), así que `dd.geih.load(meses=1)` o
  `dd.geih.serie_indicadores(years=2024)` daban error. Los nombres de las funciones no cambian. **Los nombres de antes
  ya no se aceptan**: el código escrito para 0.5.0 que los use con nombre (`months=[1, 2, 3]`) da `TypeError` y hay que
  cambiarlo; pasados por posición (`dd.geih.load(2025, [1, 2, 3])`) siguen funcionando.

  | Antes | Ahora | Dónde |
  |---|---|---|
  | `anios` | `years` | las `serie_*`, {dd}`geih.exportar()`, {dd}`eevv.tasas()`, {dd}`eevv.tasas_especificas()`, {dd}`eam.panel()` y {dd}`poblacion()` |
  | `months` | `meses` | {dd}`geih.load()` |
  | `columns` | `columnas` | `load`, {dd}`geih.load_month()`, `serie_tabla`, `serie_frecuencias`, `exportar` |
  | `modules` | `modulos` | {dd}`geih.download()`, {dd}`geih.load()`, {dd}`geih.load_month()` |
  | `root` | `raiz` | todas las que leen o descargan |
  | `progress` | `progreso` | todas las que descargan, cargan o calculan una serie |
  | `should_stop` | `detener` | `download` |
  | `delete_zips` | `borrar_zips` | `download` |
  | `include_tic` | `incluir_tic` | {dd}`eam.download()` |
  | `limit_files` | `limite_archivos` | {dd}`geih.download()` |
  | `harmonize_vars` | `armonizar` | `load` de la GEIH, la EAM, las Estadísticas Vitales y la pobreza |
  | `save` | `guardar` | {dd}`set_paths()` |
  | `key` | `clave` | {dd}`get_path()` |
  | `values`, `weights` | `valores`, `pesos` | {dd}`weighted_mean()`, {dd}`weighted_quantile()`, {dd}`weighted_gini()` |
  | `on` | `llaves` | {dd}`eam.deflactar()` |

  El «código Python equivalente» de la aplicación ya usa los nombres nuevos.

**Nuevo**

* {doc}`Micronegocios <guia/emicron>` con `dd.emicron`: la Encuesta de Micronegocios (EMICRON, 2019–2025), los negocios de
  hasta 9 personas ocupadas de los dueños que encuentra la GEIH. {dd}`emicron.download()` baja los módulos del ANDA,
  {dd}`emicron.load()` los une en una fila por micronegocio con las variables armonizadas y el factor de la serie vigente,
  y {dd}`emicron.indicadores()` da el cuadro I.1 del DANE (micronegocios, personal ocupado, ventas, valor agregado,
  ingreso mixto) y la informalidad empresarial (RUT, Cámara de Comercio, salud y pensión). Comprobada contra 8 507 cifras
  de los anexos. {dd}`emicron.load_personal()` carga el detalle de los trabajadores, socios y familiares.
* El diccionario de la EMICRON en {dd}`diccionario()`, {dd}`buscar_variable()` y {dd}`describir()`
  (`encuesta="emicron"`) y en la página de diccionario de la aplicación.
* La EMICRON en la aplicación: una página nueva, *Micronegocios*, con el total nacional (2019–2024) o las 24 ciudades
  (2019–2025), y en Descargar, Inicio y Cómo citar. También en la terminal: `dane-data descargar emicron`,
  `dane-data config --emicron`.
* {dd}`set_paths()` acepta `emicron=` y `ecv=`.
* `dd.ecv`: la **Encuesta Nacional de Calidad de Vida** 2018–2025 (vea {doc}`guia/ecv`). {dd}`ecv.download()` baja del ANDA
  los once capítulos del cuestionario de cada año y, en 2018, los factores de expansión del CNPV 2018; {dd}`ecv.load()` los
  une en una fila por persona o por hogar, con variables armonizadas en minúscula; {dd}`ecv.indicadores()` y
  {dd}`ecv.serie_indicadores()` dan los 27 indicadores de la serie del DANE, iguales a los publicados.
* El **Índice de Pobreza Multidimensional**: {dd}`ecv.privaciones()`, {dd}`ecv.ipm()` y {dd}`ecv.serie_ipm()`. Reproduce la base
  oficial del DANE hogar por hogar, salvo 5, 25 y 3 de unos 89.000 hogares en 2020, 2021 y 2022 (IPM 2025: 9,9 % y
  0,040; 2020, con la base complementaria de estudio en casa, 18,1 %).
* La ECV en la aplicación (página *Calidad de vida y pobreza*, Descargar datos, Inicio, Diccionario y Cómo citar), en la
  línea de comandos (`dane-data descargar ecv`, `dane-data config --ecv`) y en {dd}`diccionario()` (`"ecv"`).
* {doc}`Pobreza monetaria <guia/pobreza>` con `dd.pobreza`: los microdatos de la Medición de Pobreza Monetaria y Desigualdad
  2012–2025, con el ingreso per cápita de la unidad de gasto, las líneas de pobreza y quién es pobre, ya calculados por el
  DANE. {dd}`pobreza.download()`, {dd}`pobreza.load()` y `dane-data descargar pobreza`.
* `empalme=True` reproduce la serie empalmada del DANE, comparable en 2012–2025: el factor de empalme al marco 2018, las
  líneas actualizadas de 2012–2018 y el ingreso empalmado de 2021.
* {dd}`pobreza.indicadores()` y {dd}`pobreza.serie_indicadores()`: incidencia, brecha y severidad de la pobreza y la pobreza
  extrema, Gini e ingreso per cápita, nacional, por dominio y, con `departamental=True`, por departamento. Coinciden con los
  anexos del DANE.
* {dd}`pobreza.unir_geih()` pega a cada persona de la GEIH la pobreza de su hogar.
* La aplicación tiene una página *Pobreza monetaria*, con la serie empalmada y las cifras departamentales, y la pobreza en *Descargar datos* e *Inicio*.
* {dd}`weighted_gini()`: el coeficiente de Gini ponderado.
* {dd}`set_paths()` acepta `pobreza=` y `dane-data config` acepta `--pobreza`.
* `dd.geih.ETIQUETAS` dice qué es cada variable armonizada de la GEIH, como en las demás encuestas, y
  `dd.eam.ETIQUETAS` ahora también describe las armonizadas de la EAM (`ciiu`, `sector`, `microagregado`…).
* {dd}`buscar_variable()` también encuentra las variables armonizadas (`fex`, `condicion`, `ingreso_laboral`…), que
  salen primero, y trae dos columnas nuevas: `origen` (`"dane-data"` o `"DANE"`) y `ddi`, el año del diccionario del
  DANE de donde sale cada variable (`"armonizada"` en las de `dane-data`). Antes `dd.buscar_variable("fex")` solo encontraba `FEX_C18`, que existe desde 2022,
  y no `fex`, el factor de expansión de todos los años. En la app, la página *Diccionario de variables* las muestra en la
  misma tabla.
* {dd}`eam.indicadores()` es otro nombre de {dd}`eam.resumen()`, como `dd.<encuesta>.indicadores(df)` en las demás
  encuestas: antes `dd.eam.indicadores(df)` fallaba con `'module' object is not callable`.
* La EAM se compara con las cifras del DANE, como las demás encuestas: los totales nacionales de 1992–2011 y 2015–2024
  coinciden con la serie histórica y los anexos. En 2004–2014 `pertotal` cuenta a los aprendices de la Ley 789 de 2002,
  que el DANE dejó fuera del total que publicó esos años (desde 2015 los incluye), y `pertem3` no cuenta a todos los
  temporales directos en 2003–2019. Esto y lo que sigue sin explicar (los montos de 2011, los establecimientos de 1992)
  está en {doc}`guia/diferencias`; las etiquetas de `pertotal` y `pertem3` lo dicen.
* {doc}`guia/diferencias` explica que desde 2022 `P6050` (parentesco con el jefe) tiene 13 códigos, los del
  cuestionario, y no los 9 del diccionario del DANE: por ejemplo, el nieto pasó del 4 al 8. `jefe_hogar` no cambia.

**Cambios**

* Los avisos de `dane-data` apuntan siempre a la línea del código de quien llama a la función, no a una línea de la
  librería.
* {dd}`geih.indicadores()` deja fuera por defecto a quien no tiene valor en la variable de `por` (`dropna=True`), como
  {dd}`geih.serie_indicadores()` y los `indicadores` de las demás encuestas: las dos formas de calcular lo mismo daban
  tablas con un número distinto de filas. Para conservar la fila del grupo vacío, use `dropna=False`.
* La línea de comandos habla en español también en la ayuda (`-h`) y en los errores de argumentos, que argparse escribía
  en inglés. `dane-data` sin subcomando muestra la ayuda en vez de un error; `--modulos` con un módulo que no es de la
  encuesta dice cuáles sí son (antes mezclaba los 29 de la GEIH, la EMICRON y la ECV), y `dane-data estado` sin ningún
  dato dice cómo empezar.

**Mejoras**

* {dd}`tabla()` deja fuera las filas con el peso vacío, con un aviso que dice cuántas y de qué años, en vez de sumarlas
  como cero y contarlas en `n_muestra`. Si ninguna fila tiene peso, es un error.
* Las descargas del ANDA leen los ZIP comprimidos en Deflate64 (Educación 2021 de la ECV), con la dependencia nueva
  `inflate64`.

**Correcciones**

* {dd}`geih.load()` ignoraba los módulos con un nombre desconocido o con el nombre que usa {dd}`geih.download()`
  (`modulos=["fuerza_trabajo", "desocupados"]`): no los unía, y la tasa de desocupación salía 0 % y la TGP 100 % sin
  ningún aviso. Ahora acepta también los nombres de `download`, falla con un nombre desconocido y avisa si los módulos
  pedidos no alcanzan para la condición de actividad (por ejemplo, sin `no_ocupados`).
* Un filtro con un valor mal escrito en una variable categórica (`filtros={"sexo": ["mujer"]}`) devolvía una tabla vacía
  sin explicación, en {dd}`geih.filtrar()` y en las funciones `serie_*` de la GEIH, las Estadísticas Vitales, la ECV y la
  pobreza. Ahora falla y dice cuáles son los valores posibles.
* {dd}`geih.indicadores()` y {dd}`tabla()` sin una columna que necesitan fallaban con un `KeyError` de pandas
  (`KeyError: 'pet'`). Ahora dicen qué columnas faltan, cómo cargarlas y, si solo cambia la mayúscula (`por="Sexo"`),
  cuál quiso decir. Un mes fuera de 1–12 (`meses=13`) ya no pide descargarlo: dice que el mes no existe.
* En *Tablas y microdatos* de la aplicación, exportar unos años sueltos (2016 y 2025) ya no reemplaza la exportación de
  todo el rango con los mismos extremos (2016–2025): el nombre del archivo distingue los años elegidos.
* {dd}`geih.download()` y {dd}`eam.download()` con los años en un generador (`map(int, anios)`, `(a for a in ...)`) no
  bajaban nada y devolvían una lista vacía, como si todo hubiera salido bien. Ahora bajan esos años.
* Con varias sesiones de la aplicación a la vez (modo aula, o dos pestañas), un cálculo de otra página podía tragarse el
  aviso de que la serie de pobreza mezcla metodologías, y dejar mal puestos los avisos del proceso. Ahora esos cálculos
  no se cruzan.
* {dd}`ecv.serie_indicadores()` avisaba de los capítulos que faltan solo la primera vez: con el año ya en la caché, las
  columnas de esos capítulos salían vacías sin explicación. Ahora avisa siempre.
* Un año de la GEIH que la búsqueda del ANDA encuentra antes de que dane-data tenga su salario mínimo (2027, cuando el
  DANE lo publique) dejaba `ratio_smlv` vacío sin aviso, y en la aplicación bajaba los porcentajes de *Ingresos* al
  juntarlo con otros años. Ahora {dd}`geih.load()` avisa y la aplicación deja ese año fuera de esa pestaña, con un aviso.
* Cerrar la ventana de la aplicación a mitad de una descarga dejaba para siempre el archivo a medias (`.part`, decenas de
  MB) junto al ZIP. Ahora la siguiente descarga del mismo archivo borra los que llevan más de un día sin escribirse.
* {dd}`geih.load()` con una variable que ya se lee siempre (`columnas=["OCI"]`) o que no está en los archivos del DANE
  (`columnas=["smlv"]`) volvía a leer todos los meses desde los CSV, como si fuera otra carga, y guardaba otra copia en
  la caché. Ahora usa la caché que ya tenía.
* En la GEIH de septiembre a diciembre de 2017, `ingreso_laboral` y `ratio_smlv` salían en infinito para unos 4.500
  ocupados por mes, e `ingreso_no_laboral` para unas 50.000 personas: los CSV del ANDA de esos meses escriben las celdas
  vacías como `1.79769313486232e+308`. Ahora se leen como vacías. Los promedios de ingreso de 2017 salían infinitos, y
  las medianas y los porcentajes por salarios mínimos contaban a esas personas como si ganaran más que todas. Como cambia la lectura, la caché de
  cada mes se rehace una vez.
* En la GEIH de noviembre de 2021, `ingreso_no_laboral` salía en 0 para casi todos (12 personas con ingreso, frente a
  unas 12.000 en los demás meses): los CSV de ese mes usan la coma para los miles (`1,200,000`) y se leía como coma
  decimal. Por lo mismo, las variables del DANE con montos (`P6500`, `P7070`, los de Otros ingresos…) y `DIRECTORIO`
  quedaban como texto, y otras salían divididas por mil (el año de nacimiento `P6030S3` era 1,989). Ahora se leen
  bien, y ese mes ya se guarda en la caché, en vez de volver a leerse de los CSV en cada carga.
* En la GEIH desde 2024, `P3373S3`, `P3382S3` y `P3384S3` (el país de nacimiento y de residencia) quedaban como texto,
  porque casi todas sus celdas traen `"."`, la marca de vacío de Stata. Ahora son numéricas, con esas celdas vacías.
  Las variables armonizadas de lugar no cambian.
* En la GEIH, un monto de 999.999.999 en Otros ingresos (el campo lleno de nueves, «no informa») contaba como mil
  millones de pesos en `ingreso_no_laboral` (74 personas-mes en la serie principal 2007–2026). Ahora deja vacío su `ingreso_no_laboral`,
  como el 98 y el 99. Por lo mismo, `ingreso_laboral` queda vacío si `INGLABO` es de 999.999.999 o más: en abril de
  2010 el DANE sumó ese código en el `INGLABO` de un ocupado (1.000.199.999), y el ingreso laboral medio de ese mes
  subía de 702.387 a 717.177 pesos.
* En la GEIH, `cotiza_pension` contaba como que no cotiza al ocupado que no respondió `P6920` o respondió 9 («no
  sabe», solo en 2015). Ahora le deja la variable vacía. Donde más cambia es en marzo y abril de 2020 (operativo
  telefónico): nueve de cada diez ocupados no respondieron, y la cobertura salía en 3 % y 4 %. Ahora sale en 14 % y
  19 %, pero solo con el 10 % que respondió, así que esos dos meses no son representativos. En un mes normal cambia
  poco (en junio de 2015, de 35,3 % a 36,2 %).

## 0.5.0 (9 de noviembre de 2026)

**Al actualizar**

* `dd.geih.MODULE_PATTERNS` ya no existe: el descargador reconoce los módulos con la misma clasificación de nombres
  que el cargador. Los nombres de los módulos que se pueden pedir siguen en `dd.geih.DEFAULT_MODULES`.

**Nuevo**

* Ejemplo nuevo en la documentación, {doc}`Recetas para investigar <ejemplos/recetas>`: una ecuación de Mincer
  ponderada con el factor de expansión, la descomposición de Oaxaca-Blinder de la brecha de ingresos entre hombres y
  mujeres y una tabla para LaTeX, solo con numpy y pandas.
* {dd}`geih.trimestre_movil()`: el trimestre móvil de una serie mensual de indicadores, como lo publica el DANE (cada
  mes junta ese mes y los dos anteriores). Da lo mismo que juntar los microdatos de los tres meses con el factor de
  expansión dividido por 3. Sirve para grupos con poca muestra, como los departamentos. Un trimestre no cruza un
  cambio de marco muestral: en la serie principal, enero y febrero de 2020, 2021 y 2022 quedan vacíos, porque
  juntarían meses con otra PET y otras proyecciones de población (con `empalme=True`, la serie de empalme no se corta).

**Mejoras**

* {dd}`geih.download()` y {dd}`eam.download()` ya no consultan el buscador del ANDA (en la EAM, 13 páginas de
  catálogos) cuando todos los años pedidos tienen catálogo verificado: lo que encontraba no cambiaba nada, porque lo
  verificado gana. La descarga empieza antes y le pide menos al DANE.
* {dd}`geih.download()` y {dd}`geih.load()` incluyen dos módulos de la GEIH que antes se descartaban: `otros_ingresos`
  (ingresos no laborales: arriendos, pensiones, ayudas de otros hogares y del gobierno, intereses, cesantías y, desde
  2022, impuestos) y `migracion` (lugar de nacimiento y de residencia hace 12 meses y hace 5 años, desde 2022). Las
  preguntas de las variables armonizadas nuevas (abajo) se leen siempre; las demás se piden con `columns`, por ejemplo
  `dd.geih.load(2024, columns=["P7510S6A1", "P3373S1"])` (cesantías y departamento de nacimiento). No se exigen: de
  marzo a julio de 2020 el DANE no publicó Otros ingresos, y Migración empieza en 2022. En los meses ya descargados cuyo
  ZIP sigue en `raw_zips/`, la próxima descarga los saca de ese ZIP sin bajar nada; si los ZIP se borraron, use
  `forzar=True` con `modules=["otros_ingresos", "migracion"]`. En 2020 esa descarga informa como fallo que los ZIP de
  marzo a julio no traen ninguno de los dos módulos: es así, el DANE no los publicó esos meses. Cada año ocupa unos 100 a
  160 MB más. La caché de cada mes se vuelve a crear una vez.
* Variables armonizadas nuevas en {dd}`geih.load()`: `ingreso_no_laboral` (arriendos, pensiones, pensión alimenticia,
  ayudas de hogares y de instituciones, e intereses y dividendos, por mes y sin imputar: las fuentes que el DANE cuenta en
  la pobreza monetaria), `lugar_nacimiento`, `residencia_hace_12_meses` y `residencia_hace_5_anios` (este municipio,
  otro municipio, Venezuela u otro país; desde 2022). `load` lee 15 variables más del DANE: el primer trimestre de 2024
  pasa de 80 a 105 MB con las variables por defecto.
* {dd}`geih.load()` avisa cuando un mes no trae un módulo que sí traen los demás meses de su año, porque las
  variables de ese módulo quedan vacías en ese mes. Pasa de marzo a julio de 2020, con el formulario reducido del operativo
  telefónico del DANE, y con meses bajados antes de que dane-data extrajera un módulo. Hasta 2021 también avisa si a
  Vivienda, Otras actividades u Otros ingresos les falta la parte Cabecera o Resto. Si ningún mes de un año trae
  `otros_ingresos` (o, desde 2022, `migracion`), porque se bajó con una versión anterior, avisa y da el comando para
  bajarlo; la página *Tablas y microdatos* de la aplicación dice cómo bajarlo al elegir una de sus variables.
* {dd}`tabla()` copia solo las columnas que usa, no todo el DataFrame: con `dd.geih.load(..., columns="all")` ya no
  duplica la memoria.
* {dd}`geih.download()` y {dd}`eam.download()` ya no bajan la ficha metodológica del ANDA a `<raíz>/metadata/`: nada la
  usaba y costaba una consulta más al DANE por año. Esa carpeta, si la tiene, se puede borrar; los diccionarios oficiales
  siguen en {dd}`describir()` y {dd}`buscar_variable()`.
* En *Indicadores laborales*, con tres años o menos la gráfica abre en la serie mensual. La anual eran dos o tres puntos
  casi en línea recta.
* Los títulos de las páginas de la aplicación son más pequeños (30 px en vez de 44): en el celular ocupaban tres líneas.
* La aplicación tiene modo oscuro. Sigue el modo del sistema, o se elige en el menú de arriba a la derecha (⋮): *System*,
  *Light* o *Dark*. Los colores de las gráficas cambian un poco y son los mismos en los dos modos, con buen contraste en
  ambos.
* La aplicación usa los iconos de Material de Streamlit en vez de emoji: en el menú, los avisos, los desplegables y los
  botones. Los títulos ya no llevan emoji.

**Correcciones**

* {dd}`geih.serie_frecuencias()` y {dd}`geih.serie_tabla()` conservan el tipo categórico fijo (con su orden) de cada
  año. Con pandas 2 (Google Colab), agrupar por varias variables quitaba el orden del nivel educativo en algunos años,
  y al juntarlos pandas avisaba con un `FutureWarning` que el resultado dejaría de ser categórico.
* El zip para estudiantes trae `LEEME.txt`, la guía corta para abrir la aplicación y los avisos de Windows y Mac la
  primera vez. Estaba en el repositorio pero nunca entraba al zip, y decía que en Windows se abriera el `.bat` en vez
  de `Abrir dane-data.exe`.
* `Abrir dane-data.exe` busca uv solo en las carpetas del `PATH`. Antes miraba primero su propia carpeta y ejecutaba
  un `uv.exe` que alguien hubiera puesto junto al lanzador, algo que ya evitaba con PowerShell (lo llama por su ruta
  completa).
* El lanzador de Mac y Linux instala uv sin cambiar `~/.zshrc`, `~/.bashrc` ni `~/.profile`, como ya hacían los de
  Windows y como dice la sección «Privacidad» del README. Antes, el instalador de uv agregaba ahí `~/.local/bin` al
  `PATH`; si lo usó, vea {doc}`instalacion` para quitar esa línea. Además, abierto sin descomprimir el zip, ahora dice
  qué hacer en vez de mostrar el error de uv.
* En las páginas de la GEIH, el tope de 100 de la barra *Edad* es «100 o más»: antes, por ejemplo con 65 a 100, quedaban
  por fuera las personas de más de 100 años (la GEIH trae hasta 108; en enero de 2024, unas 6100 personas expandidas).
* {dd}`tabla()`, {dd}`geih.serie_tabla()` y {dd}`geih.tabla_de_frecuencias()` con `estadistico="media"` o `"mediana"`
  y `por` fallaban con un `TypeError` si nadie tenía la variable, por ejemplo `ingreso_laboral` en 2007, que no trae
  `INGLABO`; en la aplicación, *Tablas y microdatos* se caía. Ahora devuelven una tabla vacía.
* {dd}`geih.download()` reconoce los archivos con la misma lista de nombres que {dd}`geih.load()`; antes eran dos
  listas que había que corregir a la vez. Con `modules=["desocupados"]`, desde 2022 no extraía «No ocupados», que
  trae a los desocupados y a los inactivos juntos, y avisaba que faltaba el módulo; con `modules=["ocupados"]`
  extraía también los desocupados. Con los módulos por defecto no cambia nada: se comprobó con los 2720 archivos
  de todos los ZIP de la GEIH.
* La documentación de {dd}`weighted_quantile()` y {dd}`tabla()` decía que la mediana es la de `_pctile` de Stata. Lo
  es salvo cuando la masa acumulada llega justo a la mitad: Stata promedia los dos valores del medio y `dane-data` se
  queda con el menor (sin pesos, la mediana de 10, 20, 30 y 40 es 20, no 25). El cálculo no cambia; la documentación
  ahora lo dice.
* En octubre y noviembre de 2020 (y septiembre en el empalme), {dd}`geih.download()` no extraía «Desoucpados»,
  «Inativos» ni «Fuerzo de trabajo», con erratas del DANE en el nombre, y {dd}`geih.load()` no los leía: las variables de
  esos módulos quedaban vacías en esos meses. Los indicadores no cambian (se comprobó en esos meses), porque 2020
  trae las marcas de ocupado, desocupado e inactivo en Características. Para tener esos archivos:
  `dd.geih.download(2020, forzar=True, modules=["desocupados", "inactivos", "fuerza_trabajo"])`, también con `empalme=True`.
* {dd}`geih.download()`, {dd}`eam.download()` y {dd}`eevv.download()` devuelven como fallo los años que no están en el
  ANDA, y `dane-data descargar` termina con error. Antes solo avisaban en el registro, devolvían una lista vacía y decían
  «finalizada exitosamente» sin haber bajado nada.
* En la aplicación compartida en la red (`dane-data app --address 0.0.0.0`, modo aula), el registro de la página *Descargar
  datos* muestra solo las líneas de la descarga de esa persona. Si dos descargaban a la vez, se mezclaban.
* {dd}`geih.download()` de la serie de empalme con `forzar=True` ya no borra un mes si el paquete nuevo del DANE no lo
  trae: lo informa como fallo y conserva lo de antes. Un paquete anual sin los 12 meses tampoco queda como completo.
* En la página *Descargar datos*, el código de «Hacerlo desde Python» incluye todas las opciones elegidas (módulos,
  borrar los ZIP, módulo TIC). Antes, con menos módulos, el código bajaba todos.
* Si todos los meses de la GEIH que hay en la carpeta están incompletos, las páginas de la GEIH lo dicen y llevan a
  *Descargar datos*. Antes pedían elegir un año de una lista vacía.
* En la aplicación, cuando no hay datos de una encuesta, el aviso y el botón para ir a *Descargar datos* aparecen en la
  página. Antes estaban en la barra lateral: la página quedaba en blanco, y en el celular, con la barra cerrada, no se
  veía nada.
* En la aplicación, las variaciones de los indicadores (GEIH y EAM), la tabla ponderada de *Tablas y microdatos* y el
  tamaño de la descarga usan coma decimal y punto de miles («-0,9 p.p.», «58,5», «24.200.000»), como el resto de cifras.
  Una variación que redondea a cero sale en gris y sin flecha; antes salía «-0.0» en verde.
* En la aplicación, las listas de selección múltiple vacías dicen en español qué elegir («Elija los años», «Busque por
  código o por texto»). Antes decían «Choose options».
* Las gráficas mensuales de la aplicación escriben los meses en español («ene 2025», «marzo de 2025»). Salían en inglés.
* Al pasar el mouse por una gráfica de líneas, el recuadro muestra el grupo y el valor redondeado («Mujer: 10,8 %»). Antes
  repetía la fecha y mostraba el nombre de la columna con seis decimales («td=7,977104 %»). Lo mismo en las de barras
  («2025 · Hombre: 58,5 %», antes «anio=2025, sexo=Hombre, porcentaje=58.4567»).
* Detalles de la aplicación: la tabla ponderada nombra sus filas y columnas como los selectores («Sexo», no «sexo»), el eje
  de *Indicadores laborales* ya no repite «(%)» y las tres tarjetas de *Inicio* tienen la misma altura.
* En *Ingresos y salario mínimo*, la línea «Salario mínimo usado por año» se lee bien: los dos «$» se tomaban como una
  fórmula y parte del texto salía en verde y monoespaciado.
* En las gráficas de la aplicación, cada grupo conserva su color: al quitar un departamento o un sector de la lista, los
  demás ya no cambian de color.
* Los grupos que tienen un orden (edades, niveles educativos, años) se dibujan en un solo azul, de claro a oscuro, para que
  el orden se vea en el color; «Sin información» y «Edad desconocida» van en gris. Con más de seis grupos se usan los
  colores de siempre, porque más tonos de azul ya no se distinguen.
* *Indicadores laborales* tiene la frecuencia *Trimestre móvil* ({dd}`geih.trimestre_movil()`), y por departamento abre en
  ella: un departamento en un solo mes tiene poca muestra y la tasa salta mucho. Se ofrece con todos los meses
  elegidos, porque cada trimestre necesita los dos meses anteriores. La frecuencia elegida se mantiene al cambiar el
  indicador o la desagregación. Al desagregar una tasa o un ingreso, la gráfica muestra también el total en gris, para
  leer cada grupo contra él.
* Las barras de las gráficas son más delgadas, con la punta redondeada. En *Ingresos y salario mínimo*, el tramo de un
  salario mínimo va en color y los demás en gris.
* Las gráficas de líneas marcan cada dato con un punto solo si son pocos (24 o menos por línea): en una serie mensual
  larga, los puntos tapaban la línea.
* Cada gráfica de la aplicación lleva adentro su título, el período y los filtros, y la fuente («Fuente: DANE, GEIH.
  Cálculos con dane-data»); en las Estadísticas Vitales, que son hechos registrados sin ajuste por subregistro. Así la
  imagen que se descarga con el botón de la cámara sirve sola en una tesis o un informe, y sale con el triple de
  resolución. La barra de herramientas de las gráficas deja solo descargar y volver a la vista inicial.
* Las gráficas de líneas ya no empiezan en cero: muestran el rango de los datos. Desde cero, la participación (~64 %)
  quedaba como una línea plana contra el borde de arriba. Las de barras siguen empezando en cero.

## 0.4.0 (2 de noviembre de 2026)

**Nuevo**

* {doc}`Estadísticas Vitales <guia/eevv>` con `dd.eevv`: los certificados de defunción (1979–2025), de nacimiento y de defunción
  fetal (1998–2025), descargados, armonizados y comprobados contra los cuadros del DANE. Trae conteos, porcentajes y causas de
  muerte, y una página nueva en la aplicación, *Nacimientos y defunciones*. También en la terminal:
  `dane-data descargar eevv`.
* {dd}`poblacion()`: las proyecciones de población del DANE, por departamento (1985–2050) y en total nacional (1950–2070), por
  sexo, edad simple y área. Vienen con la librería, sin descargar nada.
* {dd}`eevv.tasas()` y {dd}`eevv.tasas_especificas()`: natalidad, mortalidad, fecundidad, mortalidad infantil, neonatal,
  perinatal y materna, con las fórmulas de las fichas técnicas de indicadores del DANE (2026). Son de hechos registrados, sin
  ajustar por subregistro.
* {dd}`set_paths()` acepta `eevv=` y `dane-data config` acepta `--eevv`.
* {dd}`describir()`, {dd}`buscar_variable()` y {dd}`diccionario()` traen los diccionarios oficiales de los tres certificados:
  `encuesta="eevv_defunciones"`, `"eevv_nacimientos"` o `"eevv_fetales"`. La página *Diccionario* de la aplicación también.

**Instalación**

* dane-data ya no depende de `beautifulsoup4`.

**Correcciones**

* {dd}`eam.download()` con `delete_zips=True` (`dane-data descargar eam --borrar-zips`) ya borra los ZIP de los años que
  se extraen bien. En la 0.3.2 solo borraba los de los años que fallaban.
* {dd}`geih.download()`, {dd}`eam.download()` y {dd}`eevv.download()` entienden `root="~/..."` como la carpeta personal,
  igual que `load`. Antes descargaban en una carpeta llamada `~` dentro de la carpeta actual, y `load` no encontraba los
  datos. Si le pasó, mueva esa carpeta adonde quería; no la borre con `rm -rf ~`, que borra su carpeta personal.
* La caché de cada mes de la GEIH se rehace sola cuando cambia el código de dane-data que lee los archivos. Antes dependía
  de un número de versión que había que cambiar a mano, y si se olvidaba, `load` y las funciones `serie_*` seguían usando
  lo leído con el código anterior. Al actualizar, la caché de cada mes se vuelve a crear una vez.
* {dd}`tabla()` con un `estadistico` mal escrito (por ejemplo `"totales"`) dice cuáles son los válidos. Antes pedía
  `variable` para la media o la mediana.

## 0.3.2 (29 de octubre de 2026)

**Al actualizar**

* `formal` y `tasa_informalidad` siguen ahora la medición de informalidad del DANE (17.ª CIET), con el
  código SAS que el DANE publica en el anexo de *Empleo informal y seguridad social*: los ocupados formales e
  informales de cada mes desde 2022 coinciden con los publicados. Antes `formal` era una aproximación por
  seguridad social (afiliado a salud y cotizando a pensión), que contaba como cubiertos en salud al régimen
  subsidiado y a los beneficiarios, y como informales a los pensionados y a todos los independientes sin
  pensión. La medición necesita preguntas del cuestionario de 2022, así que antes de 2022 `formal` y
  `tasa_informalidad` quedan vacías; la guía de {doc}`guia/variables` explica cómo armar la aproximación
  anterior para series largas. `load` lee 17 variables más del DANE (en `float32`, para que ocupen la mitad
  de memoria), y la caché de cada mes se vuelve a crear una vez.
* Nueva columna `formal_marco2005` y nueva `tasa_informalidad_marco2005` en {dd}`geih.indicadores()` y
  {dd}`geih.serie_indicadores()`: la medición anterior del DANE (marco 2005, empresas de hasta 5 personas),
  para 2007–2021. Coincide con la que el DANE publicó para 13 y 23 ciudades en cada trimestre móvil de
  2007–2019 y 2021. La aplicación la ofrece como «Tasa de informalidad (medición anterior, hasta 2021)».
  Queda vacía en marzo y abril de 2020 y en el total de 2020: unos tres cuartos de los ocupados de esos
  meses no tienen tamaño de empresa, por el operativo telefónico.
* {dd}`geih.serie_indicadores()` ya no devuelve la fila del grupo vacío al desagregar con `por`. Con
  `por="nivel_educativo"` esa fila juntaba a los menores que no responden educación: tenía una muestra
  grande y casi nadie en la PET. Para conservarla, use `dropna=False`. {dd}`geih.indicadores()` tiene el
  mismo parámetro, pero por defecto la sigue conservando, para que los grupos sumen el total.

**Descargas**

* {dd}`geih.download()` y {dd}`eam.download()` tienen `forzar=True` para volver a bajar lo que ya está en
  disco, por ejemplo si el DANE corrigió los archivos; antes había que borrar a mano las carpetas y los ZIP.
  En la terminal es `--forzar`, y en la aplicación, «Volver a bajar lo que ya está descargado». Lo nuevo
  reemplaza a lo de antes solo si se extrajo completo, y con `modules` solo en esos módulos.
* {dd}`eam.download()`: si un archivo fallaba a mitad de la extracción (disco lleno, ZIP dañado por dentro),
  los que ya se habían extraído quedaban y el año se daba por descargado. Ahora el año queda sin datos y en
  la lista de fallos, y la próxima descarga lo vuelve a intentar.

**Instalación**

* El zip para estudiantes se llama ahora `dane-data.zip`, y el enlace
  [dane-data.zip](https://github.com/IntegralIndefinida/DANE-data/releases/latest/download/dane-data.zip)
  baja siempre la última versión, sin pasar por la página de versiones de GitHub. Ya no trae el código de
  dane-data: el lanzador lo instala desde PyPI la primera vez, con las versiones exactas de las librerías,
  como antes.
* Cuando sale una versión nueva, la página de inicio de la aplicación lo avisa y muestra qué cambia. Con el
  zip para estudiantes, el botón «Actualizar» la instala sin bajar otro zip; nada se actualiza solo. Si su
  zip es de una versión anterior, baje el nuevo una última vez. La consulta se hace como mucho una vez al
  día, sin enviar datos suyos, y se desactiva con `DANE_DATA_SIN_ACTUALIZACIONES=1` (vea
  [Actualizar](instalacion.md#actualizar)).
* `dane-data app` sin el extra `[app]` decía «No module named streamlit»; ahora explica cómo instalarlo.
* Los lanzadores de Windows (`.exe` y `.bat`) abiertos desde dentro del zip, sin descomprimirlo, ahora
  explican que hay que extraerlo primero, en vez de «La aplicación se cerró con un error». La instalación
  recomienda descomprimir fuera de OneDrive, que se ponía a sincronizar los miles de archivos de `.venv/`.
* Las instrucciones para abrir el lanzador en Mac la primera vez se actualizaron para macOS 15 (Sequoia) y
  posteriores, que quitaron el atajo de clic derecho → *Abrir*: ahora es *Configuración del Sistema* →
  *Privacidad y seguridad* → *Abrir de todos modos*.

**Aplicación**

* *Tablas y microdatos* puede exportar los microdatos para Excel en español (columnas separadas por `;` y
  coma decimal): con la configuración regional de Colombia, Excel abría todo en una sola columna.
  {dd}`geih.exportar()` tiene para eso `sep` y `decimal`.
* *Tablas y microdatos*: la tabla con filas y columnas conserva el orden de las categorías (el nivel
  educativo va de *Ninguno* a *Superior*; antes salía en orden alfabético), y el indicador «Ganan menos de 1
  SMLV» se llama ahora «Ganan menos de 0,95 SMLV», que es lo que cuenta.
* EAM: la selección inicial de años son los últimos 10, no 11.
* Los botones de descarga (CSV, Excel y Stata) arman el archivo al hacer clic. Antes se armaban los tres en
  cada interacción con la página, aunque nadie descargara, y las tablas grandes la volvían lenta. Requiere
  Streamlit 1.52 o más reciente.

**Correcciones**

* La caché de la GEIH (`~/.cache/dane_data/geih/`) crecía sin límite: cada combinación de filtros, meses o
  columnas creaba archivos nuevos y los viejos no se borraban nunca. Ahora lo que no se usa en 90 días se
  borra solo, y {dd}`geih.clear_cache()` acepta `dias` para borrar solo lo que no se usa hace más de esos días.
* Un mes de 2007–2021 al que le faltaba una parte de un módulo (por ejemplo `Resto - Ocupados`) se daba por
  completo: los ocupados rurales quedaban como no ocupados y la desocupación nacional salía mal. Ahora el mes
  queda incompleto, con la parte que falta en `faltantes`, y la descarga lo vuelve a extraer. Todos los meses
  de la GEIH que se publican hoy traen las dos partes.
* Un mes de la GEIH al que el ZIP del DANE no le traía un módulo quedaba marcado como descargado: la
  siguiente descarga lo saltaba y terminaba sin errores. Ahora se revisa y se reporta cada vez hasta que esté
  completo; los marcadores escritos por 0.3.1 ya no cuentan, así que esos meses se revisan una vez. En la
  serie de empalme, además, un mes sin un módulo pedido no se reportaba.
* Al leer un archivo, una columna numérica con unos pocos valores de texto (hasta el 1 %) se convertía a
  número y esos valores se perdían sin aviso. Ahora se avisa con el archivo, la columna y ejemplos; en los
  archivos del DANE pasa con unos pocos códigos de `RAMA4DP8` como `"0  5"`.
* Un año o mes de numpy (`dd.geih.load(df.anio.max())`, `months=np.int64(1)`) lanzaba
  `TypeError: 'numpy.int64' object is not iterable`. Ahora se acepta en la carga, las funciones `serie_*` y
  las descargas.
* Con pandas 2 (el que se instala con Python 3.10), {dd}`tabla()` y {dd}`geih.indicadores()` desagregados por
  varias variables, con algún grupo vacío (por ejemplo `por=["anio", "nivel_educativo"]`, donde los menores
  no responden educación), devolvían las categorías sin orden: el nivel educativo ya no iba de *Ninguno* a
  *Superior*. Ahora conservan el orden, como con pandas 3.
* `dd.geih.load(2024, months="12")` cargaba enero y febrero: el texto se recorría letra por letra. Ahora un
  mes como texto es ese mes, como en las funciones `serie_*`.
* Con `XDG_CONFIG_HOME` o `XDG_CACHE_HOME` definidas pero vacías (o relativas), la configuración y la caché
  quedaban en la carpeta actual. Ahora se ignoran, como pide la norma XDG.
* {dd}`set_paths()` guarda las carpetas relativas (`"datos"`) completas. Antes quedaban relativas en el
  archivo de configuración y cada proceso las buscaba en su propia carpeta; la aplicación, que corre dentro
  del paquete instalado, descargaba en `site-packages`. La página de inicio ahora pide la ruta completa.
* Dos descargas del mismo año a la vez (dos pestañas, o la aplicación compartida en un aula) ya no escriben
  el mismo archivo temporal; en Windows la segunda fallaba por archivo en uso.
* Los catálogos del ANDA que encuentra la búsqueda ya no reemplazan a los verificados: solo agregan años que
  no están en la lista. Antes, un catálogo nuevo del DANE con un título parecido podía cambiar en silencio
  los datos de un año. En la EAM, además, solo se toman archivos ZIP.
* Una descarga en la que algo falló (un ZIP que no se pudo bajar, un año sin enlaces en el ANDA) se anunciaba
  como terminada con éxito. Ahora {dd}`geih.download()` y {dd}`eam.download()` devuelven la lista de lo que
  falló, `dane-data descargar` termina con código 1 y la aplicación lo muestra en vez de «Descarga
  terminada».
* Los niveles de {dd}`tabla()` y {dd}`geih.indicadores()` salían divididos por los meses equivocados si,
  después de {dd}`geih.filtrar()`, se elegían meses con `df[df.mes <= 3]`: se dividía por los 12 meses
  cargados y no por los 3 que quedan, así que un trimestre salía 4 veces más bajo. Las tasas no cambiaban.

**EAM**

* {dd}`eam.resumen()`: una planta con las prestaciones vacías perdía también sus salarios en
  `remuneraciones`, y un grupo o una variable sin ningún dato salía en 0 en vez de vacío. Con los archivos
  del DANE de 1992–2024 no cambia nada (no tienen esos vacíos), pero sí con datos propios o filtrados.
* Nueva advertencia sobre la composición por sector. Para anonimizar, el ANDA publica muchos
  establecimientos grandes con el código residual «otras industrias manufactureras» (3909, 3699 o 3290) o
  con el código truncado a 2–3 dígitos. Los totales coinciden con el DANE, pero la composición por división
  no: en 2024 la división 32 suma el 11,0 % del valor agregado en los microdatos y el 2,2 % en el anexo.
  Vea [Actividad anonimizada](guia/eam.md#actividad-anonimizada) y {doc}`guia/diferencias`. La aplicación
  lo advierte al desagregar por sector.
* Nuevas columnas `microagregado` y `grupo_microagregacion`. Cada año, los valores de 13–25 % de los
  establecimientos (la mitad del valor agregado o más) son el promedio de un grupo de establecimientos,
  casi siempre de 3, y no los propios. Sirven para agregados, no para análisis por planta. {dd}`eam.panel()`
  avisa cuántos establecimientos del panel están microagregados y los quita con
  `excluir_microagregados=True`; la página de panel de la aplicación tiene la misma opción. Vea
  [Microagregación](guia/eam.md#microagregación).

## 0.3.1 (19 de octubre de 2026)

* Windows: el zip para estudiantes trae `Abrir dane-data.exe`, un lanzador que hace lo mismo que el `.bat`
  (que sigue en el zip) y que se puede firmar; Windows no firma archivos `.bat`.
* Los lanzadores de Windows instalan uv sin cambiar el `PATH` del usuario.
* Nueva sección [Desinstalar](instalacion.md#desinstalar) en la instalación.
* El repositorio trae `CITATION.cff`: en GitHub, *Cite this repository* da la cita de `dane-data` en APA y
  BibTeX (vea {doc}`citar`). El README también trae la cita.
* Aplicación: nueva página **📝 Cómo citar** (en *Herramientas*), con la cita de `dane-data` en APA y BibTeX
  con la versión instalada y la de los datos del DANE. El inicio pide citar el proyecto.

## 0.3.0 (17 de octubre de 2026)

**Al actualizar**

* La aplicación requiere Streamlit 1.51 o más reciente (`pip install "dane-data[app]"` lo actualiza). Con
  versiones anteriores, las tablas no aceptaban `width="stretch"` y cada gráfica mostraba un aviso de
  función obsoleta. Los lanzadores ya usaban una versión reciente.
* Corregido: `dd.geih.download([])` y `dd.eam.download([])` descargaban la serie entera; ahora no descargan
  nada (`None` sigue siendo "todos"). Un año que no está en el ANDA, como 2030, ya no se ignora en silencio:
  se avisa. En {dd}`geih.download()`, `modules=[]` (que bajaba todos los módulos) o un nombre mal escrito
  lanzan `ValueError`, y en la aplicación el botón de descargar se desactiva si no hay módulos elegidos.
* EAM 2024: el archivo de Stata del ANDA ya no se convierte a TXT al descargarlo; se guarda tal cual y
  {dd}`eam.load()` lo lee directamente. La conversión cambiaba los códigos por las etiquetas de valor del
  archivo, y cualquier variable con etiquetas quedaba como texto. Los TXT ya convertidos se siguen usando;
  para tener los códigos originales, borre la carpeta de 2024 y vuelva a descargar el año.

**Cifras**

* Corregido: si un filtro dejaba algún mes sin ninguna persona (un grupo pequeño), el promedio mensual de los
  niveles se dividía por menos meses y salía más alto. Ahora un mes vacío cuenta como 0, como en el promedio
  de los totales mensuales del DANE, en las funciones `serie_*` y en `dd.tabla` / {dd}`geih.indicadores()`
  después de {dd}`geih.filtrar()`, que anota los meses cargados en `df.attrs["meses_por_anio"]`. Las tasas
  no cambian. Elegir meses con `df[df.mes <= 3]` sigue contando solo esos meses.
* Corregido: en {dd}`geih.serie_indicadores()`, {dd}`geih.serie_tabla()` y
  {dd}`geih.serie_frecuencias()`, un filtro de rango (`{"edad": (15, 28)}`) y uno de valores
  (`{"edad": [15, 28]}`) compartían la caché, así que el segundo devolvía el resultado del primero. Las
  cachés anteriores se recalculan solas.
* Corregido: si un mes completo estaba en dos carpetas (por ejemplo, descomprimido dos veces), se sumaban
  las dos y el mes contaba doble. Ahora se usa una sola, con un aviso.
* Corregido: con `estadistico="porcentaje"`, las filas cuyo primer grupo estaba vacío (por ejemplo,
  `posicion_ocupacional` de quien no está ocupado) salían con porcentaje vacío en `dd.tabla` y
  {dd}`geih.serie_tabla()`. Ahora también suman 100 %.
* Corregido: {dd}`eam.crecimiento()` calculaba como anual el cambio entre años no consecutivos (por ejemplo,
  de 2015 a 2018 si faltaban los años de en medio). Ahora esa tasa queda vacía.
* {dd}`eam.deflactar()` se puede aplicar dos veces seguidas (antes fallaba por la columna `deflactor` repetida),
  y un deflactor con un año repetido lanza `ValueError` en vez de duplicar filas en silencio.
* Corregido: {dd}`geih.exportar()` sin `variables` escribía solo `anio`, `mes` y las columnas de los
  filtros. Ahora escribe todas las variables armonizadas, como dice su documentación.
* Corregido: un solo valor o nombre en vez de una lista se partía en letras. `filtros={"sexo": "Mujer"}`
  no dejaba a nadie, y `columns="P6500"` o `modules="ocupados"` no agregaban nada. Ahora valen igual que
  `["Mujer"]`, `["P6500"]` o `["ocupados"]` en {dd}`geih.load()`, {dd}`geih.load_month()`,
  {dd}`geih.filtrar()`, las funciones `serie_*`, {dd}`geih.exportar()` (`variables="fex"`),
  {dd}`eam.load()` y {dd}`eam.deflactar()`.

**Descargas**

* Las descargas ya no dejan archivos a medias: si se interrumpe la extracción (Ctrl+C, disco lleno), el
  archivo no queda con su nombre final, y un archivo de distinto tamaño que el del ZIP se vuelve a extraer.
  Antes, la próxima descarga daba el mes o el año por completo con los datos cortados.
* Si un mes del paquete anual del empalme (o un ZIP anidado de un mes) no se puede abrir, el año ya no queda
  marcado como completo y el ZIP se borra: la próxima descarga lo vuelve a bajar.
* Un ZIP dañado ya no se queda en disco para siempre: si lo descargado no es un ZIP válido (descarga
  cortada o página de error del DANE) se reintenta, y un ZIP en disco que no se puede abrir o extraer se
  borra y se vuelve a descargar.
* Con la aplicación abierta, un archivo de la GEIH reemplazado en la misma carpeta (por ejemplo, un CSV
  dañado que se vuelve a descargar) se revisa de nuevo; antes había que reiniciar la aplicación.
* Corregido: {dd}`eam.load()` fallaba con `AttributeError` si un archivo no traía la columna de departamento;
  ahora `departamento` queda vacío.

**Aplicación**

* Corregido: las páginas de la EAM en la aplicación se caían (`ValueError: ... is not in iterable`) cuando
  los años descargados no eran consecutivos, por ejemplo 2005 y 2020.
* Corregido: en la aplicación, la página de indicadores industriales se caía con `IndexError` si ningún
  establecimiento cumplía los filtros (un sector que no hay en el departamento elegido). Ahora muestra un
  aviso, como las páginas de la GEIH.
* En la aplicación, cada exportación de microdatos tiene su propio archivo (con la población y una huella
  de los filtros, meses y columnas en el nombre). Antes dos exportaciones de los mismos años con distinta
  selección se sobrescribían.
* `dane-data app --address 0.0.0.0` (para un aula) avisa al abrir que la aplicación queda en la red sin
  contraseña, y la documentación lo advierte. Las descargas solo siguen enlaces https del ANDA.
* La caché ya no puede quedar a medias: {dd}`geih.load()` también la escribe con otro nombre y la renombra
  al terminar, y los nombres temporales son únicos, así que dos personas usando la misma aplicación a la
  vez (`--address 0.0.0.0`) no escriben el mismo archivo. {dd}`geih.clear_cache()` borra también los
  temporales que dejó una escritura interrumpida.
* Los lanzadores para estudiantes usan siempre las versiones exactas de `uv.lock` (`uv run --frozen`).

**Configuración y línea de comandos**

* `dd.set_paths(..., save=True)` guarda solo las carpetas de esa llamada: las fijadas antes solo para la
  sesión ya no se vuelven permanentes. Una carpeta vacía lanza `ValueError` (antes quedaba la carpeta
  actual, `.`), un `config.json` dañado ya no hace fallar la librería y el archivo se escribe sin quedar
  nunca a medias. En la aplicación, "Guardar" solo guarda las carpetas que se cambiaron, así que ya no
  fija en el archivo las que venían de variables de entorno.
* Línea de comandos: `dane-data descargar eam` con `--modulos`, `--empalme` o `--limite`, o `descargar geih`
  con `--tic`, ya no ignora esas opciones en silencio: avisa que no aplican y no descarga. `dane-data config`
  avisa cuando una variable de entorno tiene prioridad sobre la carpeta que se acaba de guardar.

**Compatibilidad**

* Con pandas 2 (Google Colab) ya no aparecen avisos `FutureWarning` al calcular indicadores ni al
  armonizar; los resultados son los mismos.

## 0.2.2 (15 de octubre de 2026)

* **Documentación nueva** en <https://integralindefinida.github.io/DANE-data/>: guía de usuario, galería
  de ejemplos con datos reales y referencia de la API con una página por función.
* Todas las funciones públicas tienen docstrings completos (parámetros, lo que devuelven, ejemplos). Los
  ejemplos que no necesitan los microdatos se ejecutan en las pruebas.
* Corregido: con pandas 2 (el de Google Colab), descargar o cargar 2021 fallaba con
  `ValueError: Version of given Stata file is 110`. El Stata de septiembre de 2021 viene en formato 110
  (Stata 7), que pandas solo lee desde la versión 3; ahora se lee con cualquier pandas, sin perder las
  edades de más de 100 años.

## 0.2.1 (14 de octubre de 2026)

* `dane-data` está en PyPI: `pip install "dane-data[app]"`.
* Las funciones y las cifras son las mismas de la 0.2.0.

## 0.2.0 (14 de octubre de 2026)

**Si ya tenía datos de la GEIH descargados**

* Vuelva a descargar **2008, 2011 y 2021**. Los CSV que publica el DANE para 2008, 2011 y septiembre de
  2021 están dañados; ahora se baja otro formato del mismo catálogo (TXT o Stata). Mientras no se vuelvan a
  descargar, esos meses se omiten con un aviso.

**La aplicación ya no se cae con muchos años**

* Todas las tablas y gráficas de la GEIH se calculan un año a la vez y quedan guardadas: con 2007–2026, la
  primera consulta tarda alrededor de un minuto y las siguientes son instantáneas, con menos de 1 GB de
  memoria.
* En *Tablas y microdatos*, la pestaña de microdatos muestra un mes de ejemplo y exporta a CSV todos los
  meses elegidos, uno a la vez.
* Los indicadores laborales aceptan filtros (sexo, zona, edad, departamento) y selección de meses.
* La aplicación avisa cuando los años elegidos mezclan marcos muestrales.

**Cifras**

* La desocupación, la participación, la ocupación y el número de ocupados coinciden mes a mes con los anexos
  del DANE de 2007 a 2026 y en la serie de empalme 2010–2020.
* Corregido febrero de 2011: algunas personas tomaban el factor de expansión de otro módulo, y la
  desocupación daba 12,81 % en vez del 12,86 % publicado.
* Serie de empalme: octubre de 2012 venía con la definición anterior de la PET. Ahora todo el empalme usa la
  PET de 15 años o más, como lo publica el DANE.
* Posición ocupacional desde 2022 con las etiquetas que muestran los datos (código 7, jornalero o peón).
* EAM: la revisión de la CIIU se asigna según los códigos de cada archivo.

**Librería**

* Nuevas: {dd}`geih.serie_tabla()`, {dd}`geih.serie_frecuencias()`, {dd}`geih.exportar()`,
  {dd}`geih.filtrar()`, {dd}`geih.marco_muestral()` y {dd}`geih.serie_indicadores()`, que ahora acepta
  `filtros` y `meses`.
* {dd}`geih.load()` acepta `variables=[...]` para cargar solo esas columnas.
* `departamento` y `posicion_ocupacional` son categóricas.
* {dd}`geih.clear_cache()` borra también los resultados guardados por año.

## 0.1.0 (9 de octubre de 2026)

Primera versión: descarga, carga y armonización de la GEIH (2007–2026, y la serie de empalme 2010–2020) y
de la EAM (1992–2024); indicadores del mercado laboral, tablas ponderadas, agregados industriales y panel
de establecimientos; la aplicación y la línea de comandos.
