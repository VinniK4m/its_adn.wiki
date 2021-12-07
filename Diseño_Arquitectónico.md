### GENERALIDADES DE ARQUITECTURA

La solución se presenta como un API REST, este se dispone en un servicio cloud, este permite el balanceo de mínimo 2 instancias del componente de la aplicación que incorpora la lógica. El componente de base de datos se encuentra disponible igualmente en cloud. 
Se presentan 3 diagramas Despliegue, componentes y clases para identificar claramente el alcance de la solución. 


|Diagramas   |
|---|
|* **Diagrama de despliegue**: Se utilizó un espacio en Cloud (AWS) donde se encuentra un balanceador para 2 instancias. Estas instancias tienen la aplicación que contiene el Servidor de aplicaciones Tomcat, al implementar el Framework Sprint Boot. El componente de base de datos esta desplegado en un RDS (Relational Database Service). El componente cliente externo dispuesto por el usuario al consumir la API|
|![Deployment](https://user-images.githubusercontent.com/78054065/144905469-d92a092d-2ce9-4053-91f9-f3dbf7f21847.jpg) |
|* **Diagrama de componentes**: Los componentes funcionales son 2: El Api que dispone las 2 operaciones requeridas y el componente que gestiona la conexión con la base de datos dispuesta en el RDS.    |
|![Component](https://user-images.githubusercontent.com/78054065/144905471-dd2b824a-fb08-4292-80e8-85be16e1003c.jpg)   |
|* **Diagrama de clases**: El diagrama implementa el patrón MVC, se identifican el modelo referente a la entidad de DNA para almacenar la información. En la vista se disponen los End-Point de los servicios expuestos, y en los controladores las acciones de lógica requerida     |
|![Class Diagram](https://user-images.githubusercontent.com/78054065/144904936-b7c44003-2520-470b-a54e-619e2964199c.jpg)
   |






