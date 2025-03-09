# Escenario de Calidad 1 (#1)

Hipotesis: Se van a poder procesar los mensajes aunque el servicio de ingestión de datos se caiga.

Experimento: Cambiar la cantídad máxima de pods por deployment a 0 para el servicio de ingestion.

Resultado: Se pudo comprobar que al utilizar tópicos con mensajes persistentes en Apache Pulsar los mensajes se envían hasta que sean "acknowledged", de lo contrario se vuelven a intentar procesar.

[Video](https://youtu.be/wX2igLdNuR4)

# Escenario de Calidad 2 (#3)

Hipotesis: Se van a poder procesar hasta 30,000 solicitudes en un día (~21 por minuto). Esto se puede lograr sin afectar los demás servicios pues se tienen tópicos de comandos, consultas y de eventos distintas que permiten el escalamiento. Si los tópicos de pulsar están llenos de mensajes de procesamiento entonces se puede verificar que los tópicos de lectura no se ven afectados.

Experimento: Llenar de validaciones de usuario, mientras se consulta la tabla de proyecciones de eventos de ingestion procesados.

Resultado: Aunque se pudo comprobar que se procesan todos los mensajes, la carga de 21 por mínuto es muy baja para tener un efecto en el sistema. El sistema procesa fácilmente 21 solicitudes por minúto.

[Video](https://youtu.be/7W3qY_n6Ijk)

# Escenario de Calidad 3 (#4)

Hipotesis: Al tener multiples instancias del servicio de autorización el sistema funciona sin problemas y puede soportar una tasa de menos de 0.5% de error cuando una de las instancias se cae.

Experimento: Habilitar 3 replicas del servicio de autorizacion, correr una prueba de carga con 10 solicitudes por segundo y tumbar una de las tres replicas. 

Resultado: Hubo un porcentaje de error mayor al esperado, pues las solicitudes que estaban en proceso no se pudieron enrutar a tiempo, aunque estemos usando el balanceador de carga de un servicio de kubernetes de load balancing. 

[Video](https://youtu.be/hY2yCLBa4Y0)
