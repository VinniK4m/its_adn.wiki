### GENERALIDADES DE ARQUITECTURA

La solución se presenta como un API REST, este se montará en un servicio en cloud que permita el balanceo de mínimo 2 instancias del componente de la aplicación que incorpora la lógica. El componente de base de datos se encontrará disponible igualmente en cloud. 
Se presentan 3 diagramas Despliegue, componentes y clases para identificar claramente el alcance de la solución. 


|Diagramas   |
|---|
|* **Diagrama de despliegue**: Se utilizará un espacio en Cloud donde se encuentra un balanceador para 2 instancias. Estas instancias contendrán la aplicación que incorpora el Servidor Tomcat al implementar el framework Sprint Boot. El componente de base de datos se desplegará en un RDS (Relational Database Service). El componente cliente externo dispuesto por el usuario al consumir la API|
|![Deployment](https://user-images.githubusercontent.com/78054065/144518406-a47bc699-a6c7-41ce-b044-59539f027004.jpg)  |
|* **Diagrama de componentes**: Los componentes funcionales son 2: El Api que dispone las 2 operaciones requeridas y el componente que gestiona la conexión con la base de datos dispuesta en el RDS.    |
|![Component](https://user-images.githubusercontent.com/78054065/144525664-526e77d8-6f9c-4096-a951-9e90b0935b71.jpg)    |
|* **Diagrama de clases**: El diagrama implementa el patrón MVC, se identifican el modelo referente a la entidad de ADN para almacenar la información. En la vista se disponen los End-Point de los servicios expuestos, y en los controladores las acciones de lógica requerida     |
|![Class Diagram](https://user-images.githubusercontent.com/78054065/144904936-b7c44003-2520-470b-a54e-619e2964199c.jpg)
   |


