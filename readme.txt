README - Instrucciones para la Ejecución de la Prueba de Carga (Ejercicio 1)

Tecnologías utilizadas:
- Apache JMeter versión 5.6.3
- Java JDK 23.0.1
- Sistema operativo: Windows 10 (también compatible con Linux/macOS)

Archivos requeridos:
1. Archivo JMX de prueba (Prueba_Performance.jmx)
2. Archivo CSV con usuarios (servicio_fakestoreapi.com_auth_login.csv)

Nota: por favor al momento de descargar la carpeta busque la nueva dirección para el archivo .csv seguramente abra cambiado.
 -- por favor diríjase a es CSV Data Set Config
 -- clic en Browse
 -- busque la carpeta donde se encuentre el archivo .csv

Pasos para la ejecución:

1. Verificar Java
   - Asegúrate de tener Java instalado:
     java -version superior a java 21

2. Abrir JMeter:
   - Dirígete a la carpeta descomprimida de JMeter → /bin → ejecuta jmeter.bat

3. Cargar el archivo de prueba:
   - Desde JMeter: File → Open → seleccionar Prueba_Performance.jmx
   - Por favor el test plan estará desactivado así que haga clic derecho sobre fakestoreapi.com/auth/login y busque "Enable" o en español "Habilitar" y podrá correr el test sin mayor problema

4. Iniciar la prueba:
   - Haz clic en el botón verde de inicio (play)
   - Observar resultados en Summary Report y View Results Tree

5. Verificación de resultados esperados:
   - TPS promedio ≥ 20 req/s
   - Tiempo de respuesta promedio ≤ 1500 ms
   - Tasa de error < 3%

6. para la vizualizacion del informe en formato html dirijase a la carpeta informe_login y busque index.html 

