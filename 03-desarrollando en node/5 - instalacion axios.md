# Axios 
- Axios es una librería de JavaScript que permite realizar peticiones HTTP para comunicarse con servidores y consumir APIs.

## Como instalar
1.- npm install axios            --> instala axios como dependencia
2.- import axios from 'axios';   --> importo axios en el archivo que quiero usar

## Ejemplo de uso Peticion Get:
``` javascript
const obtenerPokemon = async () => {

    const respuesta = await axios.get(
        'https://pokeapi.co/api/v2/pokemon/pikachu'
    );

    console.log(respuesta.data);
}

obtenerPokemon();
```
### Que sucede? 
1. axios.get() realiza una petición GET.
2. await espera la respuesta de la API.
3. respuesta almacena el resultado.
4. respuesta.data contiene los datos del Pokémon.