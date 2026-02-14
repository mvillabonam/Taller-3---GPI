===============================================
Proyecto: Automatización y Entorno Computacional
===============================================
Mariana Villabona - GPI

Estructura del proyecto
-----------------------
PROYECTO_INVESTIGACION/
│
├── codigo/
│   ├── 01_limpieza_datos.py
│   ├── 02_analisis_exploratorio.py
│   ├── 03_estimacion_modelos.py
│   └── 04_resultados.py
│
├── datos/
│   ├── raw_yield_data.csv
│   ├── cleaned_yield_data.csv
│   └── simulate_data.py
│
├── documentos/
│   └── README.txt
│
├── resultados/
│   ├── figura_boxplot.png
│   └── tabla_resumen.csv
│
├── environment.yml
└── runall.ps1


Descripción del proyecto
------------------------
Este proyecto implementa un flujo de trabajo automatizado en Python para el
procesamiento, análisis y generación de resultados a partir de datos. El objetivo
principal es demostrar buenas prácticas de automatización, organización del código
y gestión del entorno computacional reproducible.

Ejecución del proyecto
----------------------
El proyecto se ejecuta de manera automática desde PowerShell utilizando el script
`runall.ps1`, el cual corre en primer lugar el código simlate_data.py que se emcuentra en datos,
 y posteriormente, de manera secuencial todos los scripts del directorio `codigo/`.

Pasos para la ejecución:
1. Crear el entorno conda usando el archivo `environment.yml`.
2. Activar el entorno correspondiente.
3. Ejecutar el script `runall.ps1` desde el directorio principal.
4. El proceso genera automáticamente los outputs finales (figura y tabla) en el
   directorio `resultados/`, mostrando mensajes informativos en consola durante la
   ejecución.

Automatización
--------------
Los scripts están organizados de forma modular y numerada para garantizar una
ejecución ordenada. Se utilizan variables para definir rutas y nombres de archivos,
evitando rutas absolutas y facilitando la portabilidad del proyecto.

Gestión del entorno computacional
---------------------------------
El entorno computacional está definido mediante el archivo `environment.yml`, que
contiene la lista de dependencias necesarias para la correcta ejecución del proyecto.
Esto permite recrear el ambiente de trabajo de forma consistente en diferente
