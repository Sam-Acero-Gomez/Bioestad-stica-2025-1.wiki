### ## # Básicos Bayesianos 

# Instalar librerías (solo la primera vez)
install.packages(c("bayesplot", "rstanarm", "BayesFactor", "brms", "ggplot2"))

# Cargar librerías
library(bayesplot)
library(rstanarm)
library(BayesFactor)
library(brms)
library(ggplot2)
library(stats)
set.seed(123)

# Datos simulados con 2 grupos (para t-test y ANOVA)
grupo <- rep(c("Control", "Tratamiento"), each=30)
medicion <- c(rnorm(30, mean=50, sd=5), rnorm(30, mean=55, sd=5))

# Datos para regresión
x1 <- rnorm(60, mean=10, sd=3)
x2 <- rnorm(60, mean=5, sd=2)
y <- 2 + 1.5*x1 - 2*x2 + rnorm(60, 0, 2)

datos <- data.frame(grupo, medicion, x1, x2, y)
head(datos)

# Resumen estadístico básico
summary(datos)

# Boxplot básico por grupo
ggplot(datos, aes(x=grupo, y=medicion, fill=grupo)) +
  geom_boxplot() +
  theme_minimal()

# t-test bayesiano usando BayesFactor
resultado_ttest <- ttestBF(formula = medicion ~ grupo, data = datos)
resultado_ttest
#Bayes Factor (BF) indica cuánto más probable es la hipótesis alternativa 
#frente a la nula.

# ANOVA bayesiano sencillo (igual función BayesFactor)
#anovaBF


# Regresión múltiple con rstanarm
modelo_reg <- stan_glm(y ~ x1 + x2, data=datos, family=gaussian())

summary(modelo_reg)

# Correlación bayesiana entre x1 y x2
resultado_corr <- correlationBF(datos$x1, datos$x2)
resultado_corr

mcmc_areas(as.matrix(modelo_reg), prob=0.95) +
  ggtitle("Intervalos creíbles al 95% para la regresión bayesiana")
######
## ### # PESO GANACIA 
[PesoGanacia.csv](https://github.com/user-attachments/files/19981306/PesoGanacia.csv)

PesoGanacia
# ==========================================
# Análisis Bayesiano: PesoGanacia.csv
# ==========================================

# 1. Cargar librerías necesarias
library(BayesFactor)
library(ggplot2)

# 2. Cargar datos
# Asegúrate de tener el archivo en tu directorio de trabajo
datos <- PesoGanacia

# 3. Extraer variables
peso_antes <- datos$Weight.Before
peso_despues <- datos$Weight.After

# 4. Realizar t-test bayesiano pareado
resultado <- ttestBF(x = peso_antes, y = peso_despues, paired = TRUE)
print("Resultado del t-test bayesiano:")
print(resultado)

# Interpretación del Bayes Factor
BF <- as.numeric(resultado)
interpretacion <- if (BF < 1) {
  "Evidencia a favor de la hipótesis nula (sin cambio real)."
} else if (BF < 3) {
  "Evidencia anecdótica a favor de un cambio real."
} else if (BF < 10) {
  "Evidencia moderada a favor de un cambio real."
} else if (BF < 30) {
  "Evidencia fuerte a favor de un cambio real."
} else {
  "Evidencia extrema a favor de un cambio real."
}
cat("Interpretación del BF:", interpretacion, "\n\n")

# 5. Boxplot comparativo
# Reorganizar datos en formato largo
datos_largos <- data.frame(
  sujeto = rep(1:nrow(datos), times = 2),
  tiempo = rep(c("Antes", "Después"), each = nrow(datos)),
  peso = c(peso_antes, peso_despues)
)

ggplot(datos_largos, aes(x = tiempo, y = peso, fill = tiempo)) +
  geom_boxplot() +
  labs(title = "Boxplot del peso antes y después",
       y = "Peso (kg)", x = "") +
  theme_minimal()

# 6. Posterior vs Prior del tamaño del efecto (delta)
posterior_muestras <- posterior(resultado, iterations = 10000)
df <- as.data.frame(posterior_muestras)

# Verificación de datos
if (any(is.na(df$delta)) || any(!is.finite(df$delta))) {
  stop("La columna 'delta' contiene valores inválidos.")
}

# Crear prior Cauchy
x_vals <- seq(min(df$delta) - 1, max(df$delta) + 1, length.out = 1000)
prior_vals <- dcauchy(x_vals, scale = 0.707)
prior_df <- data.frame(delta = x_vals, densidad = prior_vals)

# Gráfico
ggplot(df, aes(x = delta)) +
  geom_density(fill = "gray80", color = "black", alpha = 0.6, size = 1.2) +
  geom_line(data = prior_df, aes(x = delta, y = densidad), 
            linetype = "dashed", color = "red", size = 1.1) +
  labs(title = "Posterior vs Prior del Tamaño del Efecto (\u03b4)",
       x = "Tamaño del efecto \u03b4",
       y = "Densidad") +
  theme_minimal()
######
# =============================================
# ## ### # ANÁLISIS DE REGRESIÓN: ESTUDIO, TIKTOK Y GLUCOSA
# =============================================

# 1. Cargar librerías
library(ggplot2)
library(rstanarm)
library(bayesplot)

# 2. Crear la base de datos directamente
Estudio <- c(6,5,6,8,5,5,9,6,3,5,5,6,5,6,6,2,6,6,3,6,4,2,2,7,4,3,3,6,4,5)
TikTok <- c(2,5,3,2,4,3,2,4,4,4,3,2,2,3,2,3,4,2,2,2,5,2,4,2,3,4,3,4,3,3)
Glucosa <- c(6,4,6,6,8,7,6,6,6,6,4,4,5,5,5,6,5,5,7,4,4,6,6,6,5,5,6,7,4,6)
Nota <- c(10,4,7,13,4,7,15,8,2,4,6,9,8,8,9,2,5,11,5,11,4,3,0,12,6,4,4,8,5,5)

datos <- data.frame(Estudio, TikTok, Glucosa, Nota)

# 3. Análisis descriptivo
summary(datos)

# 4. Regresión lineal múltiple (frecuentista)
modelo_lm <- lm(Nota ~ Estudio + TikTok + Glucosa, data = datos)
summary(modelo_lm)

# 5. Regresión lineal múltiple (bayesiana)
modelo_bayes <- stan_glm(Nota ~ Estudio + TikTok + Glucosa, 
                         data = datos, 
                         family = gaussian(), 
                         prior = normal(0, 5), 
                         prior_intercept = normal(0, 5), 
                         seed = 123)

# 6. Resumen del modelo bayesiano
summary(modelo_bayes)

# 7. Gráfico de intervalos creíbles
mcmc_areas(as.matrix(modelo_bayes), prob = 0.95) +
  ggtitle("Intervalos creíbles al 95% para los coeficientes")


