## Pros y Contras Resemble

| Ventajas | Desventajas |
|---------------|----------------------------------------|
| Te permite crear script en JavaScript para poder comparar screens  | Se requiere conocimientos considerables en programación para realizar las comparaciones  |

## Pros y Contras pixel match

| Ventajas | Desventajas |
|---------------|----------------------------------------|
| Es una herramienta que cuenta con bastante documentación | No esta integrada inicialmente con cucumber, nos toca instalar librerías para integrarlo adecuadamente           |
| Es una herramienta madura, ya que es ampliamente usada en pruebas E2E | Aunque la implementación del patrón Given-When-Then puede lograrse por medio de contextos y logs para especificar cada sentencia, estas sentencias no están ligadas a la ejecución de un flujo de tests especifico por lo que puede afectar la mantenibilidad de las pruebas.  |
| Permite ejecutar un set específico de tests facilitando el desarrollo o corrección de un escenario de prueba. | La generación de screenshots para reporte de pruebas debe especificarse durante los escenarios de pruebas.  |
| Permite la ejecución de los tests en modo headless, reduciendo significativamente el tiempo y recursos requerido para correr un suite de pruebas | |
| Tiene una sintaxis mucho mas flexible, lo cual permite utilizar directamente en los escenarios otras librerías como `faker`, sin limitaciones  | |
| Permite implementar el patrón pageObject para encapsular flujos de prueba sobre la ABP con facilidad.  | |
| Permite utilizar hooks para implementar flujos de tests repetitivos con diferentes scopes | |
| La ejecución de tests por medio de GUI facilita la solución de errores durante la construcción de los escensarios de prueba. Ademas, es posible ejecutar casos de prueba especificos dentro de un mismo `.spec`. | |

