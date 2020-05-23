# Diagrama de Arquitectura

![imagen](https://github.com/fuser1988/circuitoDelUnder-Documentacion/blob/master/diagrama-de-arquitectura.png)

## Dominio
En el Backend vamos a utilizar como lenguaje Java 1.8 y expondremos servicios REST que nos permitirán interactuar con el modelo del dominio y acceder a la DataBase.
Para la persistencia la tecnología seleccionada fue SpringBoot + Postgresql + JPA.

## Vista
En el Frontend consumimos los servicios REST y los manipulamos mediante React.