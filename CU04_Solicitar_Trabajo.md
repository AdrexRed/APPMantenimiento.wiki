## Solicitar Trabajo

| Campo | Información |
| --- | --- |
| Código | CU04 |
| Nombre | Solicitar Trabajo  |
| Actor | Usuario |
| Descripción | El usuario se dirigirá a la parte superior izquierda de la barra de herramientas donde encontrara la opción"solicitar trabajo", ahí se desplegara un cuadro en le cuál podrá colocar una pequeña descripción del problema, seleccionar que tipo de soporte necesita y a qué dispositivos posteriores a diligenciar la información le dará enviar|
| Datos entrados | N/A |
| Datos salidos | N/A |
| Requerimiento base | MU-RF04 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "Solicitar trabajos"|
|2. Diligenciar la información| 3. Darle clic al botón Enviar||

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No tiene equipos asignados |
|| 3.2 Mostrar mensaje en pantalla "no tiene equipos asignadas hasta el momento" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |