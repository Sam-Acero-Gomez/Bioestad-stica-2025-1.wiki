# ¿Que es la PCoA?
El Análisis de Coordenadas Principales (PCoA) es una técnica que mapea las similitudes o diferencias relativas entre muestras en un plano bidimensional para su visualización. Se puede utilizar cualquier medida de distancia para realizarlo (Bray-Curtis, UniFrac ponderada y no ponderada, Jensen-Shannon, etc), en cualquier caso, el PCoA mostrará los ejes en función de la tasa de contribución, y las coordenadas permitiran visualizar agrupaciones, que implicarian similitud entre muestras, y distancias entre muestras y/o agrupaciones de estas.

# ¿Cuando usar PCoA y no PCA?
Es mejor utilizar el PCoA cuando se estan evaluando matrices de distancia, por ejemplo cuando se va a evaluar diversidad de especies con medidas como la alfa o beta diversidad, esto es porque el PCoA preserva las distancias originales entre las muestras, por lo que se puede comprender las diferencias y similitudes que estas tienen. Tambien, la PCoA es ideal para cuando los datos que se tienen no son metricos y/o numericos, como suele ocurrir en estudios de ecología o microbiología. 

# Ejemplos de primera mano
[AbundanciasGeneros(Sheet1).csv](https://github.com/user-attachments/files/19573897/AbundanciasGeneros.Sheet1.csv)

[AbundanciasGeneros(Sheet1 (2)).csv](https://github.com/user-attachments/files/19573900/AbundanciasGeneros.Sheet1.2.csv)

[familiasherramientas(Sheet1).csv](https://github.com/user-attachments/files/19573901/familiasherramientas.Sheet1.csv)

[familiasherramientas(Sheet1 (2)).csv](https://github.com/user-attachments/files/19573904/familiasherramientas.Sheet1.2.csv)

[0004934-241126133413365.csv](https://github.com/user-attachments/files/19573905/0004934-241126133413365.csv)

```
library(vegan)
library(ggpubr)
library(dplyr)
library(tidyr)
library(tidyverse)
library(ggsankeyfier)
library(ggplot2)
library(networkD3)
library(ape)
library(glue)

recordedspecies <- `0004934.241126133413365` %>% distinct(species, .keep_all = T)
unique(recordedspecies$stateProvince)
caribbeanspecies <- subset(recordedspecies, stateProvince ==c(
  "La Guajira", "Magdalena", "San Andres y Providencia", "Magdalena Department", "San Andres and Providencia",
  "Bolivar Department", "Bolivar Province", "BolÃvar", "ArchipiÃ©lago de San AndrÃ©s, Providencia y Santa Catalina",
  "CÃ³rdoba", "Sucre", "Magdalena Dept", "San AndrÃ©s, Providencia and Santa Catalina", "Departamento de Bolivar",
  "Providencia y Santa Catalina, Departamento de Archipielago de Sa", "Cartagena", "San Andres", "Providenciales",
  "Guajira", "Cordoba"))

length(recordedspecies)

AG1 <- `AbundanciasGeneros(Sheet1)`
AG2 <- `AbundanciasGeneros(Sheet1.(2))`
FH1 <- `familiasherramientas(Sheet1)`
FH2 <- `familiasherramientas(Sheet1.(2))`

Env <- as.data.frame(c("RE", "RO", "SB"))
colnames(Env) <- "Type"
EnvList <- c("Bajo", "Medio", "Alto")

AG1$RE <- as.integer(AG1$RE)
AG1$RO <- as.integer(AG1$RO)
AG1$SB <- as.integer(AG1$SB)
AG2$RE <- as.integer(AG2$RE)
AG2$RO <- as.integer(AG2$RO)
AG2$SB <- as.integer(AG2$SB)
FH1$RE <- as.integer(FH1$RE)
FH1$RO <- as.integer(FH1$RO)
FH1$SB <- as.integer(FH1$SB)
FH2$RE <- as.integer(FH2$RE)
FH2$RO <- as.integer(FH2$RO)
FH2$SB <- as.integer(FH2$SB)

TotalGenera <- select(AG1, Genus, RE, RO, SB)
ShortGenera <- select(AG2, Genus, RE, RO, SB)
TotalFamilies <- select(FH1, Familia, RE, RO, SB)
ShortFamilies <- select(FH2, Familia, RE, RO, SB)

TGWide <- as.data.frame(t(TotalGenera))
names(TGWide) <- TGWide[1,]
TGWide <- TGWide[-1,]
View(TGWide)
TGWide <- as.data.frame(sapply(TGWide, as.integer))
TGWide <- TGWide[ , colSums(is.na(TGWide)) == 0]
                            
SGWide <- as.data.frame(t(ShortGenera))
names(SGWide) <- SGWide[1,]
SGWide <- SGWide[-1,]
View(SGWide)
SGWide <- as.data.frame(sapply(SGWide, as.integer))
SGWide <- SGWide[ , colSums(is.na(SGWide)) == 0]

TFWide <- as.data.frame(t(TotalFamilies))
names(TFWide) <- TFWide[1,]
TFWide <- TFWide[-1,]
View(TFWide)
TFWide <- as.data.frame(sapply(TFWide, as.integer))
TFWide <- TFWide[ , colSums(is.na(TFWide)) == 0]

SFWide <- as.data.frame(t(ShortFamilies))
names(SFWide) <- SFWide[1,]
SFWide <- SFWide[-1,]
View(SFWide)
SFWide <- as.data.frame(sapply(SFWide, as.integer))
SFWide <- SFWide[ , colSums(is.na(SFWide)) == 0]

SimpTG <- diversity(TGWide, "simpson")
SimpSG <- diversity(SGWide, "simpson")
SimpTF <- diversity(TFWide, "simpson")
SimpSF <- diversity(SFWide, "simpson")

ShanTG <- diversity(TGWide, "shannon")
ShanSG <- diversity(SGWide, "shannon")
ShanTF <- diversity(TFWide, "shannon")
ShanSF <- diversity(SFWide, "shannon")

pairs(cbind(SimpTG, ShanTG), pch="+", col="blue")

(alphaSG <- with(Env, tapply(specnumber(SGWide), Type, mean)))
(gammaSG <- with(Env, specnumber(SGWide, Type)))

gammaSG/alphaSG

(alpha <- with(BCI.env, tapply(specnumber(BCI), Habitat, mean)))
(gamma <- with(BCI.env, specnumber(BCI, Habitat)))

SGWideTest <- cbind(Habitat = EnvList, SGWide)
rownames(SGWideTest) <- SGWideTest[,1]
SGWideTest[,1] <- NULL

SFWide <- cbind(Habitat = EnvList, SFWide)
rownames(SFWide) <- SFWide[,1]
SFWide[,1] <- NULL

betadiver(SGWideTest, "w")
betadiver(SFWide, "w")

vegdist(SGWideTest, binary=TRUE)

betadiver(sipoo)

data("ecosystem_services")

ggplot(ecosystem_services_pivot1,
       aes(x = stage, y = RCSES, group = node,
           connector = connector, edge_id = edge_id)) + geom_sankeyedge(v_space = "auto") + geom_sankeynode(v_space = "auto")

data("SGWide")
SGWide.log <- log(SGWideTest + 1)
SGWide.D <- vegdist(SGWide.log, "bray")
res <- pcoa(SGWide.D)
res$values
palette("ggplot2")
biplot(res)

mite.log.st = apply(mite.log, 2, scale, center=TRUE, scale=TRUE)

###PCoA Tests####

SFWidePCoA <- cbind(Habitat=EnvList, positions)

cal_fem_dist <- dist(SFWide, method = "binary")
cal_fem_dist2 <- as.matrix(cal_fem_dist)

pcoa_cf <- cmdscale(cal_fem_dist2, eig=T, add=T) 
positions <- pcoa_cf$points
head(positions)
colnames(positions) <-c("pcoa1", "pcoa2")


percent_explained <- 100 * pcoa_cf$eig /sum(pcoa_cf$eig)
pretty_pe <- round(percent_explained[1:2], digits = 1)
pretty_pe
labs <- c(glue("PCo 1 ({pretty_pe[1]}%)"),
          glue("PCo 2 ({pretty_pe[2]}%)"))

cal_fem_data2 = as.data.frame(cal_fem_data2)
head(positions)

FamiliesPCoA <- as.data.frame(SFWidePCoA)
FamiliesPCoA$pcoa1 <- as.numeric(FamiliesPCoA$pcoa1)
FamiliesPCoA$pcoa2 <- as.numeric(FamiliesPCoA$pcoa2)

ggscatter(FamiliesPCoA, x= "pcoa1", y= "pcoa2", color = "Habitat", size=8, shape = 18, xlab=labs[1], ylab=labs[2],
          legend.title="Nivel de Urbanización")

ggscatter(FamiliesPCoA, x= "pcoa1", y= "pcoa2", color = "Habitat", size=8, shape = 18, xlab=labs[1], ylab=labs[2],
          legend.title="Nivel de Urbanización")


ggplot(GeneraPCoA, aes(x=pcoa1, y=pcoa2, fill=Habitat)) + geom_point(size=8, shape=18) + 
  theme_pubr() + scale_fill_manual(name="Legend", values = c("Alto" = "red","Medio" = "blue","Bajo" = "green"))
```
![screenshot_1743619600240.png](<https://media-hosting.imagekit.io/7abc67a1407e4f36/screenshot_1743619600240.png?Expires=1838227600&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=qTYwnCY~4xTPMokSzsrtDUB-Azn5clGRUNroV95NnDU~1gUGlh4xlKYbOYSVT6SSXHqWQ4HrA15wJJOioh0fC3Z9VT~O4Jm7cqpuL1MIkxbZ9DiqOEobYcz1~OX6ItfWSFDYbhO9zcco~X8iguhHXd~5LfFy~h6RgkVIAkdyRYOZCSdUPxRxHtcdGcVzKkIVfu8kh8D8zIVXU0M~l4Mco9j5EBcLyvhgWjeIqDBPyUmIbAc0eGVUSpzoOovhSFf9otr1q7JHFl5RRCUaiRaNeDaV7VS621dZtf8qbBy0exA05fiyXVPhoOlWEWHAgzMzeGMDYOISFgF8NJcuWG-45g__>)

# Papers de ejemplo
Wang, L.-L., Zhang, F.-Y., Dong, W.-W., Wang, C.-L., Liang, X.-Y., Suo, L.-L., … Zhao. (2020). A novel approach for the forensic diagnosis of drowning by microbiological analysis with next-generation sequencing and unweighted UniFrac-based PCoA. International Journal of Legal Medicine, 134(6), 2149–2159. doi:10.1007/s00414-020-02358-1 
[10.1007@s00414-020-02358-1.pdf](https://github.com/user-attachments/files/19574292/10.1007%40s00414-020-02358-1.pdf)

Kim, W. J., Kim, D. S., Kim, S. H., Kim, J.-B., Goh, E. J., & Kang, S.-Y. (2010). Analysis of genetic similarity detected by AFLP and PCoA among genotypes of kenaf (Hibiscus cannabinus L.). Journal of Crop Science and Biotechnology, 13(4), 243–249. doi:10.1007/s12892-010-0092-x 
[kim2010.pdf](https://github.com/user-attachments/files/19574306/kim2010.pdf)
