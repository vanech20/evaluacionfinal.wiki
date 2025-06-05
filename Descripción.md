# Descripción

**¿Qué se va a hacer?**  
Este proyecto implementa un sistema de procesamiento de imágenes en paralelo sobre un clúster de computadoras (nodos) usando MPI (Message Passing Interface) y OpenMP.  
El objetivo principal es aplicar distintos filtros (ligeros y de desenfoque) a un conjunto de imágenes BMP en forma eficiente, distribuyendo la carga de trabajo entre un proceso maestro y varios procesos ayudantes, y aprovechando el paralelismo en cada nodo mediante secciones OpenMP.

**Herramientas que se emplearán**  
- Lenguaje C (compilador GCC).  
- MPI (mpich o OpenMPI) para comunicación entre procesos en distintos nodos.  
- OpenMP para paralelismo de threads dentro de cada proceso.  
- Funciones propias de procesamiento de imágenes (en `image_processing.h` / `image_processing.c`), que incluyen operaciones como:
  - Conversión a escala de grises  
  - Reflejo horizontal y vertical (color y escala de grises)  
  - Desenfoque (blur) con kernel de tamaño configurable  
- Estructura de carpetas:
  - `images/` → carpeta de entrada que contiene las imágenes `.bmp`  
  - `results/` → carpeta destino donde se guardan las imágenes procesadas  

**¿Qué elementos garantizan los resultados esperados?**  
1. **Verificación de parámetros**  
   - El programa solicita al usuario (proceso maestro) el tamaño de kernel de desenfoque (debe ser un número impar entre 55 y 155).  
   - Se valida que el valor esté dentro del rango permitido y que sea impar.  
2. **Lectura y distribución de archivos**  
   - El proceso maestro abre la carpeta `images/`, encuentra todos los archivos `.bmp` y almacena sus rutas en un arreglo global (`archivos_global[]`).  
   - Luego, difunde a todos los procesos (mediante `MPI_Bcast`) tanto el número total de imágenes (`total_global`) como la lista de nombres (`archivos_global`).  
3. **Paralelismo y sincronización**  
   - Dentro del nodo maestro (rank 0), se usan secciones OpenMP para:
     1. Aplicar localmente el filtro de blur a tantas imágenes como sea posible.  
     2. Repartir trabajo de filtros “ligeros” (grayscale y reflejos) a los procesos ayudantes; después, coordinar con ellos la fase de blur.  
   - Los procesos ayudantes (ranks 1–11) reciben tareas de filtros ligeros, las ejecutan en paralelo (a su vez usan OpenMP), y después solicitan bloques de imágenes para desenfocar.  
   - Se usan etiquetas (`TAG_TRABAJO`, `TAG_FIN`, `TAG_PEDIR_BLUR`) para indicar tipo de mensaje y cuándo han terminado las distintas fases.  
4. **Bloqueos y variables compartidas**  
   - `omp_lock_t lock_ligeros` garantiza que cada proceso obtenenga un índice distinto (`index_ligeros`) al pedir trabajo de filtros ligeros, evitando condiciones de carrera.  
   - Variables estáticas (por ejemplo, `index_blur` en el maestro) se protegen con secciones críticas (`#pragma omp critical`) para que cada imagen se procese exactamente una vez.  
5. **Salida unificada**  
   - Todas las imágenes resultantes—ya sea escala de grises, reflejo (h o v), combinación de ambos, o blur—se escriben en la carpeta `results/`, con nombres construidos dinámicamente por la función `generar_nombre_salida`.  
   - De este modo, al terminar la ejecución, en `results/` estarán todas las variantes procesadas para cada archivo BMP original.

Con toda esta arquitectura, se asegura que:  
- No haya solapamiento de trabajo (cada imagen se procesa una sola vez).  
- El usuario pueda verificar rápidamente, en la carpeta `results/`, que cada operación (grayscale, mirrorh, mirrorv, blur) se aplicó correctamente.  
- El paralelismo distribuido reduzca significativamente el tiempo total de procesamiento.

- **Python 3.x**  
  - `main.py`: script de orquestación que invoca (vía `subprocess`) el ejecutable generado por la parte en C, recopila parámetros y muestra resultados.  
  - `interfaz.py`: GUI desarrollada con PyQt5 (o Flask, según versión) para que el usuario seleccione carpeta de imágenes, especifique parámetros de ejecución y vea mensajes de progreso.  

- **Estructura de carpetas (en el repositorio)**  

