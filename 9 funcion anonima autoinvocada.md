- Una función asíncrona autoinvocada sirve para ejecutar código asíncrono inmediatamente, sin tener que crear una función y luego llamarla por separado.

```typescript
// Funcion asincrona autoinvocada
(async() => {
    await main();
    console.log('Fin del propgrama');
})();


async function main() {
    console.log('name ejecutado');
}
```