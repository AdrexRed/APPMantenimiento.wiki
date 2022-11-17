## Atender Solicitudes

| Campo | Información |
| --- | --- |
| Código | CU13 |
| Nombre | Atender Solicitudes  |
| Actor | Coordinador |
| Descripción | El Coordinador deberá dirigirse a la barra superior izquierda donde encontrara la parte " mis solicitudes asignadas" al darle clic ahí encontrar las solicitudes que estén asignadas a el  |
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
|1. Ir al apartado "Mis solicitudes asignadas"| 2. se mostraran las solicitudes pendientes||

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No tiene tareas asignadas |
|| 3.2 Mostrar mensaje en pantalla "no tiene tareas asignadas hasta el momento" |


## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |