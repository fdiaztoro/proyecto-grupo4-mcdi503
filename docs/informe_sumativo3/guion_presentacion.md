# Guion de la presentación final · Sumativa 3

**Duración objetivo:** ~20 minutos · **Rúbrica:** 12 pts (el segundo criterio más pesado de la entrega)

El criterio pide una *síntesis integradora del proyecto completo*, no un repaso de todas las entregas. Las fases 1 a 3 se recuperan brevemente; el peso va en la Fase 4. La distribución sugerida refleja eso.

| # | Bloque | Minutos | Quién |
|---|---|---|---|
| 1 | Problema y contexto | 2 | Felipe |
| 2 | Dataset y recorrido | 2 | Felipe |
| 3 | Hallazgos exploratorios previos | 3 | Guillermo |
| 4 | Transformaciones y variables derivadas | 5 | Ninoska |
| 5 | Selección preliminar | 4 | Pablo |
| 6 | Valor analítico del cierre | 2 | Pablo |
| 7 | Limitaciones y cierre | 2 | Guillermo |

---

## 1 · Problema y contexto (2 min)

**Qué decir.** El hundimiento del Titanic dejó registros individuales de 891 pasajeros. La pregunta del proyecto es qué características se asocian con haber sobrevivido. El valor no es histórico: es un caso donde se puede recorrer el ciclo completo de preparación de datos sobre un problema con faltantes no aleatorios, redundancia y valores extremos.

**Cifra ancla:** sobrevivieron 342 de 891, el **38,4 %**. Es la línea base contra la que se lee todo.

## 2 · Dataset y recorrido (2 min)

**Qué decir.** Mismo dataset en las cuatro fases, `titanic` de `seaborn-data`. Fase 1: EDA inicial reproducible. Fase 2 y 3: diagnóstico de calidad, limpieza, integración validada y análisis univariado y bivariado. Fase 4: el pipeline que cierra.

**Idea que conecta:** en ninguna fase se eliminó una fila ni se imputó un faltante en la base original. Los problemas viajan **marcados**, no corregidos a la fuerza. Eso es lo que permitió que la Fase 4 decidiera con la información completa a la vista.

## 3 · Hallazgos exploratorios previos (3 min)

Solo los cuatro que motivan decisiones de la Fase 4. Cada uno se enuncia con su número.

1. **El sexo separa más que nada:** 74,2 % de las mujeres contra 18,9 % de los hombres, con intervalos que no se superponen.
2. **La clase afecta desigual según el sexo:** de primera a tercera, la tasa cae 46,8 puntos entre mujeres y 23,4 entre hombres. → motiva `sex_pclass`.
3. **La edad separa en las colas, no en el centro:** las medianas coinciden en 28 años, pero el 58,0 % de los 69 niños de 0 a 12 sobrevive contra el 22,7 % de los 22 mayores de 61. → motiva `age_group`.
4. **La tarifa es muy asimétrica:** media 32,20 contra mediana 14,45. → motiva `log1p`.

**Frase de transición:** "Cada una de estas cuatro observaciones se convierte en una decisión concreta del pipeline. Ninguna transformación se aplicó por costumbre."

## 4 · Transformaciones y variables derivadas (5 min) — bloque principal

**Idea central:** separar lo que **no aprende** de los datos de lo que **sí aprende**.

- Sin estado (`log1p`, marcadores): fórmula fija por fila, se puede aplicar antes de particionar.
- Con estado (imputación, escalado, codificación): aprenden parámetros, solo se ajustan con entrenamiento.

**Mostrar en pantalla:** los dos histogramas de `fare` antes y después. Asimetría **4,79 → 0,39**.

**El momento que vale la pena detenerse (≈1 min).** La mediana de edad aprendida solo con entrenamiento es **28,50**; con el dataset completo habría sido **28,00**. Medio año de diferencia. El punto no es la magnitud sino el principio: si se imputa con 28,00, los registros de prueba participan del cálculo del valor con que luego se los rellena.

**Cómo mostrar el control del ajuste.** Mostrar el código que ajusta el preprocesador con entrenamiento y lo reutiliza para transformar prueba. El notebook comprueba las medianas, medias y varianzas respecto de las calculadas en entrenamiento. Las medias de prueba, **−0,036 y 0,058**, describen el resultado de aplicar esos parámetros.

**Variables derivadas (≈2 min).** Mencionar las seis, detenerse en una:

> La mediana de la tarifa sube de 8,33 entre quienes viajan solos a 26,00 en grupos de dos y 69,55 en el grupo de once. Esto motiva explorar la tarifa dividida por el tamaño familiar. La hipótesis de que varios pasajeros compartían el mismo billete queda por verificar.

**Límites de las derivadas.** La tarifa por tamaño familiar queda en *revisar* porque la fuente no documenta la unidad de la tarifa. `family_size` conserva el total del grupo familiar y pierde la distinción entre tipos de parentesco. Se priorizó el total por su simplicidad e interpretabilidad.

## 5 · Selección preliminar (4 min)

**Cuatro criterios**, ninguno como único: relevancia, redundancia, interpretabilidad, viabilidad y fuga.

**Resultado:** 9 conservar · 5 revisar · 10 descartar.

**El momento más fuerte de la presentación (≈2 min).** Mostrar la tabla de los tres modelos:

| Configuración | Exactitud | AUC |
|---|---|---|
| A · base | 0,802 ± 0,023 | 0,859 ± 0,015 |
| B · enriquecido | 0,803 ± 0,026 | 0,866 ± 0,023 |
| **C · control con fuga** | **1,000 ± 0,000** | **1,000 ± 0,000** |

**Cómo contarlo.** No presentar C como un logro: presentarlo como una advertencia. Un modelo perfecto no es buena noticia — es la señal de que una variable contiene la respuesta. `alive` no predice la supervivencia, la reproduce. Su nombre no delata nada, y por eso es fácil que pase inadvertida.

**Y la honestidad sobre B:** la mejora del enriquecido es de siete milésimas de AUC, mientras la desviación entre particiones es de 0,015 a 0,023. **La mejora es del mismo orden que el ruido.** Lo que justifica conservar las derivadas es la interpretabilidad, no la métrica. Decirlo explícitamente. Lo mismo pasa al agregar de a una las cinco variables en *revisar*: ninguna supera el ruido (la que más aporta, `sex_pclass`, suma 0,007 ± 0,009).

**Dato de método que conviene mencionar:** toda la comparación usa solo el conjunto de entrenamiento; el de prueba no participó en ninguna decisión.

## 6 · Valor analítico del cierre (2 min)

**Tabla de antes y después:** 869 celdas faltantes → 0 en la matriz final (sin imputar en la base); asimetría 4,79 → 0,39; 6 columnas redundantes → 0; fuga presente → eliminada con evidencia; sin registro → 38 decisiones trazadas.

**Frase de cierre del bloque:** "El resultado no es un modelo, es una representación defendible: cada variable tiene una razón documentada para estar, y las que no la tenían se retiraron con evidencia."

## 7 · Limitaciones y cierre (2 min)

- 891 observaciones: diferencias de 0,01 no se distinguen del ruido.
- Faltan nombre, billete y camarote: no se pueden agrupar pasajeros por billete compartido ni por familia.
- Las técnicas de texto libre y alta cardinalidad no aplican, y se documenta por qué: la columna de mayor cardinalidad es `deck`, con 7 niveles.
- El conjunto de prueba sigue sin evaluar, a propósito.
- **Ninguna asociación es causal:** el dataset no recoge el proceso de evacuación.

**Proyección:** evaluar el conjunto reservado, resolver las cinco variables en *revisar*, y comparar modelos con ajuste de hiperparámetros ahora que la representación de entrada está estabilizada.

**Cierre:** "La diferencia entre un pipeline cuidado y uno descuidado no se ve en la métrica. El descuidado se ve mejor. Se ve en el procedimiento."

---

## Notas de producción

- **Correspondencia con los otros productos.** Los bloques 4, 5 y 6 corresponden a los identificadores `D01`–`D08`, `D15`–`D38` y a la bitácora completa. Mencionar esos códigos en pantalla conecta los tres entregables, que es lo que pide el criterio.
- **Qué mostrar en pantalla:** los dos histogramas de `fare`, el gráfico de tasas por variable derivada, la tabla de los tres modelos y la tabla de antes y después. Son cuatro apoyos visuales, suficientes para 20 minutos.
- **Qué no hacer:** repetir el análisis exploratorio completo. El bloque 3 son tres minutos, no diez.
