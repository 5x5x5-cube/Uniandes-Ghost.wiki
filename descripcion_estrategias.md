# Pool de datos a-priori

Se implementaron pruebas a-priori adaptando algunos de los escenarios implementados en la herramienta `cypress` haciendo uso de data pools específicos para las funcionalidades de creación de posts, creación de tags, creación de miembros y modificación de título y lenguage de la ABP.

En primer lugar, La generación de cada data pool de pruebas fue manual a partir de la exploración de la ABP y el esquema de datos disponible. Esto permitió identificar diferente tipo de restricciones y validaciones que las funcionalidades bajo prueba deben cumplir y se planteó unos sets de datos que buscan validar su funcionamiento. Este data pool incluye tanto los datos asociados a la funcionalidad bajo prueba como información del tipo de test ("positivo", "assert", etc)

Posteriormente, se modificaron los escenarios para que se genere una prueba por cada set de datos en el data pool. De esta forma, el escenario toma los datos de entradas a partir del set de datos y valida que el resultado sea el esperado de acuerdo a la información del test contenida en el mismo set de datos.

#  Pool de datos (pseudo) aleatorio dinámico
Para los escenarios anteriormente vistos utilizamos Cypress con mockaroo para generación de datos dinámicos, ya que esta herramienta me permite por medio de un API generar datos de manera dinámica sin tenerlos guardados "a Priori". Este tipo de pruebas nos ayuda a verificar como se comporta el escenario en un ambiente parecido al productivo, ya que los datos se van generando de manera dinámica.

Algo importante es que con la generación de un set de datos aleatorio de manera dinámica me permite un comportamiento de un escenario agrupado por set de datos, de tal manera que podemos obtener el oráculo de la prueba dependiendo de esos datos generados de manera dinamica.

En algunos casos el API de Mockaroo no me arroja algunos campos que debería arrojar.
Por ejemplo si tengo un campo aleatorio para el nombre de una pagina, llega el momento en el que no tiene datos para generar y simplemente ese atributo no lo trae. Esto genera algunos inconvenientes con cypress, ya que no puedo injectar datos undefined

# Escenario aleatorio
Para los escenarios anteriormente establecidos y nuevos se utilizó faker para generar aleatoriedad en los datos de entrada que anteriormente estaban fijos. Faker permite ingresar datos que dificilmente a un humano se le ocurren y por tanto, esto permite descubir errores causados por condiciones de frontera de una forma óptima y segura.

El enfoque de escenario aleatorio en nuestro conjunto de pruebas nos permitió evaluar como se comportaba el sistema especialmente en los casos de texto muy largo e ingreso de caracteres especiales. La aplicación de este enfoque nos permitió descubrir incidencias relacionadas a texto indeseado en algunos módulos del sistema.