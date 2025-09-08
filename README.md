# Regresion lineal Poisson para estimar la tasa esperada de asaltos en la CDMX dada cierta combinación de factores

Archivo notebook que contiene un análisis de **regresión de Poisson** aplicado a datos de delitos en la Ciudad de México.  
El objetivo es **estimar la tasa esperada de asaltos** en función de variables como día de la semana, edad, sexo y tendencia temporal.

* Datos: https://datos.cdmx.gob.mx/dataset/victimas-en-carpetas-de-investigacion-fgj

Donde cada variable representa 

* El campo "fecha_hecho" representa la fecha en la que ocurrió el hecho.
* El campo "fecha_inicio" corresponde a la fecha de la apertura de la carpeta de investigación.
* En esta base se señala el sexo de la víctima, así como la fecha en que ocurrieron los hechos denunciados.
* Es importante destacar que, aunque en algunas ocasiones la víctima es la persona denunciante, en otras, denunciante y víctima son personas diferentes (por ejemplo, casos en los que menores de edad son víctimas).
* Es posible que en una misma denuncia se incluya a una o más víctimas.
* Existen otras aclaraciones en: https://datos.cdmx.gob.mx/dataset/victimas-en-carpetas-de-investigacion-fgj
