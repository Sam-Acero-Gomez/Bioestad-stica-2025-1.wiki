---
"El Gran Cómic del PCA: Aventuras en el Mundo de los Datos"
author: "Profesor Alejandro Sánchez and CHAPY OPENAI"
date: "2025-03-26"
output:
  html_document:
    toc: true
    code_folding: hide
[Viceo PCA](https://youtu.be/7My_PBhxeP4?si=MwbpOYyk3k0NBL4B)
https://youtu.be/7My_PBhxeP4?si=MwbpOYyk3k0NBL4B
---

# Panel 1: ¡Bienvenida a la Aventura! 🦸‍♂️

**Escena:** Un laboratorio lleno de pantallas con datos desordenados.

**Alejandro Sánchez:** "¡Iris, nuestros datos están plagados de ruido y confusión! Necesitamos ordenar este caos."

**Iris:** "¡Entendido, Profesor! ¡Hora de invocar el PCA!"

```{r setup-data}
data(iris); iris_num <- iris[,1:4]
summary(iris)
```

# Panel 2: Teoría del Poder del PCA 🔍

**Escena:** Gráfico de covarianzas cobrando vida.

**Alejandro:** "La **matriz de covarianzas** revela cómo varían juntas nuestras variables. PCA transforma esa matriz en componentes ortogonales." 

> **Definición:** PCA reduce dimensiones extrayendo vectores propios (eigenvectors) y valores propios (eigenvalues) que explican la varianza.

# Panel 3: Ejecutando el Hechizo (Código PCA) ✨
```{r run-pca}
pca <- prcomp(iris_num, center=TRUE, scale.=TRUE)
summary(pca)
```

# Panel 4: Scree Plot — El Mapa del Tesoro 📈
```{r scree-plot}
plot(pca, type='l', main='Scree Plot: Elige tus PCs')
```

**Iris:** "¡Aquí vemos el codo donde Dr. Ruido pierde fuerza!"

# Panel 5: El Biplot de la Verdad 🗺️
```{r biplot}
biplot(pca, scale=0)
```

**Alejandro:** "Las flechas apuntan a las variables que dominan la señal."

# Panel 6: Interpretación Heroica 🦸‍♀️

| Componente | Varianza (%) | Variables clave |
|------------|-------------:|-----------------|
| PC1 | 75% | Longitud de pétalo y sépalo |
| PC2 | 15% | Ancho de pétalo |

# Panel 7: Victoria sobre Dr. Ruido 🎉

**Escena:** Dr. Ruido se desvanece mientras PC1 y PC2 brillan.

**Alejandro:** "Con PCA hemos condensado el 90% de la señal, filtrando ruido y revelando patrones biológicos claros."

# Panel 8: Lecciones del Héroe 📚
1. Siempre estandariza (center & scale).
2. Usa Scree Plot + criterio Kaiser para seleccionar PCs.
3. Interpreta cargas ≥ |0.4|.
4. Valida estabilidad con bootstrap.

# Panel 9: Próxima Misión 🚀
> Aplicar clustering sobre PCs para descubrir subgrupos ocultos y explorar PCA no lineal (t‑SNE, UMAP).

**Fin del Cómic — ¡Que la varianza siempre te acompañe!**

*Fin de la historieta — Inicio de la maestría en multivariante.*
