
| Acción | Comando |
|--------|--------|
| permite peticiones sin bloquear, ejecuta tareas asincronas | `libuv` |
| node package manager | `npm` |
| node package execute ejecuta ciertos paquetes sin instalarlos globalmente en el equipo | `npx` |
| Ejecuta node en la terminal, ctrl + C para salir de node | `node` |
| abre el archivo y lo ejecuta (debe estar en la ruta de la carpeta) | `node nombre_archivo` |
| Coordina la ejecución de tareas pendientes. | `event loop` |
| inicializar un proyecto de Node.js, crea el archivo package.json, donde se guarda la información y configuración del proyecto. | `npm init -y` |
| npm lee el package.json, instala las dependencias y las guarda en node_modules/. | `npm install` |



#### Como iniciar un proyecto en Node
- npm init -y
- Se crea la carpeta .json
- Si necesito alguna libreria instalo con npm install pg
- Se crea automaticamente el node_modules que contiene la libreria
- consumo la libreria ejm, import express from "express";