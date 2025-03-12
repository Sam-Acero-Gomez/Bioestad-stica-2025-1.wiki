A continuación te explico los principales elementos que generan estos modelos, destacando cómo interpretarlos de forma clara y aplicable a tu contexto biológico.

⸻

1. Modelo Lineal Múltiple

El resumen de un modelo lineal múltiple (summary(modelo_multiple)) generará varios elementos clave:

Elementos Clave del Output
	•	Estimate (Estimación del coeficiente): Indica el efecto que tiene cada variable independiente en la variable dependiente.
	•	Ejemplo: Un coeficiente de 0.5 para la variable temperatura significa que por cada unidad adicional de temperatura, el valor esperado de desarrollo_planta aumentará en 0.5 unidades, asumiendo que las demás variables se mantienen constantes.
	•	Std. Error (Error estándar): Mide la precisión del estimado del coeficiente. Valores más pequeños indican mayor precisión.
	•	t value (Valor t): Es el estadístico de prueba que evalúa si el coeficiente es significativamente diferente de cero. Se calcula como:

t = \frac{Estimate}{Std. Error}
	•	Pr(>|t|) (Valor p): Es el valor que indica si el coeficiente es estadísticamente significativo.
	•	Si el valor p es menor a 0.05, el efecto de esa variable se considera significativo.
	•	Residual standard error (Error estándar residual): Indica cuánto se desvían los valores observados de los valores predichos por el modelo. Un valor más bajo indica mejor ajuste.
	•	R-squared (R²): Es la proporción de la variabilidad en la variable dependiente que es explicada por el modelo.
	•	Valores cercanos a 1 indican un buen ajuste; valores cercanos a 0 indican que el modelo no explica bien la variabilidad de los datos.

⸻

2. Modelo Logístico Binomial

En un modelo logístico binomial (summary(modelo_logistico)) el output también incluye coeficientes e información estadística similar, pero hay una diferencia clave:

Coeficientes en un Modelo Logístico Binomial
	•	Estimate (Estimación del coeficiente): Indica el efecto de cada variable sobre el logaritmo de las probabilidades (log-odds).
	•	Ejemplo: Un coeficiente positivo indica que un aumento en esa variable incrementa la probabilidad de que el evento ocurra (presencia de la especie).
	•	Un coeficiente negativo indica que un aumento en esa variable disminuye la probabilidad del evento.

Interpretación con Odds Ratio (Razón de Momios)

Dado que interpretar los coeficientes directamente puede ser difícil, se transforman usando la función exp() para obtener los odds ratio: