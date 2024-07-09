La programación del backend en express sigue la arquitectura MVC por lo que se resumio basicamente en las siguientes implementaciones:
* modelos, es decir mapeo de las tablas o colecciones de la base de datos
* vistas, que en este que en este caso serian las rutas.
* controladores, que tienen los metodos para los respectivos endpoints.

1. La programacion del backend ha seguido la siguiente lógica:
1. programacion del archivo: server.ts
1. programacion de las rutas: userRoutes.ts
1. programacion de los models - Es el mapeo de las tablas o colecciones de la base de daatos
1. programacion de los services: userService.ts - los servicios manejan las validaciones respectivas
1. programacion de los controladores: userController.ts - los controladores solo manejan los metodos para interactuar con la base de datos

Una vez programado la estructura del proyecto quedo asi: 
![image](https://github.com/betoab728/sistema-pacientes-backend/assets/113379472/202d2e01-3f3f-4c26-9508-95bb34c7413c)




