# Patron Adaptador
- se usa como capa o proteccion que adapta una dependencia de terceros
- objetivo desacoplar nuestra aplicación de la dependencia.
- El patrón Adapter permite utilizar una dependencia externa mediante una función intermediaria, evitando que nuestra aplicación dependa directamente de ella.


```javascript
import { obtenerUsuario } from 'libreria-externa'
// Adaptador
const obtenerNombre = () => {
    const usuario = obtenerUsuario()
    return usuario.nombre.toLowerCase()
}
// Aplicación
const nombre = obtenerNombre()
console.log(nombre)

```