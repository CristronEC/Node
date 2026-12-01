### Filesystem
- es un modulo que ya viene en node
- Es el módulo de Node.js que permite interactuar con los archivos y carpetas de tu computadora.
- todo lo relacionado a archivos pasa por fs (eliminar, guardar, modificar)
- Ofrece operaciones síncronas y asíncronas


#### readFileSync(archivo, opciones) - lee archivos del sistema
```javascript
const fs = require('fs'); //llama a filesystem (const fs puede tener cualquiernombre)
const data = fs.readFileSync('README.md', 'utf-8'); //metodo de fs que ayuda a leer el archivo, en data se almacena todo el texto
console.log(data);//muestro en consola el archivo
```

#### ejemplo de uso (cambio react por angular)
```javascript 
const fs = require('fs');
const data = fs.readFileSync('README.md', 'utf-8'); //leo
const newData = data.replace(/React/ig, 'Angular');// modifico uso metodo replace de string
fs.writeFileSync('README-angular.md', newData);// escribimos uno nuevo - crea un nuevo archivo. 
```

#### ejemplo de uso de Guardado de archivo
```javascript
fs.writeFileSync(`outputs/tabla-5.txt`, messageExit)
```