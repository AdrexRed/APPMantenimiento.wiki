## Ver todos los trabajos

| Campo | Información |
| --- | --- |
| Código | CU010 |
| Nombre | Ver todos los trabajos |
| Actor | coordinador|
| Descripción | El coordinador se dirigirá a la parte superior izquierda de la barra de herramientas donde encontrara la opción de todas las solicitudes, en este apartado podrá visualizar todas las solicitudes creadas hasta el momento |
| Datos entrados | N/A |
| Datos salidos | N/A |
| Requerimiento base | MU-RF04, MU-RF05,MU-RF04,FP-RF02 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "Todas las solicitudes"|| 2. Mostrará todas las solicitudes y su estado||


## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No tiene Solicitudes |
|| 3.2 Mostrar mensaje en pantalla "no tiene solicitudes hasta el momento" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |