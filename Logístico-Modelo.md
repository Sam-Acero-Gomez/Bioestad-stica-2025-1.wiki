#NO [datosTitan.xlsx](https://github.com/user-attachments/files/19347827/datosTitan.xlsx)
[datosTitan.xlsx](https://github.com/user-attachments/files/19350056/datosTitan.xlsx)

## código
head(datosTitan)

# ==============================
# 2. Limpieza y Preparación de Datos
# ==============================

# Creación de variables dummy para 'Sexo' y 'Clase'
datosTitan$Sexo <- ifelse(datosTitan$Sexo == "F", 1, 0)  # Female = 1, Male = 0

# Variables dummies para 'Clase'
Clase_dummy <- model.matrix(~factor(datosTitan$Clase))
datosTitan <- data.frame(datosTitan, Clase_dummy[, 2:3])  # Se agregan las columnas de dummy

datosTitan$Clase <- NULL  # Se elimina la columna original de clase
datosTitan
# ==============================
# 3. Modelo Logístico Binomial
# ==============================

# Creación del modelo logístico binomial
modelo_logistico<-glm(datosTitan$Sobrevivio~datosTitan$Edad+datosTitan$Sexo+datosTitan$Hermanos+datosTitan$factor.datosTitan.Clase.2+datosTitan$factor.datosTitan.Clase.3)
#modelo_logistico <- glm(Sobrevivio ~ Edad + Sexo + Hermanos + `factor(datos$Clase)2` + `factor(datos$Clase)3`,
 #                       family = binomial, data = datos)

# Resumen del modelo
summary(modelo_logistico)

# ==============================
# 4. Interpretación del Modelo
# ==============================

# Cálculo de Odds Ratio
exp(coef(modelo_logistico))

# ==============================
# 5. Predicción y Resultados
# ==============================

# Generar predicciones
datosTitan$Predicciones <- predict(modelo_logistico, type = "response")

datosTitan$Clasificacion <- ifelse(datos$Predicciones > 0.5, 1, 0)  # Umbral del 50%

# ==============================
# 6. Matriz de Confusión y Métricas de Desempeño
# ==============================

# Tabla de comparación
tabla_confusion <- table(Real = datosTitan$Sobrevivio, Predicho = datosTitan$Clasificacion)
print(tabla_confusion)

# Cálculo de precisión, sensibilidad y especificidad
precision <- sum(diag(tabla_confusion)) / sum(tabla_confusion)
sensibilidad <- tabla_confusion[2, 2] / sum(tabla_confusion[2, ])
especificidad <- tabla_confusion[1, 1] / sum(tabla_confusion[1, ])

cat("Precisión: ", precision, "\n")
cat("Sensibilidad: ", sensibilidad, "\n")
cat("Especificidad: ", especificidad, "\n")

# ==============================
# 7. Gráficas de Resultados
# ==============================

# Curva sigmoide para visualización del modelo
sigmoide <- function(x) { 1 / (1 + exp(-x)) }

# Gráfico 1: Curva Sigmoide
x <- seq(-5, 5, 0.1)
plot(x, sigmoide(x), type = "l", col = "blue", lwd = 2, main = "Curva Sigmoide")

# Gráfico 2: Predicciones reales vs esperadas
plot(datosTitan$Predicciones, sigmoide(datosTitan$Predicciones), col = ifelse(datosTitan$Sobrevivio == 1, "green", "red"),
     main = "Predicciones del Modelo Logístico", xlab = "Predicción", ylab = "Probabilidad")

##interpretación de la salida
Este resultado corresponde a un modelo logístico binomial que intenta predecir la probabilidad de que una persona haya sobrevivido (Sobrevivio) en función de cinco variables predictoras: Edad, Sexo, Número de Hermanos, y dos clases socioeconómicas (Clase 2 y Clase 3).

⸻

1. Tabla de Coeficientes (Coefficients)

| Variable                          | Estimate | Std. Error | t value | Pr(>|t|) |
|:———————————–|:———–|:———––|:———–|:————|
| (Intercept)                    | 0.4709      | 0.3127         | 1.506        | 0.139        |
| Edad                           | -0.0035     | 0.0049         | -0.727        | 0.471        |
| Sexo                           | -0.0356     | 0.1587         | -0.224        | 0.824        |
| Hermanos                       | 0.0379      | 0.0683         | 0.556         | 0.581        |
| Clase 2 (dummy)                | 0.0169      | 0.2051         | 0.083         | 0.935        |
| Clase 3 (dummy)                | 0.2463      | 0.2156         | 1.143         | 0.259        |

⸻

Interpretación de los Coeficientes (Estimate)
	•	Intercepto ((Intercept)):
	•	Valor: 0.4709
	•	Representa el valor estimado del logaritmo de las probabilidades (log-odds) cuando todas las variables predictoras son cero.
	•	En términos de probabilidad, al aplicar la función sigmoide, este valor se traduce en una probabilidad inicial de sobrevivir del 61.6% aproximadamente (exp(0.4709) / (1 + exp(0.4709))).

⸻

Interpretación Individual de las Variables
	•	Edad:
	•	Coeficiente negativo (-0.0035) indica que el aumento en la edad está ligeramente asociado con una disminución en la probabilidad de sobrevivir, pero el efecto es muy pequeño y no significativo (p = 0.471).
	•	No significativa → No se puede concluir que la edad tenga un impacto claro en la probabilidad de sobrevivir.
	•	Sexo:
	•	Coeficiente negativo (-0.0356) sugiere que ser hombre (en este caso, Sexo = 0) podría estar ligeramente asociado con una menor probabilidad de sobrevivir, pero el efecto es mínimo y no significativo (p = 0.824).
	•	Número de Hermanos:
	•	Coeficiente positivo (0.0379) indica que tener más hermanos está relacionado con un leve aumento en la probabilidad de sobrevivir. Sin embargo, este efecto no es estadísticamente significativo (p = 0.581).
	•	Clase 2 y Clase 3:
	•	Ambas clases tienen coeficientes positivos, lo que indica que pertenecer a estas clases podría estar asociado con una mayor probabilidad de sobrevivir en comparación con la clase de referencia (Clase 1), pero nuevamente no significativo (p = 0.935 y p = 0.259).

⸻

¿Qué concluyo de estos resultados?

✅ Ninguna variable es significativa (p > 0.05 en todas ellas).
✅ El modelo sugiere que las variables incluidas no explican bien las diferencias en la probabilidad de sobrevivir.

⸻

2. Desviancia y AIC
	•	Null deviance (12.42): Es la desviancia del modelo sin predictores (modelo base).
	•	Residual deviance (11.54): Es la desviancia del modelo con predictores.
➡️ La pequeña reducción de la desviancia indica que el modelo apenas mejora respecto al modelo nulo.
	•	AIC (82.57): Este valor es una métrica que evalúa la calidad del modelo. Un valor bajo es mejor, pero en este caso sigue siendo relativamente alto, lo que indica que el modelo podría mejorar.

⸻

3. Cálculo de Odds Ratio (exp(coef(modelo_logistico)))