#Modelo Lineal Simple
 
#Hipótesis de Predicción 
#El valor de una variable es capaz de precidir
#El valor de otra(s)
#Dependiente Independiente (Medir las variables)

#NORMALIDAD, COMPARACION/DIFERENCIA,
#CAUSALIDAD , PREDICIÓN, CORELACIÓN
#AGRUPAMIENTO

#Modelo Lineal SIMPLE

data(cars)
View(cars)
#Dependiente Distancia --- Independiente Velocidad
modeloCar1<-lm(dist~speed, data= cars)
#PRIMERO DEPENDIENTE ~ INDEPENDIENTE 
summary(modeloCar1)
#Residuos. Mediana Sea Cercana a 0.( En relación a la
#magnitud de la variable dependiente) 
#La diferencia entre los datos pronosticados por el
#modelo y los datos Observados Reales. 

#ESCRIBIR EL MODELO PREDICTOR 

####dist=-17,5791+3,9324*(speed)######
#Si la velocidad es 10 MPH entonces el modelo precide que 
#la distacia será : dist=-17,5791+3,9324(10)= 21,7449

#VER significancia de los coeficientes. 
#El valor de p debe ser menor a 0,05 en cada coeficiente
#Si el valor de P es MAYOR en alguno entonces se sugiere quitar
#esa variable del modelo. 

#R cuadrado: Coeficiente de Determinación me indica el % que se 
#Acerca los datos pronosticados a los datos observados 65,11%

#####R pearson Coeficiente de correlación ( Que tan relacionados están
#los datos)--- Spearm----###

#EL anova me indica si mi variable dependiente cambia cuando
#cambia mi variable independiente. Existen diferencias signifca
#cuando cambian los valores de la independiente la dependiente 
#tambien cambia. El valor de p debe ser menor a 0,05. 
library(MASS)
library(caret)
library(ggplot2)
cars
View(cars)
mtcars

plot(dist~speed, data=cars)
modeloCar1<-lm(dist~speed, data= cars)
plot(modeloCar1)
abline(modeloCar1)
library(effects)
library(carData)
plot(allEffects(modeloCar1))

library(ggpubr)
library(ggplot2)
graf1<-ggplot(cars,aes(speed,dist))+geom_point()+
  geom_smooth(method = "lm")
graf1

gghistogram(residuals(modeloCar1))
ggqqplot(residuals(modeloCar1))

#MODELOS MULTIPLES TENGO UNA VARIABLE DEDEPNDIENTE
#con RESPECTO A OTRAS INDEPENDIETES 



#Multilple
library(MASS)
library(rstatix)
mtcars
View(mtcars)

modeloCar2<-lm(mpg~hp, mtcars)
summary(modeloCar2)
#mpg=30,09886-0,06823(hp)
#Los interceptos son significativos 
#EL modelo es capaz de predecir un 60,24% de los datos observados. 
#el modelo es significativo con p menor a 0,05 .
#mpg=30,09-0,068*hp
plot(modeloCar2)
ggqqplot(residuals(modeloCar2))
plot(modeloCar2)
plot(allEffects(modeloCar2))
plot(mtcars$hp,mtcars$mpg)
abline(modeloCar2)

#Modelo con 2 Variables 
modeloCar22<-lm(mpg~hp+drat,mtcars)
summary(modeloCar22)
# mpg= 10,78-0,05(hp)+4,69(drat)
#mpg=10,7898-0,0517(hp)+4,6981(drat)
#Interceptos son significativos
# 74,12% se acerca el modelo a la realidad
#En general es significativo. 


modeloCar22<-lm(mpg~hp+drat,mtcars)
summary(modeloCar22)
#mpg=10,78 - 0,05*hp + 4,69*drat
PredModeloCar22<-predict(modeloCar22)
plot(PredModeloCar22)
ggqqplot(residuals(modeloCar22))

#modelo con multiples variables
modeloCar3<-lm(mpg~hp+wt+drat+disp, data=mtcars)
summary(modeloCar3)
#mpg=29,14-0,034(hp)-3,47(wt)+1,768(drat)+0,0038(disp)

library(AICcmodavg)
modeloAIC3<-aictab(modeloCar3)
seleccion3<-stepAIC(modeloCar3, direction = c("both"))
summary(seleccion3)



seleccion4<-stepAIC(modeloCar3,direction = "forward")
summary(seleccion4)

MejorModeloCar3<-lm(mpg~hp+wt, data=mtcars)
summary(MejorModeloCar3)
anovaCar3<-aov(MejorModeloCar3)
summary(anovaCar3)
shapiro.test(residuals(MejorModeloCar3))
ggqqplot(residuals(MejorModeloCar3))

#Ahora con Variables categoricas 
par(mfrow=c(1,1))
modeloMALO<-lm(mpg~cyl, mtcars)
summary(modeloMALO)
#mpg=37,88-2,8(Cyl)
plot(mpg~cyl, mtcars)
abline(modeloMALO)

mtcars1<-mtcars

mtcars1
mtcars1$cyl<-factor(mtcars1$cyl,labels = c("4cilindros","6cilindros","8cilindros"))
mtcars1$cyl<-factor(mtcars1$cyl, labels = c("BAJO", "MEDIO", "ALTO"))

mtcars1$cyl
mtcars1
ModeloCarCategorico1<-lm(mpg~cyl, mtcars1)
summary(ModeloCarCategorico1)
#mpg=26.66....... aplica 4 cilindros "BAJO"
#mpg=26,66-6,92-----mpg=19,74 aplica 6 cilindros "medio"
# mpg=26,66- 11,56--- mpg=15,1 aplica 8 cilindros "alto"
plot(ModeloCarCategorico1)
plot(allEffects(ModeloCarCategorico1))


modeloCarCat1<-lm(mpg~hp+cyl, data=mtcars1)
summary(modeloCarCat1)
# mpg=28,65-0,02(hp) BAJO.
#mpg=28,65 -5,96 -0,02(hp) MEDIO
#mpg=28,65-8,52-0,02(hp) ALTO

#mpg=28,6 -0,02(hp) esto con la baase de 4 cilindros 
#mpg=28,6 -0,02(hp)-5,9 con 6 cilindros 
#mgp=28,6-0,02(hp)-8,5 con 8 cilindros 
plot(modeloCarCat1)
plot(allEffects(modeloCarCat1))

mtcars1$am<-factor(mtcars1$am, labels = c("Manual", "Automático"))
View(mtcars1)
modeloCarCat2<-lm(mpg~hp+am+cyl, data = mtcars1)
summary(modeloCarCat2)

# mpg=27,29-0,04(hp) BAJO y MANUAL ##### FUNCIONA????
# mpg=27,29+ 4,15 -0,04(hp)     BAJO AUTOMATICO
# mpg=27,29 - 3,92 -0,04(hp)   MEDIO MANUAL
# mpg=27,29 -3,53 + 4,15 - 0,04(hp) ALTO AUTOMATICO ########NO FUNCIONA
# mpg=27,29 - 3,92 + 4,15 -0,04(hp)  MEDIO AUTOMATICO
plot(modeloCarCat2)
plot(allEffects(modeloCarCat2))


#mpg=27,29 -0,04(hp) con 4 cilindros y manual
#mpg=27,29-0,04(hp) + 4,15 con 4 cilindros y automático
#mpg=27,29-0,04(hp)-3,92 con 6 cilidros y manual 
#mpg=27,29-0,04(hp)+4,15 -3,53 8 cilindros y automatico