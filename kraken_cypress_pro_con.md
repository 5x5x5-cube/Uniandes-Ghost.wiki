## Pros y Contras Kraken

| Ventajas | Desventajas |
|---------------|----------------------------------------|
| Tiene integrada ya la funcionalidad con cucumber, lo cual es una ayuda al momento de escribir el patron Given-When-Then  | Muy poca documentación             |
| Puedes hacer pruebas E2E desde una herramienta a diferentes dispositivos  | Te obliga a instalar adb aunque no lo necesites en alguna prueba             |
| Te permite hacer uso de los patrones Page-Object y Given-When-Then   | No permite ejecucion de un escenario en especifico, toca ejecutar todos los escenarios             |
| Permite implementar tests en un lenguaje y estructura más cercano a los stakeholders, lo cual es de utilidad para validar escenarios de prueba incluso antes del desarrollo de una funcionalidad   | Tiene limitaciones en cuanto a la integración con faker para la generación de datos aleatorios que puedan ser verificados en pagos posteriores. Esta limitación también está presente en escenarios que se ejecuta de forma paralela y se comunican entre sí a traves de signaling, los datos de prueba generados solo tienen un scope a nivel de escenario|
| Permite encapsular flujos de prueba facilmente por medio de las sentencias definidas en los steps.  | Las sentencias deben ser lo suficientemente específicas en el contexto del escenario de prueba puesto que no pueden existir duplicidad. Es decir, tienen un alcance global  |
| La herramienta ya tiene implementado la generación de un reporte de pruebas, registro de errores y toma de captura de pantalla. | No permite ejecutar un set de test especificos por medio del cliente en la terminal, por lo que requiere mover los archivos feature que no se requiera ejectuar a otro directorio |
| | Debido a la limitada documentación disponible, no fue posible determinar si la herramienta posee un modo de ejecución headless. Por lo tanto, esto se ve reflejado en un mayor tiempo requerido para la ejecución de los escenarios |
| | Durante la ejecución de los tests, kraken continuamente toma el foco de la maquina sobre el navegador en el cual se están corriendo las pruebas, interfiriendo con la ejecución de alguna otra actividad en la misma máquina |
| | Debido a que los escenarios de prueba definidos dentro de un mismo archivo `.feature` se ejecutan en paralelo, aún si estos dos escenarios de pruebas son independientes, puede generarse conflicto durante la ejecución de las pruebas generando falsos positivos (flaky tests). Para evitar esto, fue necesario, en ciertas funcionalidades, dividir los escenarios de prueba en diferentes archivos `.feature` |
||En algunos casos los errores no son reportados en la documentacion o no son muy claros: por ejemplo el siguiente error donde me dice que el sistema no me permite abrir de nuevo el navegador, pero solo me pasa con esta herramienta: 
`1 scenario (1 passed)
11 steps (11 passed)
0m29.296s (executing steps: 0m29.284s)
node:fs:573
  return binding.open(
                 ^

Error: EPERM: operation not permitted, open 'C:\proyectos\Uniandes-Ghost\packages\kraken\.kraken\.device_directory'`|

## Pros y Contras Crypress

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

