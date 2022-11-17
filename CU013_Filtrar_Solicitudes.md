## Filtrar Solicitudes

| Campo | Información |
| --- | --- |
| Código | CU013 |
| Nombre | Filtrar Solicitudes  |
| Actor | Coordinador |
| Descripción | El coordinador deberá dirigirse a la barra superior izquierda donde encontrara la parte " Rangos" al darle clic ahí encontrar las que puede filtar solicitudes asignadas y recibidas en un rango de fechas, debe seleccionar fecha de inicio y de fin y darle clic en el botón consultar |
| Datos entrados | N/A |
| Datos salidos | N/A |
| Requerimiento base | MU-RF04, MU-RF05,MU-RF04,FP-RF02,FU-RF01 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "Rangos"| 
|2. Seleccionar fecha inicio y fin|
|3. Darle clic al botón consultar|4. mostrar la cantidad de solicitudes asigandas y recibidas en un rango de fechas |

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No tiene tareas asignadas |
|| 3.2 Mostrar mensaje en pantalla "no tiene tareas asignadas hasta el momento" |

| Paso | Solución |
| --- | --- |
|3. No tiene tareas recibidas |
|| 3.2 Mostrar mensaje en pantalla "no tiene tareas recibidas hasta el momento" |
## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |