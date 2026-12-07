# [Adaptive MonteCarlo Localization](index.md)

## 1. Introducción

El objetivo de este programa es implementar un sistema de localización probabilística para un robot móvil mediante el algoritmo AMCL (Adaptive MonteCarlo Localization).

Se utiliza un conjunto de partículas que representan posibles posiciones y orientaciones del robot en el mapa.
Cada partícula tiene asociado un peso que indica su probabilidad relativa de corresponder con la posición real.

El algoritmo combina la información de odometría con las medidas del sensor láser para actualizar las partículas y estimar la posición del robot.

## 2. Funcionamiento del algoritmo

### 2.1. Inicialización

Se generan inicialmente 1500 partículas distribuidas uniformemente por las zonas libres del mapa que están conectadas con la posición inicial del robot
Sus orientaciones también se generan aleatoriamente, entre \(-\pi\) y \(\pi\).

De esta forma, se parte de una distribución amplia de posibles posiciones y orientaciones.

### 2.2. Predicción del movimiento (Predict)

Se obtiene el desplazamiento del robot mediante la diferencia entre las lecturas actuales y anteriores de odometría.
Este movimiento se aplica a todas las partículas, añadiendo ruido aleatorio independiente tanto a la traslación como a la rotación.

El ruido permite representar la incertidumbre del movimiento y los posibles errores de la odometría. 
Finalmente, se eliminan las partículas que terminan dentro de paredes o fuera de las zonas válidas del mapa.

### 2.3. Actualización mediante el láser (Weight)

Se evalúa cada partícula comparando las medidas del sensor láser con el mapa. Cuanto mejor coincidan las medidas con los obstáculos del mapa, mayor será el peso de la partícula.

Para reducir el coste computacional, se utiliza uno de cada diez rayos del láser y se descartan las medidas inválidas o fuera del rango establecido.

| Parámetro | Valor | Descripción |
|---|---:|---|
| `LASER_STEP` | 10 | Selección de uno de cada diez rayos |

Se implementan dos modelos de observación:

- **Likelihood Field:** calcula la distancia entre el extremo de cada rayo y la pared más cercana, utilizando un mapa de distancias precalculado.
Es el método utilizado en el algoritmo principal, ya que permite vectorizar los cálculos y resulta más eficiente.



- **Ray Casting:** proyecta cada rayo sobre el mapa hasta encontrar un obstáculo y compara la distancia esperada con la medida real.
Es un método más directo, pero menos eficiente computacionalmente, porque necesita recorrer el mapa para cada rayo y partícula.


Los pesos se calculan mediante una función exponencial basada en el error cuadrático acumulado.
Se utiliza sigma para controlar la tolerancia del modelo, reduciéndolo progresivamente para hacer la evaluación más precisa.

| Parámetro | Valor | Descripción |
|---|---:|---|
| `D_MAX` | 0.5 m | Error máximo por rayo |
| `SIGMA_INIT` | 0.8 m | Tolerancia inicial |
| `SIGMA` | 0.3 m | Tolerancia final |

Para optimizar el proceso se utiliza un mapa de distancias precalculado, operaciones vectorizadas y logaritmos para evitar problemas numéricos con probabilidades muy pequeñas.
Finalmente, se eliminan las partículas con pesos prácticamente nulos y se normalizan los restantes.

#### Comparación visual de los modelos de observación

**Ray Casting**

En el siguiente vídeo se muestra el funcionamiento del método Ray Casting, que proyecta los rayos desde cada partícula hasta encontrar un obstáculo y compara las distancias obtenidas con las medidas reales del láser. Se pueden observar algunos tirones durante la reproducción debido al elevado coste computacional de este método.

<video width="640" height="360" controls>
  <source src="video/ray.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>

**Likelihood Field**

En este vídeo se muestra el método Likelihood Field, que evalúa la distancia entre los extremos de los rayos medidos y las paredes más cercanas del mapa. Su implementación permite optimizar los cálculos mediante operaciones vectorizadas.

<video width="640" height="360" controls>
  <source src="video/likelihood.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>

### 2.4. Estimación y visualización

La posición se estima antes del remuestreo, tomando como referencia la partícula con mayor peso y calculando la media ponderada de las partículas cercanas.
Para la orientación se utiliza una media circular.

Para visualizar la distribución se seleccionan hasta 500 partículas.
Exclusivamente para el visor, se asigna un peso de 1 a todas ellas, de modo que se representen independientemente de su probabilidad real.
Esto no modifica los pesos originales utilizados por el algoritmo.

### 2.5. Generación de una nueva población (Resampling)

Se genera una nueva población seleccionando partículas según sus pesos: las más probables tienen más posibilidades de generar descendientes.

Se implementan dos métodos:

- **Roulette:** se utiliza la distribución acumulada de los pesos normalizados.
Para seleccionar cada descendiente se genera un número aleatorio independiente, que determina qué intervalo de probabilidad corresponde al padre.
Esto permite que cada selección sea independiente, pero puede producir una variabilidad mayor en el número de descendientes de cada partícula.

- **Systematic:** se genera un único desplazamiento aleatorio inicial y, a partir de él, se seleccionan puntos equidistantes sobre la distribución acumulada.
Así, las selecciones quedan repartidas de forma más uniforme y se reduce la variabilidad del remuestreo.

La principal diferencia es que Roulette realiza selecciones independientes, mientras que Systematic distribuye las selecciones de forma más regular. En esta implementación se utiliza `systematic` por defecto, aunque el método puede cambiarse mediante `RESAMPLE_MODE`.

Después del remuestreo se añade un pequeño ruido a las posiciones y orientaciones para mantener la diversidad de las partículas
También se comprueba que los descendientes no terminen dentro de paredes y se reinician sus pesos con el mismo valor.

#### Comparación visual de los métodos de remuestreo

**Systematic Resampling**

<video width="640" height="360" controls>
  <source src="video/systematic.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>

**Roulette Resampling**

<video width="640" height="360" controls>
  <source src="video/roulette.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>

**Comparación**

Visualmente apenas se aprecian diferencias entre ambos métodos. Esto se debe, en parte, al número relativamente elevado de partículas utilizado en la implementación (entre 200 y 1500),
que hace que las diferencias estadísticas del proceso de selección sean menos evidentes.
No obstante, Systematic presenta una menor variabilidad en el remuestreo, especialmente cuando se trabaja con poblaciones más pequeñas.


### 2.6. Detección de pérdida de localización

Se utilizan dos indicadores para detectar si el robot ha perdido su localización:

- **Fit:** mide el error RMS de los rayos de la mejor partícula. Un error elevado indica un mal ajuste con el mapa.

- **Partículas supervivientes:** se comprueba qué porcentaje de partículas permanece después de la ponderación.

| Parámetro | Valor | Descripción |
|---|---:|---|
| `LOST_ALIVE_FRACTION` | 0.05 | Fracción mínima de partículas supervivientes |
| `LOST_CYCLES` | 8 | Actualizaciones consecutivas para declarar pérdida |

Para evitar reinicios por errores puntuales, se necesitan ocho actualizaciones consecutivas con alguno de estos indicadores en mal estado.

Cuando se confirma la pérdida, se reinicia la población con una distribución uniforme y el número máximo de partículas, permitiendo recuperar la localización.

### 2.7. Número adaptativo de partículas

El número de partículas se adapta según la incertidumbre de la localización, utilizando dos indicadores: la dispersión de las partículas y la calidad del ajuste con el láser (Fit).

| Parámetro | Valor | Descripción |
|---|---:|---|
| `N_MIN` | 200 | Número mínimo de partículas |
| `N_MAX` | 1500 | Número máximo de partículas |

Cuando el robot está bien localizado, se reduce el número de partículas para ahorrar recursos. Si aumenta la incertidumbre, se incrementa para mejorar la exploración.

El aumento es inmediato, mientras que la reducción se realiza progresivamente, con un máximo del 10 % por actualización. El nuevo número objetivo se aplica en la siguiente generación de partículas.

## 3. Otros aspectos

- **Actualización del filtro:** solo se ejecuta cuando el desplazamiento supera 0.01 m o el giro supera 1 grado.
Estos umbrales son pequeños y se han establecido principalmente para evitar ejecutar el filtro continuamente cuando el robot apenas se mueve, previniendo así posibles parones y trabajo computacional innecesario.

- **Movimiento:** el robot utiliza una pequeña máquina de estados para avanzar y girar al detectar obstáculos.

- **Evaluación:** cada diez actualizaciones se compara la posición estimada con la posición real del simulador para medir el error. Esta última no interviene en el algoritmo de localización.

## 4. Conclusión

La implementación parte del MCL clásico e incorpora mejoras para aumentar su eficiencia y robustez.

Destacan el ruido en el modelo de movimiento, la optimización del modelo de observación, los distintos métodos de remuestreo y la adaptación del número de partículas.


Además, el sistema de detección de pérdida permite reinicializar la población cuando la localización deja de ser fiable, aumentando las posibilidades de recuperar la posición correcta del robot.

## 5. Pruebas de funcionamiento

**Funcionamiento general y recuperación de la localización**

En este vídeo se muestra la implementación con los valores habituales de velocidad lineal (\(v\)) y angular (\(w\)).
Durante la prueba se provoca una pérdida de localización para comprobar que el sistema es capaz de detectarla y reinicializar las partículas para recuperarse.
También se puede observar en la terminal cómo varía el número de partículas durante la ejecución.

<video width="640" height="360" controls>
  <source src="video/normal.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>

**Funcionamiento con distintas velocidades**

En esta segunda prueba se utiliza la misma implementación, pero modificando las velocidades lineal (\(v\)) y angular (\(w\)) del robot.
Se puede comprobar que el sistema continúa localizando correctamente al robot y que el filtro se adapta a los cambios de velocidad mediante el modelo de movimiento y la actualización de las partículas.
Debido al mayor error e incertidumbre acumulados durante los movimientos a más velocidad, aumenta la dispersión de las partículas y el sistema adaptativo incrementa su número para mejorar la precisión de la localización.

<video width="640" height="360" controls>
  <source src="video/speed.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>
