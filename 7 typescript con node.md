### Instalacion de Typescript para usar con node 
- Se debe tener cuidado con la version de ts a veces no es compatible con nodemon 

| Accion | Comando |
|--------|--------|
| Instalar TypeScript y tipos de Node, como dependencia de desarrollo |`npm i -D typescript @types/node`|
| Crear el archivo tsconfig.json configurando src como carpeta de entrada y dist como carpeta de salida.|`npx tsc --init --outDir dist/ --rootDir src`|
| permite ejecutar typescript en node con nodemon |`npm install -D ts-node nodemon`|
| creamos un archivo llamado nodemon.json y adentro colocamos ese objeto (vigila el /src)|`{"watch":["src"], "ext": "ts,js", "ignore": [],"exec": "npx ts-node ./src/app.ts"}`|
| se debe pegar ese script en el archivo package.json en la parte de scripts|` "dev": "nodemon"`|

### Instalacion de Typescript para usar con node Simplificado (Recomendado)
| Accion | Comando |
|--------|--------|
| Instalar TypeScript y demás dependencias | ` npm i -D typescript@5.9.3 @types/node ts-node nodemon rimraf` |
| Inicializar el archivo tsconfig.json ( Se puede configurar al gusto) | ` npx tsc --init --outDir dist/ --rootDir src ` |
| Crear archivo de configuración Nodemon - nodemon.json y pegar esto | `{"watch": ["src"],"ext": ".ts,.js","ignore": [],"exec": "npx ts-node ./src/app.ts"}` |
| Crear los mismos scripts de arriba | ` mismos scripts arriba` |

### Scripts para Armar el proyecto
| Accion | Comando |
|--------|--------|
| rimraf elimina archivos o carpetas de forma compatible en Wind, mac, lnx. se guarda en package.json |`npm install -D rimraf`|
| Elimina la carpeta dist y vuelve a compilar el proyecto TypeScript. (Se debe poner manualmente en el package.json) |` "build": "rimraf ./dist && tsc",`|
| Compila el proyecto y luego ejecuta la aplicación desde la carpeta dist. (Se debe poner manualmente en el package.json) |` "start": "npm run build && node dist/app.js"`|
