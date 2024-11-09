## Pros y Contras Kraken

| Ventajas | Desventajas |
|---------------|----------------------------------------|
| Tiene integrada ya la funcionalidad con cucumber, lo cual es una ayuda al momento de escribir el patron Given-When-Then  | Muy poca documentación             |
| Puedes hacer pruebas E2E desde una herramienta a diferentes dispositivos  | Te obliga a instalar adb aunque no lo necesites en alguna prueba             |
| Te permite hacer uso de los patrones Page-Object y Given-When-Then   | No permite ejecucion de un escenario en especifico, toca ejecutar todos los escenarios             |
| Permite implementar tests en un lenguaje y estructura más cercano a los stakeholders, lo cual es de utilidad para validar escenarios de prueba incluso antes del desarrollo de una funcionalidad   | Tiene limitaciones en cuanto a la integración con faker para la generación de datos aleatorios que puedan ser verificados en pagos posteriores. Esta limitación también está presente en escenarios que se elecutan de forma paralela y se comunican entre sí a traves de signaling, los datos de prueba generados solo tienen un scope a nivel de escenario|
| Permite encapsular flujos de prueba facilmente por medio de las sentencias definidas en los steps.  | Las sentencias deben ser lo suficientemente específicas en el contexto del escenario de prueba puesto que no pueden existir duplicidad. Es decir, tienen un alcance global  |
| | No permite ejecutar un set de test especificos por medio del cliente en la terminal, por lo que requiere mover los archivos feature que no se requiera ejectuar a otro directorio |
| | Debido a la limitada documentación disponible, no fue posible determinar si la herramienta posee un modo de ejecución headless. Por lo tanto, esto se ve reflejado en un mayor tiempo requerido para la ejecución de los escenarios |
| | Durante la ejecución de los tests, kraken continuamente toma el foco de la maquina sobre el navegador en el cual se están corriendo las pruebas, interfiriendo con la ejecución de alguna otra actividad en la misma máquina |


## Pros y Contras Crypress

| Ventajas | Desventajas |
|---------------|----------------------------------------|
| Es una herramienta que cuenta con bastante documentación | No esta integrada inicialmente con cucumber, nos toca instalar librerías para integrarlo adecuadamente           |
| Es una herramienta madura, ya que es ampliamente usada en pruebas E2E |  |