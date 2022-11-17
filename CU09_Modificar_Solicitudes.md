## Modificar Solicitudes

| Campo | Información |
| --- | --- |
| Código | CU09 |
| Nombre | Ver Solicitudes  |
| Actor | Tecnico |
| Descripción | El tecnico deberá dirigirse a la barra superior izquierda donde encontrara la parte " mis solicitudes asignadas" al darle clic ahí encontrar las solicitudes que estén asignadas a el, desde ahi podrá modificar las solicitudes para cambiar su estado a esperando o cerrado y dejar un pequeño resumen de su mantenimiento
  |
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
|1. Ir al apartado "Mis solicitudes asignadas"|
|2. Modificará la solicitud|3. le da clic al botón guardar y queda almacenada|

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No tiene solicitudes asignadas |
|| 3.2 Mostrar mensaje en pantalla "no tiene tareas asignadas hasta el momento" |

| Paso | Solución |
| --- | --- |
|4. No le permite modificar la solicitud |
|| 4.1 Mostrar mensaje en pantalla "Error al modificar la solicitud intente nuevamente" |
## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |