## Pros y Contras Resemble

| Ventajas | Desventajas |
|--------------------------------------------|----------------------------------------|
| Te permite crear script en JavaScript para poder comparar screens  | Se requiere conocimientos considerables en programación para realizar las comparaciones  |
| La ejecución es realmente rápida al momento de comparar imagenes | Cuando se realiza pruebas con versiones tan diferentes, la diferencia de pantalla es demasiado evidente, dando como resultado diferencia de pantallas muy grandes, por ende en mi opción no se hace necesaria dicha validación  |
| Me permite crear un reporte de manera libre por medio de javascript | Los reportes generados deben ser programados y no brinda automáticamente un  reporte |
| Ofrece una mayor cantidad de opciones de configuración que permiten restringir el scope de la comparativa que se generará entre imagenes. | Para integrarlo con otras herramientas como kraken o cypress es bastante manual  |
| | Se presentó limitaciones para ejecutar la herramienta en sistemas MacOS. La herramienta no pudo ser ejecutada en estos sistemas. |

## Pros y Contras pixel match

| Ventajas | Desventajas |
|---------------|----------------------------------------|
| La instalación de la herramienta es bastante directa por medio del gestor NPM | Las opciones de configuración de la herramienta son mas límitadas en comparación con ResembleJS.      |
| Permite generar comparativas entre imagenes de forma sencilla con el API que ofrece | Requiere implementar un reporte para la comparación de resultados desde 0, por lo que puede requerir mayor tiempo de implementación y mantenibilidad |
| El proceso de comparación no tiene asociado un proceso de generación de reportes por lo que permite mayor customización de acuerdo a la estructura de pruebas que se este utilizando||
| Está desacoplado de herramientas para generación de tests, por lo que puede ser utilizado para pruebas de regresión visual a partir de screenshots generados a partir de cualquier herramienta e2e ||


