# ==============================
# Paso 1: Cargar la base de datos
# ==============================
BioModelo <- read.csv("base_datos_modelos.csv")

# ==============================
# Paso 2: Ajustar el modelo completo
# ==============================
modelo_completo <- lm(desarrollo_planta ~ temperatura + humedad + ph_suelo + suelo, data = BioModelo)
summary(modelo_completo)

# ==============================
# Paso 3: Selección del mejor modelo usando `step()`
# ==============================
mejor_modelo <- step(modelo_completo, direction = "both")
summary(mejor_modelo)

# ==============================
# Paso 4: Comparar valores de AIC (Opcional)
# ==============================
AIC(modelo_completo)   # AIC del modelo completo
AIC(mejor_modelo)      # AIC del mejor modelo

# ==============================
# Paso 5: Diagnóstico del Modelo (Opcional pero Recomendado)
# ==============================
par(mfrow = c(2, 2))  # Panel de 4 gráficos
plot(mejor_modelo)

# ==============================
# Paso 6: Interpretar el Mejor Modelo
# ==============================
# Verifica los coeficientes del modelo optimizado
coef(mejor_modelo)

# Verifica el R² ajustado para evaluar la calidad del ajuste
summary(mejor_modelo)$adj.r.squared

# ==============================
# Paso 7: Predicciones (Opcional)
# ==============================
# Generar predicciones con el mejor modelo
BioModelo$predicciones <- predict(mejor_modelo, newdata = BioModelo)

# Visualizar los resultados
head(BioModelo[, c("desarrollo_planta", "predicciones")])
