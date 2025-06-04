# Simulación de sistema distribuido y procesamiento de imágenes en paralelo 💻

## Descripción del proyecto💡

El objetivo de este proyecto es desarrollar una solución de procesamiento de imágenes en paralelo, pensada para ejecutarse sobre un clúster de computadoras interconectadas mediante una red local. Para el procesamiento se emplean métodos de cómputo paralelo basados en MPI (Message Passing Interface) y OpenMP, esto con el objetivo de que la carga de trabajo se reparta tanto entre varios nodos (equipos) como entre los diferentes núcleos de cada CPU.


## Objetivo 🎯 

El objetivo de este proyecto es diseñar e implementar un sistema distribuido heterogéneo que, aprovechando la interconexión en red de varios equipos, permita procesar en paralelo 600 imágenes de gran formato mediante OpenMP. Cada imagen original deberá generar como salida versiones en escala de grises, reflejadas horizontal y verticalmente (tanto en color como en escala de grises), así como un efecto de desenfoque ajustable con un kernel de tamaño variable (entre 55 y 155).

## Herramientas 🔦
---------------------------------------------------------------
|VirtualBox | Entorno donde se montaron las máquinas virtuales |
----------------------------------------------------------------