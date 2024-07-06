* Empezare por abrir la interfaz grafica de mongodb, compass :
![image](https://github.com/betoab728/sistema-pacientes-backend/assets/113379472/e2b522c7-77be-4879-9323-dde4e6f8e8fd)
* Por defecto te presenta una url para conectar a la base de datos, en este caso es localhost, click en connect y estaremos en conexión con el servidor de base de datos mongo:
![image](https://github.com/betoab728/sistema-pacientes-backend/assets/113379472/2b5da0e5-61e7-481b-9965-0b1fb08ce16a)
* Una vez conectado al servidor con la opcion create database creo la base de datos pacientes y la primera colección llamada usuarios, debo mencionar que en el contexto de bases de datos nosql no se usa el nombre tablas, ya que una tabla tiene campos y tipos de datos en mongodb se usa el temino colección:
![image](https://github.com/betoab728/sistema-pacientes-backend/assets/113379472/79d8034f-cbfd-4ed5-8a1b-52f2966cb22c)
* Una vez creado la base de datos ya se puede visualizar en el menu lateral y tambien se puede crear nuevas colecciones y editar las colecciones existentes:
![image](https://github.com/betoab728/sistema-pacientes-backend/assets/113379472/08a78251-499c-4a03-a5af-234842c040ec)
* Modificare la colección usuarios para que tenga los siguiente campos: nombre, clave, correo, fechaRegistro, primero selecciono la colección usuarios , en el menu add data y luego en insert document agrego el primer registro que en mongo se llama documento, vemos que mongo autogenera un id : 
![image](https://github.com/betoab728/sistema-pacientes-backend/assets/113379472/637410b4-b918-4da6-9ca6-d2fb6ed0a2c2)
* Una vez hecho la inserción se puede visualizar el libro en la colección , terminare de crear el resto de colecciones para el sistema de pacientes 
![image](https://github.com/betoab728/sistema-pacientes-backend/assets/113379472/bf3e53ba-5af2-404b-92c4-456a2f61d0d6)
* Las siguientes colecciones serian: clientes, historiaClinica, doctores.


