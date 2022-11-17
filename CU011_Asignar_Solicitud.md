## Asignar Solicitud

| Campo | Información |
| --- | --- |
| Código | CU011 |
| Nombre | Asignar Solicitud  |
| Actor | Profesor |
| Descripción | El coordinador debe dirigirse en la parte superior izquierda al apartado " pendientes por asignar" ahí podrá ver todas las solicitudes pendientes, debe seleccionar un técnico y asignarle día solicitud con el botón asignar |
| Datos entrados | N/A |
| Datos salidos | N/A |
| Requerimiento base | MU-RF04, MU-RF05,MU-RF04 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "pendientes por asignar"|
|2. Seleccionar la tarea a asignar| 
|3. Seleccionar el técnico al que se le va a asignar la tarea ||4. Darle clic en el botón"Asignar"|
## Flujo alterno

| Paso | Solución |
| --- | --- |
|5. No se despliegue la lista de técnicos|
|| 3.2 Mostrar mensaje en pantalla "No hay técnicos registrados en este momento" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos de estudiantes no se encuentra habilitado | Guardar log del error y reiniciar aplicación |