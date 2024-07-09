Habiendo programado correctamente mis rutas, servicios y controladores, procedo a probar las rutas de mi api con postman:
las rutas para la gestion de usuarios y login quedaron asi :

* router.get('/', getUsers);
* router.post('/', createUser);
* router.put('/:id', updateUser);
* router.post('/login', loginUser);

Probando el login:
* En postman la url seria: http://localhost:3001/api/users/login
* en el body : 
{
   "correo": "prueba123@gmail.com",
   "clave" :"123abc"
}

* y la respuesta: 

{
    "message": "Usuario autenticado correctamente",
    "_id": "668c86ea6283458bcb8889ce",
    "nombre": "halcon",
    "correo": "prueba123@gmail.com",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY2OGM4NmVhNjI4MzQ1OGJjYjg4ODljZSIsImlhdCI6MTcyMDQ4NjgyNiwiZXhwIjoxNzIwNDkwNDI2fQ.I6rO9Mt6FAoJ7fOh0wRReOKTltafI-PKJMZGjMqkYqA"
}

