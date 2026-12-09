# Analítica de unidades en Scouting United

La vista estudia quién progresa el balón hacia quién, en qué contexto aparece la conexión y qué aporta al ataque. En banda, empieza por leer cada dirección entre lateral y extremo. Para un trío, puedes medir las tres parejas sobre su tiempo propio o limitar todas las tasas a los minutos en los que coincidieron los tres.

## Qué aporta cada curso

| Curso | Método | Aplicación al mod |
| --- | --- | --- |
| Uppsala University, *Mathematical Modelling of Football* y ejercicios de *Soccermatics* | Redes dirigidas de pases, cadenas de posesión y valor de acciones. | Comparar conexiones según quién pasa, quién recibe y cuánto tiempo comparten cancha. Conservar cobertura y volumen al interpretar una tasa. [Programa](https://www.uu.se/utbildning/kurs?query=1RT001) · [Ejercicio de redes](https://soccermatics.readthedocs.io/en/latest/gallery/lesson1/plot_PassNetworks.html) · [Ejercicio de posesiones](https://soccermatics.readthedocs.io/en/latest/gallery/lesson4/plot_PossesionChain.html) |
| Hudl StatsBomb, *Introduction to Football Analytics* | Contexto ofensivo, tipos de ataque, calidad de ocasiones con xG y análisis de equipo y rival. | Separar juego abierto y balón parado, medir entradas al último tercio y al área y medir la creación directa. [Temario](https://courses.statsbomb.com/courses/introduction-to-football-analytics) |
| Hudl StatsBomb, *Modern Scouting and Data-Driven Recruitment* | Perfiles por rol, construcción de plantilla y contraste con el trabajo de ojeo. | Evaluar las funciones complementarias del candidato y los compañeros elegidos. Mostrar una referencia del mismo puesto en el plantel. [Temario](https://courses.statsbomb.com/courses/modern-scouting-and-data-driven-recruitment) |
| Barça Innovation Hub, *Postgraduate in Sports Analytics* | Redes, eventos, tracking y validación. | Dar a cada conexión su cobertura y mostrar la traza de los pases. Las rupturas de línea y las coberturas defensivas requieren validar la posición de ambos equipos en cada acción. [Temario](https://barcainnovationhub.fcbarcelona.com/education/postgraduate-in-sports-analytics/) |

## Qué puedes medir

| Vista | Qué muestra |
| --- | --- |
| Progresión | Pases progresivos completados por dirección y tasa por 90 minutos compartidos. La lectura por coordenadas aplica los umbrales de Wyscout y muestra también qué proporción de pases de la pareja los supera. La clasificación de FM se publica cuando cada incremento del contador se puede atribuir de forma inequívoca a un pase capturado. La cuota de progresivos indica qué proporción de sus progresivos dirige el emisor a ese compañero durante la coincidencia. |
| Circulación | Pases completados, envíos por 90 y porcentaje de los pases completados del emisor que recibe su compañero. |
| Territorio | Entradas al último tercio y al área, cambios de orientación y recepciones por el centro, carriles interiores o bandas. El campo se divide en cinco carriles de igual ancho. |
| Creación | Centros completados y pases clave directos por dirección, con el recuento y su tasa. |
| Secuencias | Devoluciones A→B→A, pases a un tercer jugador A→B→C y secuencias que terminan en tiro. Con un trío elegido aparecen el tercer jugador seleccionado y las devoluciones dentro de cada pareja. |
| Acciones | Trazado del último partido de la selección y registro de los pases por minuto y dirección. Filtra el mapa por progresivos de FM, progresivos por coordenadas, entradas a zonas, centros o pases clave. |

Filtra por competición, partido, localía, parte del partido, origen del pase y estado del marcador. El selector de trío permite exigir que estén los tres en cancha. El filtro de juego abierto o reanudación se aplica a los eventos. El filtro de marcador aplica también a los minutos compartidos. Los saques de banda quedan fuera del conteo de pases de FM.

## Cómo se calcula

La tasa divide el total de pases de esa dirección por los minutos compartidos con cobertura y multiplica por 90. Los minutos se forman con los intervalos reglamentarios de las alineaciones y cambios de FM. Un jugador cubre el intervalo desde su entrada hasta el minuto de salida, excluido. El agregado suma pases y minutos de todos los partidos elegibles antes de dividir. Un cero exige cobertura suficiente. El guion indica que faltan datos para calcular el indicador. El marcador se reconstruye a partir de los fotogramas continuos de ambos periodos y se cruza con el resultado final del archivo. Para la tasa en empate, ventaja o desventaja solo entran los minutos y los eventos que corresponden a ese estado.

La regla de Wyscout exige un pase completado que reduzca la distancia a la portería rival al menos 30 m dentro del campo propio, 15 m al cruzar la mitad o 10 m dentro del campo rival. Una trayectoria con coordenadas permite calcular esa regla y señalar las entradas a zonas. Para contar líneas rivales rebasadas hace falta conocer también la posición defensiva. [Wyscout](https://dataglossary.wyscout.com/progressive_pass/) · [FIFA Training Centre](https://www.fifatrainingcentre.com/en/fwc2022/efi-metrics/efi-metric--line-breaks.php)

Las secuencias enlazan dos acciones consecutivas cuando el equipo conserva la posesión, el receptor hace la siguiente acción y transcurren como máximo ocho segundos desde la recepción. Las devoluciones y el tercer hombre exigen identidad de receptor en los dos pases. Para un tiro a un toque se acepta la marca de pase clave de FM cuando el siguiente evento es el tiro del receptor con posesión continua. Son recuentos de secuencias observadas.

| Análisis que requiere otra validación | Evidencia requerida |
| --- | --- |
| xG y valor acumulado de una secuencia | Identificador y calidad de cada remate, y una definición de dónde empieza y termina toda la posesión. |
| Pases intentados y precisión hacia un compañero | Destinatario pretendido también en intentos fallidos. |
| Rupturas de línea, desdoblamientos, presión, coberturas y defensa de transición | Posición sincronizada del balón, los dos equipos y la acción. |
| Tasas ajustadas por posesión, rival o formación | Tiempo en posesión, estado táctico verificable y muestras comparables. |
| Valor de posesión o amenaza esperada | Historial representativo para entrenar y validar un modelo sobre los propios partidos de FM. |

## Captura de un partido

1. Juega el partido en vivo con FMMatchLens 0.9.0. Deja que termine y vuelve al calendario para que finalice el archivo `.fmlens`. El importador espera la estructura 2.13 de esa versión.
2. Con Node.js 24 y el código fuente de esa versión, extrae el ZIP de Scouting United y ejecuta el comando desde la carpeta que contiene Import-MatchLens.mjs. Cambia `TEAM_UID` por el ID que usa FM para tu equipo. Puedes pasar varios archivos `.fmlens` en una misma ejecución. [FMMatchLens 0.9.0](https://github.com/osnsyc/FMMatchLens/releases/tag/v0.9.0)

   ```sh
   node Import-MatchLens.mjs "ruta/al/código-de-FMMatchLens-0.9.0" TEAM_UID "scouting-united-match-events.json" "partido.fmlens"
   ```

3. Coloca el JSON en `BepInEx/config/` y pulsa **Actualizar** en Scouting United. La salida del importador informa cuántos eventos incluyen receptor, trayectoria y clasificación atribuible por jugador. Cada ejecución requiere un nombre de salida nuevo para conservar los archivos existentes.
4. Abre **Analítica avanzada → En cancha**. Selecciona dos o tres jugadores y abre la sección de pases. La vista usa el nivel nativo de análisis de rendimiento del club y se habilita desde el nivel 3.

Cada partido se enlaza por equipo, rival, fecha y localía. La huella SHA-256 identifica la captura. Para cada emisor, el panel verifica que el número de pases coincida con el total nativo, exige receptor identificado y valida por separado coordenadas, centros y pases clave. La tasa añade minutos solamente cuando se confirma la cobertura del indicador. Una captura parcial puede conservar acciones consultables. Los filtros por marcador y las secuencias requieren una captura importada por esta versión. La vista también admite los archivos históricos de versión 1 con sus controles correspondientes.

## Encaje de fichajes

En banda, vincula la progresión del lateral con el desborde del extremo y los centros con la amenaza de remate. Si añades un mediocampista, incorpora progresión interior, creación y recuperación. Defensa, mediocampo y ataque usan sus propios indicadores. La referencia del puesto sale de la convocatoria y los minutos del plantel actual.

Cada cifra procede de la tabla de liga de FM. El percentil exige al menos 270 minutos verificados en esa competición y diez registros de la posición por indicador. El tier reúne las tablas disponibles de sus ligas con los valores originales. **Dos fortalezas** exige P75 o más en las dos métricas. **Punto a revisar** señala una métrica en P25 o menos. La vista fundamenta una hipótesis de encaje con datos individuales y conserva visibles las muestras de cada indicador.
