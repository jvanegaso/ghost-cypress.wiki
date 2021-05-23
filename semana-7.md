
# Código fuente y Ejecución de Escenarios:

Pasos para ejecutar:

* En Sistema Operativo Windows, debe tener instalado node.js 12.19.0
* Clonar el repositorio [cypress-ghost](https://github.com/jvanegaso/ghost-cypress/)
* Hacer checkout a la rama main `git checkout main`
* instalar dependencias con `npm install`
* Asegurarse de tener una instancia de ghost 3.42.5 corriendo en el sistema operativo
* La instancia de Ghost debe tener un usuario configurado
* En el proyecto, buscar el archivo `cypress\fixtures\config.json` y configurar con la información necesaria:

> ```javascript
> {
>   "urls": {
>     "3.3.0": "http://localhost:2368/ghost/",
>     "3.42.5": "http://localhost:2369/ghost/"
>   },
>   "usuario": "sebastian44van@gmail.com",
>   "clave": "LtWmSuuj9MhPTUW",
>   "nuevaClave": "LtWmSuuj9MhPTU1"
> }
> ```
> 1. En la propiedad `urls.3.42.5` configurar la información de la instancia de Ghost 3.42.5 que está corriendo en el SO
> 2. El `usuario` debe corresponder al usuario de Ghost
> 3. La propiedad `clave` corresponde a la clave del usuario de Ghost
> 4. La propiedad `nuevaClave` puede permanecer como está, ya que se usa como herramienta de control para volver a configurar la contraseña del usuario.

* Una vez finalice la configuración de los archivos y la instalación de dependencias puede ejecutar los escenarios con el comando:

> ```
> npm run test-pool
> ```

***


