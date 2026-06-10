========================================================================
README - SCRIPT DE PRUEBAS DE CARGA (LOGIN)
========================================================================

1. TECNOLOGÍAS Y VERSIONES UTILIZADAS
-------------------------------------
* Sistema Operativo: Linux (Manjaro)
* Herramienta de Pruebas: Apache JMeter v5.6.3
* Entorno de Ejecución: Java OpenJDK 17 (o la versión que te arroje 'java -version')

2. ESTRUCTURA DEL REPOSITORIO
-----------------------------
├── data.csv                # Archivo con credenciales parametrizadas
├── vouchers_load_test.jmx  # Script de pruebas de JMeter
├── readme.txt              # Instrucciones de ejecución (Este archivo)
├── conclusiones.txt        # Hallazgos, métricas y validación de SLAs
└── reports/                # Directorio de resultados
    ├── results.jtl         # Datos crudos de la ejecución
    └── dashboard/          # Reporte gráfico interactivo en HTML

3. INSTRUCCIONES DE EJECUCIÓN (Modo CLI / No-GUI)
-------------------------------------------------
Para garantizar que la prueba no se vea afectada por el consumo de recursos de la interfaz gráfica, la ejecución debe realizarse desde la terminal.

Pasos para ejecutar:
1. Abre una terminal en la carpeta raíz del proyecto.
2. Ejecuta el siguiente comando para iniciar la prueba y generar el reporte automático:

   jmeter -n -t vouchers_load_test.jmx -l reports/results.jtl -e -o reports/dashboard

3. Una vez finalizada la prueba, abre el archivo 'reports/dashboard/index.html' en tu navegador web para visualizar las gráficas y estadísticas.

Nota: Si deseas volver a ejecutar la prueba, limpia los archivos generados previamente borrando 'results.jtl' y el contenido de la carpeta 'dashboard'.
