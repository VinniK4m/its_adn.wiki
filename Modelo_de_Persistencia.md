### Persistencia

La persistencia de la aplicación usa la base de datos Postgres y se maneja 1 tabla:


Tabla: DNA
|Nombre Columna| Tipo|Detalle|
|--------|-------|-------|
|id| numérico| identificador para llave primaria|
|dna| cadena| cadena que determina el dna|
|type| cadena| contiene uno de dos valores "MUTANT", "HUMAN"|
