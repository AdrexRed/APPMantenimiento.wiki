## Calificar trabajos

| Campo | Información |
| --- | --- |
| Código | CU06 |
| Nombre | Calificar trabajos |
| Actor | Usuario|
| Descripción | El usuario se dirigirá a la parte superior izquierda de la barra de herramientas donde encontrara la opción de "pendientes por calificar", en este apartado podrá visualizar cuáles solicitudes estan pendientes por calificar |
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
|1. Ir al apartado "pendientes por calificar"|
|2. Mostrará si tiene solicitudes pendientes calificar|
|3. Calificará la solicitud desplazando un botón que va de 0 a 5| 4. Dar en el botón enviar||


## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No tiene tareas asignadas |
|| 3.2 Mostrar mensaje en pantalla "no tiene tareas asignadas hasta el momento" |

| Paso | Solución |
| --- | --- |
|3. No tiene tareas realizadas |
|| 3.3 Mostrar mensaje en pantalla "no tiene tareas realizadas hasta el momento" |



## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |