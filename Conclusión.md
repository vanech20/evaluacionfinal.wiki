Este proyecto comprobó que es factible y eficiente emplear técnicas de procesamiento paralelo híbrido (combinando MPI y OpenMP) en un entorno local distribuido, utilizando computadoras de propósito general conectadas en red.

Aprendizajes finales

Integrar paralelismo a nivel de procesos (MPI) con paralelismo a nivel de hilos (OpenMP) permite aprovechar al máximo los recursos físicos y lograr mejoras significativas en el rendimiento.
Implementar un flujo de transformación de imágenes ofreció una oportunidad para evaluar distintos patrones de acceso a memoria y operaciones matemáticas con alta carga computacional.

La combinación de MPI para distribuir archivos entre nodos y OpenMP para paralelizar el procesamiento de cada imagen resultó ser una arquitectura efectiva en sistemas distribuidos.

Al aprovechar múltiples núcleos en cada equipo participante, se redujo de manera notable el tiempo de ejecución en comparación con una versión secuencial.

El uso de un sistema de archivos compartido (NFS) centralizó tanto los datos de entrada como los resultados, aunque introdujo ligeros cuellos de botella cuando varios nodos accedían simultáneamente.

Impacto del paralelismo

La alta frecuencia de reloj y la disponibilidad de CPUs físicas por nodo contribuyeron a una eficiencia superior.

El clúster demostró buena escalabilidad horizontal, manteniendo tiempos de ejecución coherentes al aumentar la carga de trabajo.

Robustez y confiabilidad

El sistema valida que cada archivo tenga extensión .bmp, aunque podría mejorarse la detección de errores de lectura o escritura.

Separar las funciones de transformación aseguró que el código mantuviera claridad, modularidad y facilidad de ampliación.


Recomendaciones para futuras versiones


Impacto del proyecto

Esta práctica consolidó la comprensión de conceptos fundamentales en redes, sistemas distribuidos y computación paralela, incluyendo:

Configurar una red de máquinas virtuales con NFS y SSH.
Programar con MPI y OpenMP.
Realizar benchmarks utilizando métricas como MIPS.
Desarrollar interfaces gráficas con PyQt para facilitar la interacción visual.
El proyecto simula un entorno real de granja de procesamiento, tal como se emplea en industrias de análisis de imágenes médicas, inteligencia artificial, procesamiento de video y simulación científica.

Conclusiones

El uso combinado de MPI y OpenMP permitió llevar a cabo un procesamiento distribuido eficiente.
La carga de trabajo se reparte de manera equilibrada entre los nodos, y el sistema ajusta automáticamente el número óptimo de hilos.
La interfaz gráfica desarrollada con PyQt5 facilita la ejecución del sistema a usuarios sin experiencia en la línea de comandos.
El empleo de NFS y SSH entre máquinas garantiza el funcionamiento como una granja real de procesamiento.


Reflexión

Este reto integró de forma práctica conceptos clave de redes, sistemas distribuidos, computación paralela, procesamiento de imágenes y diseño de interfaces. Más allá de la codificación, se desarrollaron habilidades de coordinación, documentación, validación experimental y comunicación técnica.

# Conclusiones


Integrar paralelismo a nivel de procesos (MPI) con paralelismo a nivel de hilos (OpenMP) permite aprovechar al máximo los recursos físicos y lograr mejoras significativas en el rendimiento.

Implementar un flujo de transformación de imágenes ofreció una oportunidad para evaluar distintos patrones de acceso a memoria y operaciones matemáticas con alta carga computacional.

La combinación de MPI para distribuir archivos entre nodos y OpenMP para paralelizar el procesamiento de cada imagen resultó ser una arquitectura efectiva en sistemas distribuidos.

Al aprovechar múltiples núcleos en cada equipo participante, se redujo de manera notable el tiempo de ejecución en comparación con una versión secuencial.

El uso de un sistema de archivos compartido (NFS) centralizó tanto los datos de entrada como los resultados, aunque introdujo ligeros cuellos de botella cuando varios nodos accedían simultáneamente.

Impacto del paralelismo

La alta frecuencia de reloj y la disponibilidad de CPUs físicas por nodo contribuyeron a una eficiencia superior.

El clúster demostró buena escalabilidad horizontal, manteniendo tiempos de ejecución coherentes al aumentar la carga de trabajo.

Robustez y confiabilidad

El sistema valida que cada archivo tenga extensión .bmp, aunque podría mejorarse la detección de errores de lectura o escritura.

Separar las funciones de transformación aseguró que el código mantuviera claridad, modularidad y facilidad de ampliación.




Impacto del proyecto

Esta práctica consolidó la comprensión de conceptos fundamentales en redes, sistemas distribuidos y computación paralela, incluyendo:

Configurar una red de máquinas virtuales con NFS y SSH.
Programar con MPI y OpenMP.
Realizar benchmarks utilizando métricas como MIPS.
Desarrollar interfaces gráficas con PyQt para facilitar la interacción visual.
El proyecto simula un entorno real de granja de procesamiento, tal como se emplea en industrias de análisis de imágenes médicas, inteligencia artificial, procesamiento de video y simulación científica.

Conclusiones

El uso combinado de MPI y OpenMP permitió llevar a cabo un procesamiento distribuido eficiente.
La carga de trabajo se reparte de manera equilibrada entre los nodos, y el sistema ajusta automáticamente el número óptimo de hilos.
La interfaz gráfica desarrollada con PyQt5 facilita la ejecución del sistema a usuarios sin experiencia en la línea de comandos.
El empleo de NFS y SSH entre máquinas garantiza el funcionamiento como una granja real de procesamiento.

