
- process es un objeto global que Node.js crea automáticamente al iniciar una aplicación. Este objeto contiene información y herramientas relacionadas con el proceso que está ejecutando Node.

- .env es una propiedad del objeto process. Su función es almacenar las variables de entorno que la aplicación puede utilizar.

- process.env ya existe en Node.js; no es necesario crearlo ni importarlo.

- El archivo .env no pertenece a Node.js. Es un archivo de texto que el desarrollador crea para guardar configuraciones del proyecto (puerto, credenciales, API Keys, etc.).

- El archivo .env utiliza el formato:

  NOMBRE_VARIABLE=VALOR

  Ejemplo:

  PORT=3000
  DB_USER=postgres
  DB_PASSWORD=123456

- Node.js no lee automáticamente el archivo .env. Solamente sabe trabajar con process.env.

- Para que Node pueda utilizar las variables del archivo .env se instala la librería dotenv:

  npm install dotenv

- Luego se carga dotenv al iniciar la aplicación:

  CommonJS:
  require('dotenv').config();

  ES Modules:
  import 'dotenv/config';

- Al ejecutar config(), dotenv lee el archivo .env y copia todas sus variables dentro de process.env.

- Una vez cargadas las variables, se accede a ellas mediante process.env.

  Ejemplo:

  process.env.PORT
  process.env.DB_USER
  process.env.DB_PASSWORD

- Flujo completo:

  .env → dotenv → process.env → aplicación