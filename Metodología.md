# Metodología

A continuación se describe cómo se diseñó la solución, cuáles son las entradas y salidas, y las condiciones de operación para el experimento de procesamiento paralelo.

---

## 1. Diseño general de la solución

1. **Orquestación con MPI**  
   - Se levanta un conjunto de procesos MPI (`mpirun -np <nodos>`).  
   - El proceso con `rank = 0` actúa como **maestro**:  
     - Lee el kernel de blur ingresado por usuario.  
     - Escanea la carpeta `images/` para enlistar todos los archivos `.bmp`.  
     - Difunde (`MPI_Bcast`) el tamaño de kernel, la cantidad total de imágenes y la lista de rutas a todos los procesos.  
   - Los procesos con `rank ≥ 1` actúan como **ayudantes**:
     - Primero, solicitan y ejecutan filtros “ligeros” (grayscale y reflejos).
     - Luego, si están dentro del rango `1 ≤ rank ≤ 11`, ayudan con la fase de blur enviando peticiones y recibiendo rutas para desenfocar.

2. **Paralelismo en cada nodo con OpenMP**  
   - Dentro de cada sección de trabajo (ya sea en el maestro o en un ayudante), se usan directivas OpenMP:  
     - `#pragma omp parallel sections` para disparar cinco tareas ligeras simultáneamente (grayscale, mirrorh, mirrorv, grayscale+mirrorh, grayscale+mirrorv).  
     - Un lock (`omp_lock_t lock_ligeros`) para coordinar la asignación de índices de imágenes entre threads.  
     - Secciones críticas (`#pragma omp critical`) para asignar índices de blur de forma segura.

3. **Flujo de ejecución**

   ### 3.1. Fase inicial (Maestro, rank 0)
   1. Solicita al usuario el **kernel_blur** (valor impar entre 55 y 155).  
   2. Recorre `images/`, almacena cada ruta en `archivos_global[]`, cuenta el total (`total_global`).  
   3. Difunde (`MPI_Bcast`) a todos los ranks:  
      - `kernel_blur`  
      - `total_global`  
      - `archivos_global` (arreglo de cadenas con las rutas a cada imagen).  

   ### 3.2. Fase de procesamiento ligero (Ranks 1–size-1)
   1. Cada ayudante entra a un bucle “while” donde:  
      - Envía su `rank` al maestro con etiqueta `TAG_TRABAJO`.  
      - Recibe una ruta (`ruta`) en un `MPI_Recv`.  
      - Si la etiqueta es `TAG_FIN`, sale del bucle.  
      - Sino, ejecuta `procesar_filtros_ligeros(ruta, rank)`, que internamente lanza 5 secciones OpenMP para aplicar:
        - `grayscale`
        - `mirror_horizontal`
        - `mirror_vertical`
        - `grayscale_mirror_horizontal`
        - `grayscale_mirror_vertical`
      - Imprime en consola un mensaje confirmando el procesamiento de ese archivo ligero.

   ### 3.3. Fase de reparto en el Maestro
   El maestro, en paralelo (con OpenMP), realiza dos secciones simultáneas:

   1. **Sección 1**:  
      - Mientras todavía haya imágenes sin blur (`index_blur < total_global`), toma un índice de forma atómica (`#pragma omp critical`) y llama a `procesar_blur(archivos_global[id], rank)`.  
      - Esto aplica `blur_image(...)` localmente en el proceso maestro.  

   2. **Sección 2**:  
      - Mantiene un contador `enviados = 0`.  
      - Repite hasta que `enviados == total_global`:  
        - Espera (`MPI_Recv`) una petición de trabajo ligero de cualquier ayudante (`MPI_ANY_SOURCE`, _TAG_TRABAJO_).  
        - Toma de forma segura (`omp_set_lock` / `omp_unset_lock`) el siguiente índice de `index_ligeros`.  
        - Si el índice es válido (`< total_global`), envía la ruta al rank solicitante con `MPI_Send`.  
        - Incrementa `enviados`.  
      - Una vez enviadas las rutas ligeras a todos los ayudantes, para cada ayudante envía un mensaje con `TAG_FIN` para indicarles que ya no hay más filtros ligeros.  
      - **Fase de blur distribuido**:  
        - Define `ayudantes_blur = número de ranks 1–11` (hasta 11 ayudantes).  
        - Mantiene un contador `blur_terminados = 0`.  
        - Repite hasta que `blur_terminados == ayudantes_blur`:  
          - Espera (`MPI_Recv`) petición de blur de un ayudante (`TAG_PEDIR_BLUR`).  
          - Toma el siguiente índice `id = index_blur++` dentro de una sección crítica.  
          - Si `id < total_global`, envía ruta al ayudante con etiqueta `TAG_PEDIR_BLUR`.  
          - Si no quedan imágenes para blur, envía un mensaje con `TAG_FIN` y aumenta `blur_terminados++`.

   ### 3.4. Fase de blur en los ayudantes (Ranks 1–11)
   1. Después de terminar filtros ligeros, cada ayudante entra a un bucle:  
      - Envía su `rank` al maestro con etiqueta `TAG_PEDIR_BLUR`.  
      - Recibe una ruta (`ruta`) en un `MPI_Recv`.  
      - Si la etiqueta es `TAG_FIN`, sale del bucle.  
      - Sino, ejecuta `procesar_blur(ruta, rank)`, que llama internamente a `blur_image(ruta, salida, nombre_archivo, kernel_blur)`.  
      - Imprime un mensaje confirmando que aplicó blur.

4. **Estructura de datos y funciones clave**  
   - **Arreglo global**  
     ```c
     char archivos_global[MAX_ARCHIVOS][100];
     int total_global = 0;
     ```
     Se usa para guardar rutas completas de cada imagen encontrada en `images/`.  
   - **Bloqueo para filtros ligeros**  
     ```c
     omp_lock_t lock_ligeros;
     int index_ligeros = 0;
     ```
     El lock garantiza que dos threads no asignen la misma imagen a un ayudante simultáneamente.  
   - **Variable estática para blur en el maestro**  
     ```c
     static int index_blur = 0;
     ```
     Se protege con `#pragma omp critical` cada vez que el maestro asigna un índice de imagen para blur.  
   - **Funciones de procesamiento**  
     - `generar_nombre_salida(const char* original, const char* sufijo, char* destino)`  
       Construye la ruta de salida en `results/` para cada filtro.  
     - `procesar_filtros_ligeros(const char* ruta, int rank)`  
       Lanza 5 secciones OpenMP para procesar la imagen con filtros sencillos (grayscale, espejos).  
     - `procesar_blur(const char* ruta, int rank)`  
       Construye el nombre de salida con sufijo `"blur_<kernel>"` y llama a `blur_image`.  

---

## 2. Entradas y Salidas

- **Entradas**  
  1. **Carpeta `images/`**  
     - Contiene archivos `.bmp` (formato de mapa de bits).  
     - Nombre: cualquier texto terminado en `.bmp`.  
  2. **Valor de kernel_blur**  
     - Ingresado por el usuario (proceso maestro) desde consola.  
     - Restricciones: número impar entre 55 y 155.  
  3. **Número de procesos MPI**  
     - Indirectamente influencia `size` (cantidad total de procesos en `MPI_COMM_WORLD`).  
     - Se recomienda usar al menos 1 maestro (rank 0) y hasta 11 ayudantes (ranks 1–11), aunque el código tolera más ranks pero no los usa para blur.  

- **Salidas**  
  1. **Carpeta `results/`**  
     - Para cada imagen original `<nombre>.bmp`, el programa crea:  
       - `<nombre>_grayscale.bmp`  
       - `<nombre>_mirrorh.bmp`  
       - `<nombre>_mirrorv.bmp`  
       - `<nombre>_gray_mirrorh.bmp`  
       - `<nombre>_gray_mirrorv.bmp`  
       - `<nombre>_blur_<kernel>.bmp`  
     - Gracias a la función `generar_nombre_salida`, cada salida se escribe en `results/`.  
  2. **Mensajes por consola**  
     - Cada vez que un nodo (ya sea maestro o ayudante) termine de procesar una imagen, imprime una línea indicando el rank y la operación completada.  
     - Ejemplo:
       ```
       [Rank 3] Filtros ligeros procesados: imagen1.bmp
       [Rank 0] Blur aplicado: imagen1.bmp
       ```

---

## 3. Condiciones de operación del experimento

1. **Requisitos previos**  


2. **Ejecución**  
  
3. **Condiciones de validación**  
   - Si el directorio `images/` no existe o no contiene archivos `.bmp`, el maestro aborta con error.  
   - Si el usuario ingresa un kernel fuera del rango o par, se pedirá nuevamente hasta que sea correcto.  
   - Cada ayudante y el maestro deben poder escribir en `results/`.

4. **Escalabilidad**  
   - Por diseño, el maestro en paralelo aplica blur localmente (secuencia de OpenMP) mientras coordina filtros ligeros entre ayudantes.  
   - Aumentar el número de ayudantes (hasta 11) permite distribuir tanto filtros ligeros como blur. Si hay más ranks de ayudantes (>11), solo los primeros 11 ayudarán con blur; el resto solo hará filtros ligeros y luego recibirá `TAG_FIN`.

---

## 5. Resultados 

# Resultados




