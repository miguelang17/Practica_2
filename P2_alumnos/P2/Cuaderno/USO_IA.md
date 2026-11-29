# Declaración de uso de IA — Práctica 2

**Grupo:** *4* · **Integrantes:** *Carlos Chapman Peña*, *Miguel Ángel Gordillo Masero*, *María Xiaolan Ríos Díaz*, *Pablo Sola Díaz*
**Fecha:** *29/11/2026*

---

## Para qué sirve este fichero

En esta asignatura el uso de IA generativa está **permitido, con declaración**, y este fichero es
esa declaración. Es un **entregable de la Práctica 2**: si falta o está vacío, resta puntos.

Rellenarlo con sinceridad no os cuesta nada. Lo que se evalúa es vuestra comprensión, y se os
preguntará por vuestro propio cuaderno.

## Qué hay que escribir

Para la Práctica 2, indicad:

* **la herramienta o el servicio**, con su nombre: «un LLM» no es una declaración;
* **el propósito**, por ejemplo ideas, explicaciones, depuración, sugerencias de código o
  revisión de redacción;
* **los ficheros o secciones afectados**, con precisión: «Ejercicio 4(b), el método `predict`
  de nuestro KNN», no «parte del código»;
* **cómo comprobasteis el resultado**. Esta es la parte que más importa: decid qué hicisteis
  para aseguraros de que era correcto.

**No hace falta adjuntar conversaciones completas ni registros de instrucciones.**

**Si no usasteis IA generativa, basta una frase que lo diga.** En ese caso, borrad la tabla y
escribid esa frase.

## Declaración

| Herramienta o servicio | Propósito | Ficheros o secciones afectados | Cómo se comprobó el resultado |
|---|---|---|---|
| ChatGPT | Explicación del funcionamiento de clone() de scikit-learn y asesoramiento para implementar la comparación experimental entre KNNRegresionLocal y KNeighborsRegressor mediante validación cruzada agrupada (GroupKFold). Se explicó cómo crear copias independientes de los estimadores en cada partición, conservando sus hiperparámetros y evitando arrastrar el estado aprendido en entrenamientos anteriores. | Ejercicio 5(a): código de comparación entre KNNRegresionLocal y KNeighborsRegressor, ajuste de StandardScaler en cada partición y elaboración de la tabla comparacion_regresion. | Comprobamos que ambos modelos se entrenaban de forma independiente en cada partición, utilizaban las mismas cinco particiones y que el escalado se ajustaba exclusivamente con los datos de entrenamiento. Finalmente, comparamos su rendimiento mediante el MAE medio y su desviación típica. |
| ChatGPT | Ayuda para elaborar un código que permitiera identificar qué característica selecciona OneR en cada partición de la validación cruzada y comprobar si la selección cambia al modificar el número de intervalos (`n_bins`). |Ejercicio 2(b) (latencias): código de evaluación con `GroupKFold` y tabla resumen de las características seleccionadas para cada valor de `n_bins`. | Ejecutamos el código para los distintos valores de `n_bins` y comprobamos que la tabla mostraba correctamente la característica seleccionada en cada una de las cinco particiones. |
| Gemini | Asesoramiento para comprobar si existía solapamiento de configuraciones entre los conjuntos de entrenamiento y validación en los dos esquemas de partición, `GroupKFold` y `KFold`. | Ejercicio 1(b) (latencias): código de validación cruzada y comprobación del solapamiento de configuraciones mediante `grupos_latencia`. | Calculamos el número de configuraciones compartidas entre entrenamiento y validación en cada partición. Comprobamos que `GroupKFold` no presentaba solapamientos, mientras que `KFold` sí podía incluir configuraciones repetidas en ambos conjuntos. |
| Claude | Sugerencia de trabajar en escala logarítmica en el KNN de regresión local: ajustar la recta sobre log10(latencia) y deshacer con 10^ẑ, para que las predicciones sean positivas y coherentes con la métrica MAE_log. | Ejercicio 5(a): texto con z_c = log10(ỹ_c) y ŷ = 10^ẑ. Celda final: definición de `modelo_final_latencia`. | Validamos el modelo final con la latencia en nanosegundos y `log_objetivo=True`, en las cinco particiones de `GroupKFold` y con la métrica oficial `mae_log`: MAE_log = 0.1120 (desviación 0.0074). Es idéntico al obtenido entrenando sobre log10 con `log_objetivo=False` (diferencia máxima entre las predicciones de ambas formas: 0.0), que es la validación de la curva de K con K=30. Comprobamos con un `assert` que todas las predicciones son positivas, y que `comprobar_estimador` sigue dando "TODO CORRECTO" tras añadir el parámetro `log_objetivo`. |
| ChatGPT | Asesoramiento sobre la construcción de la matriz de diseño de la regresión lineal local mediante `np.column_stack`, incorporando una columna de unos para estimar el término independiente. | Ejercicio 5(a): método `predict` de la clase `KNNRegresionLocal`, construcción de la matriz `A`. | Comprobamos las dimensiones de la matriz construida y verificamos que permitía ajustar correctamente la regresión con los vecinos seleccionados. |
| ChatGPT | Explicación del uso de `np.linalg.lstsq` para obtener los coeficientes de la regresión lineal mediante mínimos cuadrados ordinarios, sin recurrir a un estimador de regresión de scikit-learn. | Ejercicio 5(a): método `predict` de la clase `KNNRegresionLocal`, cálculo de los coeficientes. | Comprobamos que las predicciones se ejecutaban correctamente y evaluamos el error mediante validación cruzada agrupada (`GroupKFold`), comparándolo con el KNN convencional. |
| ChatGPT | Asesoramiento sobre el tratamiento de las cinco ejecuciones de cada configuración, agrupándolas mediante la mediana para evitar que las repeticiones se considerasen configuraciones independientes. | Ejercicio 5(a): método `fit` de la clase `KNNRegresionLocal` y explicación del diseño del modelo. | Comprobamos que el estimador agrupaba las observaciones en 1000 configuraciones y que las medianas calculadas coincidían con las obtenidas directamente a partir de los datos. |
| ChatGPT | Asesoramiento sobre la transformación logarítmica de la variable objetivo y la recuperación de las predicciones a la escala original mediante una potencia de diez. | Ejercicio 5(a): parámetro `log_objetivo` de la clase `KNNRegresionLocal`. | Evaluamos el modelo con la métrica MAE_log y comprobamos que las predicciones devueltas estaban expresadas en nanosegundos y eran positivas. |
| Gemini | Ayuda para ajustar hiperparámetros y mejorar nuestra variante de KNN regresor. | Ejercicio 5 completo | Ejecutamos `comprobar_estimador` y verificamos que seguía cumpliendo todos los requisitos. Además, comprobamos que tanto el MAE_log medio como su desviación típica mejoraban nuestros resultados. |
| Claude (Anthropic), chat | Investigación de variantes de KNN viables para el problema de ciberseguridad con clases desbalanceadas (corrección del voto por frecuencia de clase, pesos por característica, representante por clase, distancia para nominales) y mapas de ideas para los Ejercicios 3 y 4, con referencias como Wettschereck, Aha y Mohri (1997). | Ejercicio 4(a): opciones consideradas. Ejercicio 4(c): ampliación con pesos por información mutua. | Contrastamos las ideas con el temario y con las referencias citadas. La elección de la variante la decidimos nosotros a partir del 3c, y su efecto lo medimos con nuestro protocolo de validación (5×3 estratificado, F1 macro). |
| Claude (Anthropic), chat | Propuesta y mejora de código: rejilla de `n_bins` de OneR y su tabla (2b); celdas de comparación de preprocesamientos, curva de K y `weights` y análisis por clase (3a–3c de ciber); clases `KNNFrecuenciaClase` y `KNNFrecuenciaPesos` (`fit`, votación corregida por π_c^α y pesos por información mutua); celdas de verificación, validación de α y β, diagnóstico por clase (`evaluar_por_clase`), comprobación conjunta y selección del 4d. | Ejercicios 2(b), 3(a)–3(c) de ciberseguridad, 4(b), 4(c) y 4(d); modelo de ciberseguridad de la celda final. | `comprobar_estimador` devuelve "TODO CORRECTO" en las dos clases. Con α = 0 (y β = 0) las predicciones son idénticas a las de `KNeighborsClassifier` en las 15 particiones. Todo el preprocesamiento va dentro del `Pipeline`. Ejecutamos el cuaderno completo y revisamos que cada tabla y elección coincidía con lo esperado. |
| Claude (Anthropic), chat | Ayuda con el código de las gráficas para que fueran correctas y legibles: curvas de validación con barras de error (dispersión entre las 15 particiones) y matrices de confusión, en recuentos y normalizadas por filas. | Gráficas de los Ejercicios 2(b), 3(b) y 4(c) y matrices de confusión del 3(c) de ciberseguridad. | Comprobamos que los puntos y las barras de las gráficas coincidían con las tablas de sus celdas, y que en la matriz normalizada cada fila suma 1 y su diagonal coincide con la exhaustividad de la tabla por clases. |
| Claude (Anthropic), chat | Revisión y mejora de la redacción y la estructura de los Markdown: justificaciones, corrección de la explicación de la CCR como media de exhaustividades ponderada por π_c, ejemplo numérico de α. | Markdown de los Ejercicios 2(b), 2(c), 3(a)–3(c) de ciberseguridad y 4(a)–4(d). | Cada cifra de los Markdown la comprobamos con la salida de su celda; las fórmulas, con el temario. Reescribimos con nuestras palabras lo que no se ajustaba a lo que queríamos explicar. |
| Claude Code (Anthropic) | Tras cambiar la semilla a 42 y reejecutar, actualizar las cifras y frases de los Markdown que habían quedado desfasadas y corregir erratas. | Markdown de los Ejercicios 1(b), 2(b), 2(c), 4(c) y 4(d) de ciberseguridad. | Comprobamos con un diff que solo cambiaban celdas Markdown (código y salidas idénticos) y verificamos cada cifra cambiada con la salida de su celda. |
| ChatGPT | Contraste puntual de explicaciones conceptuales recibidas de otra IA, para aclarar ideas. | Ejercicios 2 a 4 de ciberseguridad (comprensión, no texto ni código). | Contrastamos las explicaciones con el temario. |
| ChatGPT | Ayuda para pasar a limpio y mejorar la redacción de algunas de las conclusiones del trabajo, dando claridad, coherencia y precisión a las ideas expresadas, sin modificar el contenido ni las conclusiones obtenidas por el grupo. | Conclusiones de los cinco apartados del trabajo (Ejercicios 1, 2, 3, 4 y 5). | Revisamos el texto propuesto y comprobamos que reflejaba fielmente nuestros resultados, interpretaciones y conclusiones, realizando los ajustes necesarios para mantener nuestra propia redacción y criterio. |

## Lo que sigue siendo vuestro

El grupo es **plenamente responsable** de que todo lo entregado sea correcto: cada resultado,
el código, la interpretación, las referencias y la reproducibilidad del cuaderno. También de
**entender todo lo que entrega**.

Hay dos límites que no se negocian:

* **No se permite ninguna ayuda de IA generativa durante las preguntas individuales.**
* Si vuestra propia explicación de vuestro trabajo contradice esta declaración, el asunto es de
  **integridad académica**, no de calificación.

Las normas de integridad académica de la universidad se siguen aplicando en su totalidad.
