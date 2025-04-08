
En el proyecto se seguirá la siguiente estrategia inicial:

```bash
|-routing
| |-routes
| |-loaders
| |-Router.jsx
| |-AppRouter.jsx
```

En la carpeta `routing` se separa toda la lógica del enrutado, se divide en los siguientes subdirectorios y archivos:

- ``routes/``: Cada archivo de ruta en este subdirectorio es un objeto que **configura los atributos de una ruta en particular**, como el `path`, el `element` y/o `loader`.

- `loaders/`: Cada archivo en este subdirectorio es una **función asíncrona que devuelve una promesa** antes de que se cargue un componente, **útil en vistas donde se carguen recursos de manera asíncrona**.

- `Router.jsx`: Este archivo **configura el enrutado de la app**, aquí se definen las jerarquías padre/hijo entre las rutas.

- ``AppRouter.jsx``: Este archivo define el router a utilizar, en este caso `Router.jsx`. **ESTE ARCHIVO NO DEBE MODIFICARSE**. 

Para poder captar mejor las funcionalidades, es recomendable consultar la documentación de [react-router](https://reactrouter.com/start/data/routing).

El contenido de este documento es susceptible a **ampliarse** y **modificarse** a medida que el proyecto crece. 