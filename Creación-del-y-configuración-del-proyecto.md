Abro visual studio code, luego abro la carpeta o folder donde desarrollare mi proyecto, luego abro la terminal con control + ñ y escribo los siguientes comandos:
1. npm init -y: Inicia un nuevo proyecto npm con un archivo package.json básico en tu directorio de proyecto.

2. npm install express: Instala Express, un framework web para Node.js que simplifica la creación de aplicaciones web y APIs.

3. npm install mongoose: Instala Mongoose, una biblioteca de modelado de objetos MongoDB para Node.js que facilita la interacción con bases de datos MongoDB.

4. npm install dotenv: Instala dotenv, que te permite cargar variables de entorno desde un archivo .env, útil para configuraciones sensibles o variables de configuración.

5. npm install --save-dev nodemon: Instala Nodemon como una dependencia de desarrollo, que reinicia automáticamente tu servidor Node.js cada vez que detecta cambios en los archivos js.

6. npm install typescript --save-dev: Instala TypeScript como una dependencia de desarrollo, habilitando el uso de tipado estático y otras características avanzadas de TypeScript en tu proyecto.
7. npm install cors:  para controlar las solicitudes HTTP

La estructura de las carpetas del proyecto sera:
src
dist
src/routes
src/controllers
src/middlewares
src/models
src/config
src/utils
src/middlewares
src/services



Una vez creado las carpetas inicializar el proyecto typescript con: tsc --init.
Modifico el archivo de configuracion cambiando la propiedad outdir por : "./dist". Asi es como queda las carpetas : 
![image](https://github.com/betoab728/sistema-pacientes-backend/assets/113379472/6bec895b-a368-4475-9656-123ef107eb62)

Una vez configurado en la carpeta src creo el archivo: server.ts , el archivo mas importante. Este archivo es donde configuras y ejecutas tu servidor Express.
Luego creo mi archivo .env en la raiz del proyecto que tendra mi cadena de conexion a la base de datos mongodb.
Una vez codificado mi server.ts es probable que vscode me pida hacer instalaciones adicionales los cual sera necesario como:
npm i --save-dev @types/express
npm i --save-dev @types/cors

Aqui voy a explicar detalladamente la importancia del archivo server.ts que es el primer archivo que se crea, en teoria este el archivo mas importante de la aplicacion, es el corazón del servidor, podria relacionarse análogamente al tablero de un auto y cada uno de los elementos que posee tiene una funcion especifica y esencial : 

Analogías del Constructor
this.app = express();: Inicializa la aplicación Express, equivalente a encender el sistema eléctrico del carro.
this.port = process.env.PORT || '3001';: Define el puerto en el que el servidor escuchará, similar a ajustar la frecuencia del radio.
this.middleware();: Configura los middlewares necesarios, como ajustar el aire acondicionado, el radio, etc.
this.routes();: Define las rutas para manejar las solicitudes, como establecer direcciones en el GPS del carro.
this.database();: Configura la conexión a la base de datos, como verificar el estado del motor y el combustible.
this.listen();: Inicia el servidor y lo pone a escuchar en el puerto definido, equivalente a arrancar el motor del carro y estar listo para moverse.

Flujo del Constructor
Inicializa la aplicación: this.app = express();
Define el puerto: this.port = process.env.PORT || '3001';
Configura los middlewares: this.middleware();
Define las rutas: this.routes();
Configura la base de datos: this.database();
Inicia el servidor: this.listen();

una vez programado server.ts se configura la conexion con la base de datos en el archivo db.ts y se configura la conexion 
luego compilo mi aplicacion typescript con el comando tsc
una vez ejecutado para que se automatice cualquier cambio uso: tsc --watch
tener en cuenta que debe estar configura nodemon en el archivo package.json en la seccion de scripts linea 8:  "start": "nodemon dist/index.js"
Para el proyecto ejecute tambien lo automatizo con nodemon: nodemon dist/index.js
si  el servidor esta correctamente programado seberia salir en la consola: database online. De esta manera la conexion del backend con la base de datos estaria correctamente configurada.

![image](https://github.com/betoab728/sistema-pacientes-backend/assets/113379472/7f7d68d3-023a-45a2-960f-df74cb766b9e)
 



