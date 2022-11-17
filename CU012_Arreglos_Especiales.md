## Arreglos especiales

| Campo | Información |
| --- | --- |
| Código | CU012 |
| Nombre | Ver todos los trabajos |
| Actor | coordinador|
| Descripción | El coordinador se dirigirá a la parte superior izquierda de la barra de herramientas donde encontrara la opción de Requieren arreglo, en este apartado podrá visualizar las solicitudes que requieran un procedimiento especial |
| Datos entrados | N/A |
| Datos salidos | N/A |
| Requerimiento base | MU-RF04, MU-RF05,MU-RF04,FT-RF02 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "Requieren arreglo"|| 2. Mostrará todas las solicitudes y su estado||


## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No tiene Solicitudes |
|| 3.2 Mostrar mensaje en pantalla "no tiene solicitudes hasta el momento" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |