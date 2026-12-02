#### Nodemon
- sirve para reiniciar automáticamente tu aplicación de Node.js cada vez que guardas un cambio en el código.
- NO usar nodemon en produccion. 

##### Pasos de instalacion
| Accion | Comando |
|--------|--------|
| Hacerlo con npm init -y |`Tener ya instalado el package.json`|
| Ejecutar el comando y se instala como dependencia de desarrollo |`npm install --save-dev nodemon`|
| Esta es otra forma de instalar node como devdependencie |`npm install -D nodemon`|
| nodemon en package.json en scripts |`"dev": "nodemon src/app.js"`|
| ejecuta nodemon |`npm run dev`|

