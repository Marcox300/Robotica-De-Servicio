# [Estudio de aprendizaje neuronal End-to-End para un robot siguelíneas](index.md)

> **Proyecto:** control visual de un robot siguelíneas mediante aprendizaje supervisado  
> **Framework:** PyTorch  
> **Arquitectura:** PilotNet modificada con dos cabezas de regresión  
> **Salidas:** velocidad lineal (`v`) y velocidad angular (`w`)

---

## 1. Introducción

El objetivo de este trabajo es controlar un coche de Fórmula 1 simulado, equipado con una cámara frontal, para que siga la línea roja situada en el centro de la pista. En lugar de detectar explícitamente la línea con OpenCV y calcular el control mediante un PID, se utiliza **Behavior Cloning**, una forma de **Imitation Learning**: se recopilan imágenes y órdenes de movimiento de un experto, y se entrena una red neuronal para imitar esas órdenes directamente. En cada iteración, la imagen de cámara se procesa y se entrega a la red, que estima las dos magnitudes de movimiento del coche.

- `v`: velocidad lineal, asociada al avance del robot.
- `w`: velocidad angular, asociada al giro del robot.

Se estudian **tres experimentos/datasets**:

1. **Dataset proporcionado:** conjunto facilitado para el ejercicio, con **50.000 muestras etiquetadas**.
2. **Dataset propio base:** conjunto recopilado mediante el experto/controlador de referencia, con **50.513 muestras etiquetadas**.
3. **Dataset propio con recuperación:** el dataset propio base ampliado con **94 ejemplos de recuperación sin visión de línea**, con un total de **50.607 muestras etiquetadas**.

Los tres experimentos se analizan a partir de las gráficas entregadas. El código de entrenamiento utilizado corresponde a `train_e2e_v2.py`.

### Objetivos

- Describir la arquitectura neuronal y justificar su estructura.
- Documentar el origen y el tratamiento de los datos.
- Explicar el balanceo y el aumento de datos.
- Identificar los hiperparámetros de entrenamiento.
- Analizar la evolución de la pérdida y del error.
- Comparar el comportamiento de los tres experimentos.
- Identificar limitaciones y proponer mejoras para una evaluación más rigurosa.

---

## 2. Descripción del problema y del enfoque End-to-End

El sistema aprende una función aproximada:

$$
f_\theta(I) = (\hat{v}, \hat{w})
$$

donde:

- \(I\) es la imagen capturada por la cámara.
- \(\theta\) representa los parámetros aprendidos por la red.
- \(\hat{v}\) es la velocidad lineal predicha.
- \(\hat{w}\) es la velocidad angular predicha.

Durante el entrenamiento, las imágenes se emparejan con las órdenes de movimiento de referencia (`v`, `w`). La red ajusta sus parámetros para reducir la diferencia entre sus predicciones y esas etiquetas.

Este planteamiento permite aprender directamente una relación entre la apariencia de la línea y el movimiento que debe realizar el robot. No obstante, la calidad del comportamiento aprendido depende de que los datos representen adecuadamente las situaciones que encontrará el robot durante su funcionamiento: rectas, curvas, curvas cerradas, cambios de iluminación y diferentes velocidades.

---

## 3. Datasets utilizados

### 3.1. Dataset proporcionado

Es el conjunto de datos entregado para realizar el ejercicio. Contiene imágenes y sus etiquetas de movimiento. En las gráficas de distribución se observa que:

- La velocidad lineal está concentrada principalmente en un intervalo aproximado de 4 a 7, con una acumulación muy marcada cerca del extremo inferior.
- La velocidad angular presenta valores positivos y negativos, con una concentración importante alrededor de cero y menor frecuencia en los giros de mayor magnitud.
- La distribución angular es más amplia que una única clase de movimiento recto, aunque las muestras cercanas a cero tienen una presencia destacada.

Esta distribución indica que el conjunto incluye movimiento recto y giros a ambos lados, pero no de forma uniforme. El desequilibrio entre movimientos frecuentes y menos frecuentes justifica estudiar mecanismos de balanceo.

**Gráfica de distribución:**

![Distribución de etiquetas del dataset proporcionado](resultados/dataset_dado/distribucion_etiquetas.png)

**Ejemplos de imágenes y etiquetas:**

![Ejemplos del dataset proporcionado](resultados/dataset_dado/ejemplos.png)

### 3.2. Dataset propio obtenido mediante el experto

Este conjunto se ha generado con un experto propio que conduce el coche mediante procesamiento de imagen con OpenCV y un controlador PD. Durante la conducción se guardan las imágenes de la cámara junto con las órdenes de velocidad lineal y angular (`v`, `w`) enviadas al coche; esos pares forman las muestras supervisadas para el aprendizaje. El dataset propio contiene **50.513 pares imagen-etiqueta** recogidos en los tres circuitos de entrenamiento, recorriendo cada circuito en ambos sentidos. No incluye el circuito simple, que se reserva para evaluar la solución neuronal.

En este experimento, el experto busca que el coche avance a **mayor velocidad** que en el comportamiento representado por el dataset proporcionado. Por tanto, las etiquetas no solo proceden de otro controlador: también describen un objetivo de conducción más rápido. Como el enfoque End-to-End imita las órdenes del experto, la red debe aprender a reproducir ese régimen de velocidad, no necesariamente el del dataset proporcionado.

En las gráficas se aprecia una distribución distinta a la del dataset proporcionado:

- La velocidad lineal cubre un intervalo mucho más amplio, aproximadamente de 0 a 30, con una concentración elevada en la zona de velocidades altas.
- La velocidad angular se concentra alrededor de cero, pero presenta una dispersión mucho mayor, con valores que visualmente alcanzan aproximadamente entre -7,5 y 7,5.
- Hay muestras de giros de magnitud elevada, además de movimientos próximos a la trayectoria recta.

Estas diferencias son relevantes: el experto propio genera etiquetas en escalas y rangos distintos porque busca una conducción más rápida. El rango lineal más amplio es, por tanto, coherente con el objetivo del experto y no debe interpretarse automáticamente como ruido o como un defecto del dataset. El modelo está aprendiendo una política de conducción distinta. Por ello, no se debe interpretar una diferencia de MAE como una comparación directa de calidad sin considerar las unidades, la amplitud y la distribución de las variables ni el objetivo de velocidad de cada experto.

**Gráfica de distribución:**

![Distribución de etiquetas del dataset propio](resultados/dataset_propio/distribucion_etiquetas.png)

**Ejemplos de imágenes y etiquetas:**

![Ejemplos del dataset propio](resultados/dataset_propio/ejemplos.png)

### 3.3. Dataset propio ampliado con recuperación sin visión de línea

Se ha realizado un tercer entrenamiento utilizando el mismo dataset propio de 50.513 muestras, al que se han añadido **94 ejemplos de recuperación sin visión de línea**. El nuevo conjunto contiene **50.607 pares imagen-etiqueta**. Estos ejemplos incorporan situaciones en las que el coche ha perdido la referencia visual de la línea y debe aprender el comportamiento de recuperación registrado por el experto.

La ampliación representa aproximadamente el **0,186 %** del total del nuevo dataset (94 de 50.607 muestras). Aunque el porcentaje es pequeño, puede ser relevante porque introduce una situación de control específica que podría estar ausente o infrarrepresentada en los datos ordinarios. Su utilidad depende de la calidad y diversidad de esos ejemplos, de sus etiquetas y de cuántos queden en el subconjunto de entrenamiento después de la división.

**Distribución de etiquetas:**

![Distribución de etiquetas del dataset propio con recuperación](resultados/dataset_propio_recuperacion/distribucion_etiquetas.png)

**Ejemplos de imágenes y etiquetas:**

![Ejemplos del dataset propio con recuperación](resultados/dataset_propio_recuperacion/ejemplos.png)

La gráfica permite inspeccionar visualmente las imágenes y sus órdenes de velocidad. Para confirmar que la red ha aprendido específicamente a recuperar la línea, será necesario evaluar por separado esas situaciones o utilizar un conjunto independiente de episodios de recuperación.

### 3.4. Comparación de las distribuciones

| Aspecto | Dataset proporcionado | Dataset propio base | Dataset propio + recuperación |
|---|---:|---:|---:|
| Muestras etiquetadas | 50.000 | 50.513 | 50.607 |
| Incremento frente al propio base | — | — | +94 |
| Velocidad lineal (lectura visual) | Concentrada aprox. entre 4 y 7 | Rango aprox. 0–30 | Rango aprox. 0–30 |
| Velocidad angular (lectura visual) | Aprox. entre -2 y 2 | Aprox. entre -7,5 y 7,5 | Aprox. entre -7,5 y 7,5 |
| Ejemplos nuevos de recuperación | No especificado | 0 | 94 |
| Objetivo de conducción | Régimen del ejercicio | Experto orientado a mayor velocidad | Experto orientado a mayor velocidad + recuperación |

Los rangos anteriores son lecturas visuales aproximadas de los histogramas, no estadísticas calculadas a partir de los CSV originales.

**Implicación:** los tres conjuntos no representan exactamente el mismo régimen de control. El experto de los datasets propios busca una conducción más rápida, lo que explica que sus etiquetas de velocidad lineal alcancen valores mucho mayores. Los dos datasets propios tienen distribuciones generales parecidas, porque el tercero añade 94 ejemplos al segundo; ambos representan ese objetivo de mayor velocidad y cubren también una amplitud angular mayor que el dataset proporcionado. No sería justo concluir que el dataset proporcionado es mejor únicamente porque sus errores absolutos o pérdidas son menores: cada red está aprendiendo a imitar una política y una escala de velocidades diferentes. La comparación debe considerar si se busca precisión al reproducir cada experto o cuál de los dos comportamientos resulta más adecuado para el robot. Para comparar la calidad de seguimiento, sería conveniente evaluar ambos modelos en recorridos comunes y medir tanto el error de control como la velocidad alcanzada, la estabilidad y las salidas de línea.

---

## 4. Preprocesamiento de las imágenes

El código realiza un preprocesamiento común para convertir las imágenes originales en entradas de tamaño fijo.

### 4.1. Recorte

Se eliminan las filas superiores de la imagen mediante:

```python
CROP_TOP = 120
```

El recorte se calcula proporcionalmente respecto a una altura de referencia de 480 píxeles. La finalidad es centrar la entrada en la zona de la imagen relevante para seguir la línea y reducir información visual que no resulta necesaria para la tarea.

### 4.2. Redimensionamiento

La imagen recortada se redimensiona a:

```python
IMG_W = 200
IMG_H = 66
```

Por tanto, la entrada de la red tiene dimensiones:

$$
3 \times 66 \times 200
$$

Los tres canales corresponden a la imagen en color. El código utiliza OpenCV y mantiene el orden BGR.

### 4.3. Normalización

Los píxeles, inicialmente en el intervalo `[0, 255]`, se transforman al intervalo `[-1, 1]`:

$$
x_{norm} = 2\left(\frac{x}{255}\right)-1
$$

La misma transformación debe aplicarse durante la inferencia en el simulador o en el robot. El recorte, el tamaño y el orden de los canales también deben coincidir con los utilizados en el entrenamiento.

### 4.4. Caché de imágenes

La variable `CACHE_DIR = "salida"` identifica la carpeta de caché. El programa guarda las imágenes ya preprocesadas en un archivo `.npy` y las reutiliza en ejecuciones posteriores.

La caché evita repetir la lectura, el recorte y el redimensionamiento de las imágenes. **No evita volver a entrenar la red neuronal**.

La carpeta `salida_v2`, configurada mediante `OUT_DIR`, es el destino de los resultados del entrenamiento v2.

---

## 5. División de los datos

El código divide los índices del conjunto de datos en tres subconjuntos:

| Subconjunto | Tamaño configurado | Función |
|---|---:|---|
| Entrenamiento | Resto de muestras | Ajustar los pesos de la red |
| Validación | Hasta 4.000 muestras | Supervisar el aprendizaje y seleccionar el mejor modelo |
| Prueba | Hasta 1.000 muestras | Evaluación final con muestras no utilizadas para optimizar los pesos |

La división se realiza mediante `train_test_split`, utilizando estratificación basada en los estratos definidos a partir de las etiquetas. Se fija la semilla `SEED = 123`.

El conjunto de prueba se reserva antes del entrenamiento. La validación se utiliza para calcular la pérdida y seleccionar los pesos que obtienen el mejor resultado de validación.

Los tamaños indicados son los máximos configurados: el código aplica `min()` en función del número de muestras disponible. Los CSV contienen 50.000, 50.513 y 50.607 filas de datos, respectivamente. Sin los índices de partición guardados no se puede afirmar cuántos ejemplos exactos quedan en entrenamiento, validación y prueba, ni en qué partición caen los 94 ejemplos nuevos.

### Precaución sobre la independencia de las muestras

Si las imágenes proceden de secuencias de vídeo o recorridos consecutivos, una división aleatoria puede colocar imágenes casi idénticas en entrenamiento y prueba. Esto podría producir una estimación demasiado optimista de la generalización.

Como mejora metodológica, convendría dividir por recorrido, sesión o secuencia de captura, de manera que el conjunto de prueba contenga recorridos no vistos durante el entrenamiento.

---

## 6. Balanceo del dataset

El código intenta reducir el predominio de los movimientos frecuentes y dar más importancia a los menos representados.

### 6.1. Estratificación por velocidad angular y lineal

La función `make_strata()` crea estratos a partir de:

- La magnitud de la velocidad angular, usando `abs(w)`.
- Una división binaria de la velocidad lineal, mediante el umbral `v > 4.05`.

Los intervalos angulares se definen con:

```python
np.digitize(np.abs(y[:, 1]), [0.15, 0.5, 1.0, 1.5, 2.0])
```

Esto genera grupos de distinta magnitud de giro. El uso de `abs(w)` hace que un giro a izquierda y su equivalente a derecha pertenezcan al mismo intervalo angular.

### 6.2. Pesos por frecuencia

Cada muestra recibe un peso inversamente proporcional a la frecuencia de su estrato:

$$
p_i \propto \frac{1}{n_{s(i)}^{\,\alpha}}
$$

donde:

- \(n_{s(i)}\) es el número de muestras del estrato de la muestra \(i\).
- \(\alpha\) es `BALANCE_POWER`.
- En este entrenamiento, \(\alpha = 0.5\).

Un estrato menos frecuente obtiene un peso mayor. El exponente 0,5 aplica un balanceo parcial: no iguala completamente el peso total de todos los estratos, como ocurriría con un exponente 1.

### 6.3. Muestreo ponderado

El entrenamiento utiliza `WeightedRandomSampler` con reemplazo. De esta forma, las muestras de estratos poco frecuentes tienen más posibilidades de aparecer en los lotes de entrenamiento.

El muestreador no crea nuevas observaciones reales: modifica la frecuencia con la que se seleccionan las existentes.

**Diferencia entre muestras originales y muestras usadas por época:** los 50.607 elementos del dataset ampliado son pares imagen-etiqueta antes de la división. El código divide primero los índices en entrenamiento, validación y prueba. Después, `MIRROR_AUGMENT=True` duplica virtualmente solo el subconjunto de entrenamiento: `DrivingDataset` devuelve una versión original y otra volteada horizontalmente, cambiando `w` a `-w` en la versión reflejada. Validación y prueba no se duplican mediante espejo. Además, `WeightedRandomSampler` muestrea con reemplazo y utiliza `num_samples=len(train_set)`, donde `train_set` ya tiene el doble de longitud cuando el espejo está activado.

Por tanto, el dataset nuevo **no tiene 101.214 imágenes originales**. Tiene 50.607 pares imagen-etiqueta. El espejo duplica virtualmente solo el conjunto de entrenamiento después de la partición; los 94 ejemplos de recuperación también se reflejarán si han quedado en entrenamiento. El muestreo ponderado modifica la frecuencia de selección, pero no añade nuevas imágenes físicas al dataset.

### 6.4. Aumento mediante espejo

Se activa:

```python
MIRROR_AUGMENT = True
```

Cada imagen de entrenamiento se duplica mediante un volteo horizontal. La etiqueta angular cambia de signo, mientras que la velocidad lineal se mantiene:

$$
(v,w) \longrightarrow (v,-w)
$$

Esta transformación es coherente con la simetría esperada de una cámara y una pista simétricas: invertir horizontalmente la imagen intercambia el sentido del giro.

La transformación debe utilizarse con cuidado si el entorno, la pista, la cámara o el comportamiento del experto no son simétricos.

### 6.5. Aumento fotométrico

También se activa:

```python
AUGMENT = True
```

Durante el entrenamiento se modifican aleatoriamente brillo y contraste. El factor de contraste se muestrea entre 0,7 y 1,3 y el desplazamiento de brillo entre -0,2 y 0,2, trabajando sobre imágenes normalizadas en `[-1, 1]`.

El objetivo es reducir la dependencia de condiciones de iluminación concretas.

### 6.6. Limitación del balanceo al aplicarlo al dataset propio

Los umbrales de estratificación son fijos y parecen ajustados a un rango angular más reducido. En el dataset propio, los valores de `|w|` superan visualmente 2 con bastante amplitud, por lo que todos esos casos quedan agrupados en el último intervalo angular. Además, el umbral `v > 4.05` puede separar poco las velocidades del dataset propio, ya que gran parte de sus muestras están por encima de ese valor.

Por ello, aunque el código aplica el mismo procedimiento, **el balanceo no necesariamente tiene el mismo significado ni la misma eficacia en los dos datasets**.

Como mejora, se recomienda definir los intervalos a partir de percentiles o de límites físicos relevantes para cada dataset, inspeccionar los recuentos por estrato y comprobar los pesos efectivos antes y después del muestreo.

---

## 7. Arquitectura de la red neuronal

Se utiliza una **Red Neuronal Convolucional (CNN, Convolutional Neural Network)** basada en la arquitectura **PilotNet**, adaptada para resolver un problema de **regresión supervisada End-to-End** aplicado al control de un robot siguelíneas.

La CNN recibe imágenes BGR capturadas por la cámara y aprende automáticamente a extraer características visuales relevantes, como la posición, orientación y curvatura de la línea. Se conserva el orden BGR utilizado por OpenCV tanto durante el entrenamiento como en la aplicación.

A diferencia de un problema de clasificación, la red no predice categorías, sino dos valores numéricos continuos:

- `v`: velocidad lineal del robot.
- `w`: velocidad angular del robot.

La arquitectura está formada por tres bloques principales:

1. **Bloque convolucional (CNN):** cinco capas convolucionales encargadas de extraer características espaciales de las imágenes.
2. **Tronco denso compartido:** dos capas totalmente conectadas que procesan las características extraídas.
3. **Dos cabezas de regresión:** ramas independientes que predicen la velocidad lineal y la velocidad angular.

La salida final tiene dos neuronas, una para cada variable de control, con activación lineal para permitir la predicción de valores continuos.

### 7.1. Bloque convolucional

La red contiene cinco capas convolucionales:

| Capa | Canales de entrada | Canales de salida | Kernel | Stride |
|---|---:|---:|---:|---:|
| Conv1 | 3 | 24 | 5 × 5 | 2 |
| Conv2 | 24 | 36 | 5 × 5 | 2 |
| Conv3 | 36 | 48 | 5 × 5 | 2 |
| Conv4 | 48 | 64 | 3 × 3 | 1 |
| Conv5 | 64 | 64 | 3 × 3 | 1 |

Cada convolución va seguida de una activación ELU. Las capas convolucionales extraen características visuales progresivamente más complejas, como bordes, orientación de la línea, posición relativa y geometría de la trayectoria.

### 7.2. Tronco denso compartido

Después de las convoluciones, las características se aplanan y pasan por:

- Dropout de 0,3.
- Primera capa densa de 200 neuronas, con ELU.
- Segunda capa densa de 200 neuronas, con ELU.

Este bloque constituye el **tronco compartido** (*shared trunk*). Aprende una representación común de la imagen que utilizan las dos salidas.

### 7.3. Dos cabezas de regresión

A partir de la representación compartida se crean dos ramas independientes:

| Cabeza | Capa oculta | Salida | Variable |
|---|---:|---:|---|
| `head_v` | 50 neuronas | 1 neurona | Velocidad lineal |
| `head_w` | 50 neuronas | 1 neurona | Velocidad angular |

Cada cabeza contiene una capa lineal de 50 neuronas con activación ELU y una capa lineal final de una neurona.

La salida conjunta tiene forma `(N, 2)`:

$$
\hat{y} = [\hat{v}, \hat{w}]
$$

Esta arquitectura permite compartir la extracción visual y, a la vez, especializar el aprendizaje de la velocidad lineal y la angular.

### 7.4. Número de parámetros

A partir de las dimensiones de entrada y de las capas definidas en el código, la arquitectura tiene aproximadamente **422.350 parámetros entrenables**.

---

## 8. Normalización de las etiquetas

Las variables de salida se normalizan usando la media y la desviación típica del subconjunto de entrenamiento:

$$
y_{norm} = \frac{y-\mu}{\sigma}
$$

En el caso de `w`, el código fuerza la media a cero:

```python
y_mean[1] = 0.0
```

Esto permite que la transformación de espejo `w -> -w` sea exacta también en el espacio normalizado.

La red aprende las dos variables normalizadas. Para devolver predicciones en unidades reales se aplica la transformación inversa:

$$
\hat{y}_{real} = \hat{y}_{norm}\sigma+\mu
$$

Las estadísticas se guardan en `norm_stats.json` y se incorporan también al wrapper de exportación ONNX.

---

## 9. Hiperparámetros de entrenamiento

Los valores identificados en el código `train_e2e_v2.py` son:

| Hiperparámetro | Valor |
|---|---:|
| Semilla | 123 |
| Épocas máximas | 60 |
| Batch size | 128 |
| Learning rate inicial | 0,001 |
| Optimizador | Adam |
| Función de pérdida | MSE |
| Early stopping | 10 épocas sin mejora |
| Scheduler | ReduceLROnPlateau |
| Factor de reducción del LR | 0,5 |
| Paciencia del scheduler | 3 épocas |
| Dropout | 0,3 |
| Neuronas del tronco | 200 – 200 |
| Neuronas ocultas por cabeza | 50 |
| Balance power | 0,5 |
| Aumento fotométrico | Activado |
| Aumento por espejo | Activado |
| Número de workers | 4 |
| Tamaño de prueba configurado | 1.000 |
| Tamaño de validación configurado | 4.000 |

### 9.1. Optimizador Adam

Adam actualiza los pesos usando estimaciones adaptativas de los momentos del gradiente. Se configura con una tasa de aprendizaje inicial de \(10^{-3}\).

### 9.2. Función de pérdida MSE

La pérdida utilizada durante el entrenamiento es el error cuadrático medio:

$$
MSE = \frac{1}{N}\sum_{i=1}^{N}(\hat{y}_i-y_i)^2
$$

Se calcula sobre las dos salidas normalizadas. Penaliza más los errores grandes debido al cuadrado de la diferencia.

### 9.3. Scheduler

`ReduceLROnPlateau` reduce la tasa de aprendizaje a la mitad cuando la pérdida de validación deja de mejorar durante tres épocas. Esto permite realizar ajustes más pequeños cuando el entrenamiento se aproxima a una zona estable.

### 9.4. Early stopping

El entrenamiento se detiene si la pérdida de validación no mejora durante diez épocas consecutivas. Se guarda el estado del modelo que consigue la mejor validación, no necesariamente el de la última época ejecutada.

---

## 10. Métricas de evaluación

El código calcula varias métricas para evaluar aspectos diferentes del comportamiento.

### 10.1. MSE ponderado

La validación y la prueba calculan un MSE normalizado ponderado por los pesos de los estratos. De esta forma, los grupos menos frecuentes tienen mayor influencia en la métrica global.

Hay que tener en cuenta que el MSE de entrenamiento que se registra en la curva se calcula sin ponderar, mientras que el MSE de validación sí es ponderado. Por tanto, no son magnitudes calculadas exactamente de la misma manera.

### 10.2. MAE de velocidad lineal

$$
MAE_v = \frac{1}{N}\sum_i |\hat{v}_i-v_i|
$$

Mide el error medio absoluto de la velocidad lineal en sus unidades originales.

### 10.3. MAE de velocidad angular

$$
MAE_w = \frac{1}{N}\sum_i |\hat{w}_i-w_i|
$$

Mide el error medio absoluto de la velocidad angular en sus unidades originales.

### 10.4. MAE angular en curvas

El código calcula además el MAE angular para las muestras que cumplen:

$$
|w| > 0.5
$$

Esta métrica es especialmente relevante para un siguelíneas porque permite estudiar el error cuando el robot está girando, y no solamente cuando avanza aproximadamente recto.

### 10.5. Coeficiente de determinación R²

En el conjunto de prueba se calcula:

$$
R^2 = 1 -
\frac{\sum_i(y_i-\hat{y}_i)^2}
{\sum_i(y_i-\bar{y})^2}
$$

Se calcula de forma independiente para `v` y `w`. Un valor próximo a 1 indica que las predicciones explican una proporción elevada de la variabilidad de la variable. Un valor próximo a 0 indica un rendimiento similar al predictor constante basado en la media; puede ser negativo si el modelo es peor que ese predictor.

**Limitación de los archivos recibidos:** los ZIP contienen las gráficas, pero no los registros de consola ni los valores numéricos finales. Por ello, este README no asigna cifras exactas de MSE de prueba ni de R².

---

## 11. Resultados del dataset proporcionado

### 11.1. Evolución de la pérdida

![Curvas de pérdida del dataset proporcionado](resultados/dataset_dado/curva_perdida.png)

La curva muestra una reducción progresiva de la pérdida de entrenamiento y validación. La validación desciende con rapidez en las primeras épocas y después continúa mejorando de forma más gradual.

En la parte final, la pérdida de entrenamiento se sitúa visualmente alrededor de 0,007 y la de validación alrededor de 0,014. Son estimaciones visuales de la gráfica, no valores extraídos del registro de entrenamiento.

La separación entre ambas curvas es relativamente reducida. No se aprecia una divergencia creciente marcada, lo que sugiere un ajuste razonablemente estable para este conjunto.

### 11.2. Error angular

![Curvas MAE del dataset proporcionado](resultados/dataset_dado/curva_mae.png)

El MAE angular disminuye desde valores iniciales cercanos a 0,10–0,11 hasta aproximadamente 0,06 rad/s. El error en curvas también desciende y termina visualmente en un nivel parecido al error angular global.

Esto indica que, en este experimento, el modelo consigue reducir el error tanto en el conjunto completo de validación como en las muestras de giro definidas por `|w| > 0.5`.

### 11.3. Predicción real frente a predicción estimada

![Predicción real frente a predicción estimada del dataset proporcionado](resultados/dataset_dado/real_vs_predicho.png)

Los puntos de ambas salidas se distribuyen cerca de la diagonal ideal:

$$
\hat{y}=y
$$

La salida `v` muestra una relación visual estrecha entre valor real y predicho. La salida `w` también presenta una alineación clara, aunque se observa dispersión alrededor de la diagonal.

Estas gráficas corresponden a las predicciones del conjunto de prueba, de acuerdo con el código que genera `real_vs_predicho.png`.

### 11.4. Errores angulares más elevados

![Peores errores angulares del dataset proporcionado](resultados/dataset_dado/peores_errores.png)

La figura recoge las 25 imágenes con mayor error absoluto de velocidad angular. Permite inspeccionar situaciones visuales donde el modelo no reproduce bien la orden angular del experto.

La existencia de errores elevados en algunas muestras no contradice que el comportamiento global sea bueno: las métricas medias pueden ocultar fallos puntuales. Para un robot físico, estos casos deben revisarse porque un error angular grande puede provocar que el robot se salga de la línea.

---

## 12. Resultados del dataset propio

### 12.1. Evolución de la pérdida

![Curvas de pérdida del dataset propio](resultados/dataset_propio/curva_perdida.png)

La pérdida de entrenamiento desciende de forma continuada. La pérdida de validación mejora especialmente durante las primeras épocas, pero después se estabiliza aproximadamente en torno a 0,09–0,10, con oscilaciones y sin seguir la reducción de entrenamiento.

Al final de la gráfica, la pérdida de entrenamiento se aproxima visualmente a 0,04, mientras que la validación permanece cerca de 0,095. Son lecturas aproximadas de la figura.

La separación creciente entre entrenamiento y validación es una señal compatible con **sobreajuste**: la red continúa ajustándose a las muestras de entrenamiento, pero no obtiene una mejora equivalente en datos de validación.

El mecanismo de early stopping limita la continuación del entrenamiento cuando la validación deja de mejorar.

### 12.2. Error angular

![Curvas MAE del dataset propio](resultados/dataset_propio/curva_mae.png)

El MAE angular global desciende al principio y después se mantiene aproximadamente alrededor de 0,29–0,30 rad/s.

El MAE angular en curvas se mantiene considerablemente más alto, aproximadamente alrededor de 0,51–0,55 rad/s en buena parte de la gráfica. Esto muestra que los giros son una dificultad importante para el modelo entrenado con este conjunto.

La diferencia entre el error global y el error en curvas es especialmente relevante para el robot siguelíneas: el modelo puede reproducir razonablemente los movimientos próximos a una trayectoria recta, pero presentar más dificultad cuando debe estimar giros de mayor magnitud.

### 12.3. Predicción real frente a predicción estimada

![Predicción real frente a predicción estimada del dataset propio](resultados/dataset_propio/real_vs_predicho.png)

La predicción de velocidad lineal mantiene una relación visual clara con los valores reales, aunque hay dispersión alrededor de la diagonal, especialmente en algunas zonas.

En la velocidad angular se observa una nube de puntos más dispersa. El modelo captura la tendencia general, pero comete errores mayores en comparación con el resultado visual del dataset proporcionado.

La mayor amplitud de las etiquetas angulares y la concentración de muestras alrededor de cero pueden contribuir a esta dificultad. La gráfica por sí sola no permite identificar una causa única.

### 12.4. Errores angulares más elevados

![Peores errores angulares del dataset propio](resultados/dataset_propio/peores_errores.png)

Las 25 muestras con mayor error angular permiten identificar situaciones en las que la predicción del giro se aleja más de la etiqueta del experto.

Es importante inspeccionar si estos errores corresponden a curvas cerradas, transiciones entre recta y curva, imágenes ambiguas o situaciones poco frecuentes. La figura permite una inspección visual, pero no basta para atribuir una causa concreta a cada error sin consultar las etiquetas y predicciones numéricas.

---

## 13. Resultados del dataset propio ampliado con recuperación

### 13.1. Evolución de la pérdida

![Curvas de pérdida del dataset propio con recuperación](resultados/dataset_propio_recuperacion/curva_perdida.png)

La pérdida de entrenamiento desciende de forma sostenida y termina visualmente cerca de **0,056**. La pérdida de validación baja en las primeras épocas, presenta oscilaciones y después se mantiene aproximadamente alrededor de **0,108–0,11**. Son lecturas aproximadas de la gráfica, no valores extraídos del log.

La separación entre entrenamiento y validación continúa siendo visible: el modelo sigue ajustándose al conjunto de entrenamiento, pero la validación no mejora en la misma proporción. Esto es compatible con cierta tendencia al sobreajuste. La gráfica representa alrededor de 23 épocas; sin el registro de consola no se puede precisar la época del mejor checkpoint ni confirmar el motivo exacto de finalización.

### 13.2. Error angular

![Curvas MAE del dataset propio con recuperación](resultados/dataset_propio_recuperacion/curva_mae.png)

El MAE angular global desciende al principio y termina visualmente alrededor de **0,285–0,29 rad/s**. El MAE angular en curvas desciende desde aproximadamente 0,67 hasta cerca de **0,52 rad/s**. La diferencia entre ambas curvas permanece marcada, por lo que los giros siguen siendo más difíciles que el comportamiento global.

### 13.3. Predicción real frente a predicción estimada

![Predicción real frente a predicción estimada del dataset propio con recuperación](resultados/dataset_propio_recuperacion/real_vs_predicho.png)

La salida lineal presenta una alineación visual clara con la diagonal ideal, aunque aparecen algunas predicciones alejadas. La salida angular muestra más dispersión, sobre todo en valores de mayor magnitud. La red reproduce mejor la tendencia de velocidad lineal que la angular.

### 13.4. Errores angulares más elevados

![Peores errores angulares del dataset propio con recuperación](resultados/dataset_propio_recuperacion/peores_errores.png)

La cuadrícula muestra 25 casos con mayor error angular. Permite revisar si los fallos corresponden a situaciones de pérdida de línea, recuperación, giros intensos o transiciones. Sin una marca que identifique cuáles son los 94 ejemplos nuevos, no es posible afirmar que los errores mostrados sean —o no sean— casos de recuperación.

---

## 14. Comparación de los tres experimentos

### 14.1. Comparación cualitativa de las curvas

| Criterio | Dataset proporcionado | Dataset propio base | Dataset propio + recuperación |
|---|---:|---:|---:|
| Muestras etiquetadas | 50.000 | 50.513 | 50.607 |
| Pérdida de entrenamiento final (aprox. visual) | 0,007 | 0,04 | 0,056 |
| Pérdida de validación final (aprox. visual) | 0,014 | 0,095 | 0,108–0,11 |
| MAE angular global final (aprox. visual) | 0,06 rad/s | 0,29–0,30 rad/s | 0,285–0,29 rad/s |
| MAE angular en curvas final (aprox. visual) | 0,057 rad/s | 0,51 rad/s | 0,52 rad/s |
| Dispersión en `w` real vs. predicho | Relativamente reducida | Más elevada | Más elevada |
| Separación entrenamiento-validación | Menos marcada | Marcada | Marcada |

Los valores de esta tabla son aproximaciones visuales leídas de las gráficas de validación. No deben confundirse con los resultados numéricos del test.

### 14.2. Interpretación

En las gráficas aportadas, el entrenamiento con el dataset proporcionado obtiene una pérdida de validación y un MAE angular inferiores a los de los dos datasets propios. Entre el dataset propio base y el ampliado con recuperación, el MAE angular global final parece muy parecido (aproximadamente 0,29 rad/s), y el MAE en curvas permanece alrededor de 0,51–0,52 rad/s. La pérdida de validación del experimento ampliado parece algo superior (aproximadamente 0,108–0,11 frente a 0,095). Estas son estimaciones visuales, no métricas numéricas exactas.

Sin embargo, esto **no demuestra por sí solo que el primer dataset sea intrínsecamente mejor**. Los tres experimentos presentan diferencias de rango, distribución y objetivo de conducción. En los datasets propios, el experto busca que el robot circule a mayor velocidad; por eso la red tiene que aprender a predecir valores de `v` más altos y un régimen de control diferente. Una pérdida o un MAE más elevados pueden reflejar, al menos en parte, la mayor amplitud y dificultad de las etiquetas, y no necesariamente un peor comportamiento físico del robot. Los dos conjuntos propios sí son más comparables entre sí porque el tercero añade 94 ejemplos al segundo. En particular:

- La velocidad lineal del dataset propio tiene un rango mucho más amplio porque el experto busca una conducción más rápida.
- La velocidad angular del dataset propio alcanza magnitudes superiores, por lo que también exige reproducir giros de mayor amplitud.
- El error absoluto se expresa en unidades originales y depende de la escala de las etiquetas.
- El MSE normalizado depende de la normalización calculada con el conjunto de entrenamiento.
- El balanceo usa umbrales fijos que pueden ser más adecuados para un rango de etiquetas que para el otro.

Por tanto, la conclusión más sólida es que **el modelo entrenado con el dataset proporcionado muestra un ajuste más favorable en las métricas y gráficas aportadas**, pero esto no equivale necesariamente a que sea el mejor modelo para el objetivo de conducción rápida. Los dos entrenamientos con datos propios intentan imitar a un experto que busca mayor velocidad y presentan más dificultad de ajuste/generalización en las métricas observadas, especialmente en la salida angular y en las curvas. Para decidir cuál ofrece el mejor comportamiento hay que probarlos en el mismo circuito y comparar, además del error, la velocidad media o máxima sostenible, la estabilidad y la frecuencia de pérdida de línea. La incorporación de 94 ejemplos de recuperación no produce una mejora clara en las métricas globales disponibles. Esto no demuestra que sean inútiles: podrían mejorar un subconjunto específico de recuperaciones sin cambiar mucho la métrica global, pero hace falta una evaluación separada para comprobarlo.

### 14.3. ¿Por qué puede ser más difícil el dataset propio?

Hay varias hipótesis que conviene comprobar:

1. **Objetivo de mayor velocidad:** el experto propio busca que el robot avance más rápido. La red debe imitar esa política, aprendiendo un intervalo de velocidades lineales más amplio; esto puede hacer que el problema de regresión sea más exigente, pero es una característica intencionada del dataset.
2. **Mayor amplitud angular:** los giros más intensos pueden ser más difíciles de estimar y pueden estar menos representados.
3. **Calidad y consistencia del experto:** si las órdenes del experto son variables o tienen oscilaciones, la red intentará reproducirlas.
4. **Distribución de las situaciones visuales:** puede haber más variedad de curvas, transiciones o condiciones de captura.
5. **Balanceo no adaptado:** los intervalos de estratificación definidos en el código pueden agrupar demasiadas muestras del dataset propio en los mismos estratos.
6. **Sobreajuste:** la diferencia entre la pérdida de entrenamiento y la de validación sugiere que el modelo aprende patrones del entrenamiento que no se trasladan igual de bien a validación.
7. **Peso limitado de los ejemplos nuevos:** 94 imágenes representan aproximadamente el 0,186 % del dataset propio ampliado. Su efecto en la métrica global puede ser pequeño, salvo que el muestreo ponderado les dé mayor probabilidad por pertenecer a estratos poco frecuentes.

Estas explicaciones son hipótesis técnicas compatibles con los resultados; para confirmarlas se necesitarían los CSV originales, los recuentos por estrato y los registros numéricos.

---

### 14.4. Evaluación específica de los 94 ejemplos de recuperación

El objetivo de los ejemplos añadidos es enseñar al robot a responder cuando deja de ver la línea. Una mejora en esa situación puede quedar diluida en una evaluación global dominada por decenas de miles de imágenes normales. Para evaluar correctamente la aportación de los 94 ejemplos se recomienda: (1) identificarlos en el CSV; (2) reservar episodios independientes de recuperación que no se utilicen para entrenar; (3) calcular MAE de `v` y `w` exclusivamente en esos episodios; y (4) comparar el porcentaje de recuperaciones exitosas y el tiempo que tarda el robot en volver a detectar la línea.

---

## 15. Limitaciones del análisis y de la comparación

Los archivos recibidos contienen seis gráficas por cada uno de los tres experimentos:

- `distribucion_etiquetas.png`
- `ejemplos.png`
- `curva_perdida.png`
- `curva_mae.png`
- `real_vs_predicho.png`
- `peores_errores.png`

No se han incluido los CSV de etiquetas, los logs de consola, los archivos de estadísticas de normalización ni las métricas numéricas finales. Tampoco se ha proporcionado un identificador por muestra que permita localizar exactamente los 94 ejemplos de recuperación dentro de la partición de prueba. Por ello:

- No se puede indicar el número exacto de muestras de cada dataset.
- No se pueden calcular medias, desviaciones típicas ni cuantiles exactos.
- No se pueden confirmar los valores exactos de MSE, MAE y R² del test.
- No se puede verificar que ambos experimentos se hayan ejecutado con exactamente la misma versión del código y la misma configuración.
- No se puede comprobar la independencia entre recorridos en las particiones aleatorias.

Las curvas permiten realizar una comparación visual y detectar tendencias, pero no sustituyen a una tabla de métricas exportada directamente desde el programa.

---

## 16. Propuestas de mejora

### 16.1. Adaptar el balanceo a cada dataset

Revisar los histogramas y los recuentos de estratos de cada conjunto. Definir intervalos de velocidad angular y lineal que representen adecuadamente sus rangos. Comprobar que los giros de gran magnitud no queden todos agrupados en un único estrato.

### 16.2. Aumentar la representación de las curvas

Recopilar más ejemplos de curvas cerradas y transiciones, o aplicar un muestreo ponderado mejor adaptado a la distribución real. Es importante que las muestras añadidas sean representativas y no simples duplicados de situaciones casi idénticas.

---

## 17. Exportación e integración mediante ONNX

El código exporta el modelo a ONNX para facilitar su utilización fuera del entorno de entrenamiento de PyTorch.

Se utiliza un wrapper que incorpora la normalización de la imagen y la desnormalización de las dos salidas. Por tanto, el modelo exportado recibe imágenes BGR con valores entre 0 y 255 y devuelve directamente las velocidades en sus unidades originales.

La exportación utiliza:

- Nombre de entrada: `input`.
- Nombre de salida: `output`.
- Forma de entrada: `(N, 3, 66, 200)`.
- Dos valores de salida: `v` y `w`.
- `opset_version = 13`.
- Eje de batch dinámico.

El código también intenta comparar las salidas de ONNX Runtime y PyTorch sobre algunas imágenes de prueba. Esta comprobación sirve para verificar que la exportación conserva aproximadamente el comportamiento del modelo original.

Es fundamental mantener el mismo preprocesamiento en el sistema de ejecución: orden BGR, recorte, resolución y escala de píxeles. La aplicación carga el modelo de recuperación exportado como `model_recuperacion.onnx`.

### 17.1. Bucle de control e inferencia

La aplicación robótica ejecuta un bucle continuo. En cada iteración obtiene la imagen frontal de la cámara, recorta la zona superior configurada durante el entrenamiento, redimensiona la imagen a `200 × 66` y la prepara como tensor BGR con forma `(1, 3, 66, 200)`. A continuación, llama a la sesión de ONNX Runtime para obtener las predicciones de velocidad lineal (`v`) y angular (`w`).

Las predicciones se limitan a los rangos configurados en la aplicación (`-10 ≤ v ≤ 40` y `-40 ≤ w ≤ 40`) y se envían a los actuadores mediante `HAL.setV(v)` y `HAL.setW(w)`. La iteración termina con `Frequency.tick()`, que mantiene el ritmo del bucle. Así, la red realiza el control de forma reactiva a partir de cada imagen; no se calcula un error visual explícito ni se aplica un PID a la salida neuronal.

---

## 18. Conclusiones

El entrenamiento End-to-End permite controlar el coche directamente a partir de las imágenes de cámara. En las pruebas prácticas repetidas, la versión entrenada con el dataset propio completa el circuito simple de evaluación en torno a **20 segundos** y alcanza una velocidad elevada, aunque presenta cierta oscilación durante el seguimiento. El dataset se recopiló exclusivamente en los otros circuitos, así que el circuito simple no estaba representado en las muestras de entrenamiento. El resultado indica que el modelo puede responder ante un circuito no incluido en los datos, manteniendo un tiempo parecido entre las pruebas realizadas.

La ampliación del dataset con ejemplos de recuperación no resuelve de forma fiable la pérdida de línea. El modelo tiende a seguir avanzando y solo en algunos casos realiza, como el experto, un giro hacia la izquierda para buscar la línea. La recuperación funciona mejor cuando la trayectoria ofrece una referencia previa o continuidad de movimiento: por ejemplo, en la curva grande al final del último circuito y en la curva doble que se muestra en el segundo vídeo de «Pruebas en circuitos». En esas situaciones el contexto visual de la línea y la inercia del movimiento parecen ayudar a orientar el giro. En otras pérdidas, el modelo no inicia la maniobra adecuada. Por tanto, los resultados prácticos coinciden con la falta de una mejora clara en las métricas globales: los ejemplos añadidos aportan una recuperación ocasional, pero todavía no un comportamiento consistente.

En conjunto, las pruebas muestran un compromiso entre rapidez y estabilidad. Para mejorar el modelo propio conviene reducir las oscilaciones sin perder velocidad, ampliar la variedad de circuitos y reforzar los datos de recuperación con más ejemplos representativos.

## 19. Pruebas de funcionamiento

Los siguientes vídeos muestran el comportamiento de los modelos y las pruebas realizadas en los circuitos. Se incluyen tanto el entrenamiento con el dataset proporcionado como el modelo entrenado con datos propios y las pruebas de recuperación.

**Modelo entrenado con el dataset proporcionado**

En este vídeo se muestra el comportamiento del modelo entrenado con el dataset original del ejercicio.

<video width="640" height="360" controls>
  <source src="video/dataset_original.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>

**Modelo entrenado con el dataset propio**

En las pruebas repetidas, la versión entrenada con datos propios completa el circuito simple de evaluación en torno a 20 segundos. El dataset se recopiló exclusivamente en los otros circuitos, por lo que este recorrido no aparece en los datos de entrenamiento. El coche va rápido, aunque se observa cierta oscilación durante el seguimiento.

<video width="640" height="360" controls>
  <source src="video/modelo_propio.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>

**Prueba de recuperación de la línea**

El modelo ampliado con ejemplos de recuperación tiende a continuar hacia delante cuando pierde la línea. Solo en algunos casos gira hacia la izquierda, como el experto, y consigue recuperarla. La maniobra se observa sobre todo cuando hay una referencia visual previa o continuidad de movimiento, como en la curva grande al final del último circuito y en la curva doble que aparece en el segundo vídeo de «Pruebas en circuitos». En otras situaciones la recuperación falla, por lo que el comportamiento todavía no es fiable.

<video width="640" height="360" controls>
  <source src="video/perdiad.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>

**Pruebas en circuitos**

En los siguientes vídeos se muestran pruebas adicionales del modelo. En el segundo vídeo se aprecia la recuperación en la curva doble; en el último vídeo, la recuperación funciona en la curva grande del tramo final.

<video width="640" height="360" controls>
  <source src="video/circuito2.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>

<video width="640" height="360" controls>
  <source src="video/circuito3.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>

<video width="640" height="360" controls>
  <source src="video/circuito4.mp4" type="video/mp4">
  Tu navegador no soporta el video.
</video>
