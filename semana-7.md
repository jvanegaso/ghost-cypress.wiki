
# Entrega Semana 7

## Issues de la entrega
Los Hallazgos se reportan en la siguiente wiki:
[Hallazgos o Issues de la semana 7](hallazgos-semana-7)


***


## Código fuente y pasos para ejecutar

### Pasos para ejecutar:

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

## Descripción de la estrategia

Se implementó un único proyecto de Cypress, con escenarios cargados de forma dinámica a partir de archivos que los especifican.

Cada escenario debe tener una propiedad type que corresponde a 2 tipos principales `apriori` o `mixed`.

Los escenarios tipo `apriori` funcionan con datos quemados en el objeto, por lo que el origen de datos surge de la experiencia del equipo de QA, o de validaciones particulares que se quieran aplicar. A continuación se describe un ejemplo de escenario `apriori`:

```javascript
{
      type: 'apriori',
      description: 'should show error message whether full name and email are both empty',
      fields: {
        fullName: '',
        email: ''
      },
      oracles: {
        buttonText: 'Retry',
        nameMsg: 'Please enter a name.',
        mailMsg: 'Please supply a valid email address'
      }
},
```
Como se puede ver, el tipo indica que los valores estarán presentes en el escenario en sí mismo. Cada objeto tiene la descripción, los campos que se van a probar en el escenario y los oráculos de prueba, es decir, los resultados esperados una vez se han llenado los campos y se dispara una funcionalidad de la aplicación, como el evento click de un botón.

Los escenarios de tipo `mixed` sirven para construir escenarios en los que los valores de los campos que se probarán son dinámicos y puede corresponder a 4 sub tipos: `apriori`, `dynamic`, `fixture` y `random-pool`. A continuación se describen los diferentes sub tipos de los escenarios mixtos:

| Tipo            | Descripción                                                                                                                                                                                                                                                                             | Ejemplo                                                                                                                                                                                                                                                                                                                                                                                                                       |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `apriori`     | Indica que el valor del objeto está quemado en el código del escenario mismo.                                                                                                                                                                                                           | ` newPass: {  type: 'apriori',  value: 'password123' } `                                                                                                                                                                                                                                                                                                                                   |
| `dynamic`     | Indica que el valor del campo se obtendrá de forma aleatoria utilizando la librería faker.js. En este caso es necesario especificar el método que se va a utilizar de faker. También se puede especificar un conjunto de argumentos para el método, pero los argumentos son opcionales. |  Este objeto invocará al método `faker.internet.email()` para obtener un dato aleatorio ` slug: {  type: 'dynamic',  command: 'internet.email' } `.   Mientras que este objeto invocará al método `faker.datatype.string(200)`, pasándole como parámetro 200 ` fullName: {  type: 'dynamic',  command: 'datatype.string',  args: [200] } ` |
| `fixture`     | Indica que se utilizará una propiedad descrita en el archivo de configuración cypress\\fixtures\\config.json                                                                                                                                                                            | Este objeto obtiene la propiedad `usuario` del fixture de configuración: `email: {  type: 'fixture',  prop: 'usuario', } `                                                                                                                                                                                                                                                       |
| `random-pool` | Sirve para obtener un valor aleatorio de un conjunto de datos aleatorios pregardos, los archivos se descargan utilizando la herramienta mockaroo.com                                                                                                                                    | Este objeto obtiene la propiedad "naugthy" de un objeto con el mismo nombre, generado de forma aleatoria y configurado en el archivo `src\\dynamic-data-helper.js` ` fullName: {  type: 'random-pool',  origin: 'naugthy',  prop: 'naugthy' } `                                                                                                                                |

De esta forma es posible utitilizar los 3 tipos de orígenes de datos de prueba:

| Tipo de estrategia                        | Tipo de Escenario | Tipo de Objeto              |
| ----------------------------------------- | ----------------- | --------------------------- |
| apriori                                   | apriori           | empty / apriori             |
| pool de datos (pseudo) aleatorio dinámico | mixed             | fixed, apriori, random-pool |
| aleatorio                                 | mixed             | dynamic                     |


***

## Distribución detallada de escenarios de prueba y estrategia utilizada:

| Id | Funcionalidad    | Estrategia                                | Escenario                                           | spec                                                                  |
| -- | ---------------- | ----------------------------------------- | --------------------------------------------------- | --------------------------------------------------------------------- |
| 1  | Inicio de Sesión | Pool de datos a-priori                    | Campos vacíos                                       | cypress\\integration\\ghost\\user-management\\authentication-spec.js  |
| 2  | Inicio de Sesión | Escenario aleatorio.                      | Usuario vacío, clave llena                          | cypress\\integration\\ghost\\user-management\\authentication-spec.js  |
| 3  | Inicio de Sesión | Escenario aleatorio.                      | usuario lleno, clave vacía                          | cypress\\integration\\ghost\\user-management\\authentication-spec.js  |
| 4  | Inicio de Sesión | Escenario aleatorio.                      | email con más de 192 caracteres                     | cypress\\integration\\ghost\\user-management\\authentication-spec.js  |
| 5  | Inicio de Sesión | Escenario aleatorio.                      | password con más de 60 caracteres                   | cypress\\integration\\ghost\\user-management\\authentication-spec.js  |
| 6  | Inicio de Sesión | Pool de datos (pseudo) aleatorio dinámico | caracteres especiales                               | cypress\\integration\\ghost\\user-management\\authentication-spec.js  |
| 7  | Inicio de Sesión | Pool de datos a-priori                    | Datos correctos                                     | cypress\\integration\\ghost\\user-management\\authentication-spec.js  |
| 8  | Inicio de Sesión | Pool de datos a-priori                    | Intetar regresar al site si la sesión se ha cerrado | cypress\\integration\\ghost\\user-management\\authentication-spec.js  |
| 9  | cambio de clave  | Pool de datos a-priori                    | claves vacías                                       | cypress\\integration\\ghost\\user-management\\password-manage-spec.js |
| 10 | cambio de clave  | Escenario aleatorio.                      | claves diferentes                                   | cypress\\integration\\ghost\\user-management\\password-manage-spec.js |
| 11 | cambio de clave  | Pool de datos a-priori                    | clave insegura (1)                                  | cypress\\integration\\ghost\\user-management\\password-manage-spec.js |
| 12 | cambio de clave  | Escenario aleatorio.                      | nueva clave con menos de 10 caracteres              | cypress\\integration\\ghost\\user-management\\password-manage-spec.js |
| 13 | cambio de clave  | Pool de datos a-priori                    | claves inseguras (2)                                | cypress\\integration\\ghost\\user-management\\password-manage-spec.js |
| 14 | cambio de clave  | Pool de datos a-priori                    | clave anterior correcta y nueva clave correcta      | cypress\\integration\\ghost\\user-management\\password-manage-spec.js |
| 15 | cambio de bio    | Pool de datos a-priori                    | nombre vacío                                        | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 16 | cambio de bio    | Escenario aleatorio.                      | nombre con más de 91 caracteres                     | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 17 | cambio de bio    | Pool de datos (pseudo) aleatorio dinámico | nombre con inyección de caracteres                  | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 18 | cambio de bio    | Pool de datos (pseudo) aleatorio dinámico | email incorrecto                                    | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 19 | cambio de bio    | Pool de datos (pseudo) aleatorio dinámico | cambiar nombre de la persona                        | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 20 | cambio de bio    | Pool de datos a-priori                    | slug debe guardar bien                              | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 21 | cambio de bio    | Pool de datos (pseudo) aleatorio dinámico | slug con emojis                                     | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 22 | cambio de bio    | Escenario aleatorio.                      | slug como correo                                    | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 23 | cambio de bio    | Pool de datos a-priori                    | website incorrecto                                  | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 24 | cambio de bio    | Pool de datos a-priori                    | website incorrecto con emojis                       | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 25 | cambio de bio    | Pool de datos a-priori                    | website como correo                                 | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 26 | cambio de bio    | Pool de datos a-priori                    | website vacio                                       | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 27 | cambio de bio    | Pool de datos (pseudo) aleatorio dinámico | website naughty                                     | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 28 | cambio de bio    | Escenario aleatorio.                      | website correcta                                    | cypress\\integration\\ghost\\user-management\\bio-spec.js             |
| 29 | cambio de clave  | Pool de datos a-priori                    | cambio de clave adecuada                            | cypress\\integration\\ghost\\user-management\\update-password-spec.js |
| 30 | cambio de clave  | Pool de datos a-priori                    | no permite ingresar con la clave anterior           | cypress\\integration\\ghost\\user-management\\update-password-spec.js |
| 31 | header injection  | Pool de datos a-priori                    | Campos vacíos           | cypress\\integration\\ghost\\injection\\header-injection-spec.js |
| 32 | invitar personas| Pool de datos a-priori                    | Campos vacíos           | cypress\\integration\\ghost\\staff\\invite-spec.js |
| 33 | lab acceso| Pool de datos a-priori                    | Seleccionar solo miembros           | cypress\\integration\\ghost\\staff\\lab-access-spec.js |
| 34 | lab correo| Pool de datos a-priori                    | Campo vacío| cypress\\integration\\ghost\\staff\\lab-email-spec.js |
| 35 | lab stripe| Pool de datos a-priori                    | Un solo valor| cypress\\integration\\ghost\\staff\\lab-stripe-spec.js |
| 36 | lab stripe| Pool de datos a-dynamic| Valor email faker| cypress\\integration\\ghost\\staff\\lab-stripe-spec.js |
| 37 | lab stripe| Pool de datos a-mixed| Valor mayor de 150 caracteres| cypress\\integration\\ghost\\staff\\lab-stripe-spec.js |
| 38 | lab suscripción| Pool de datos a-priori| Campo vacío| cypress\\integration\\ghost\\staff\\lab-suscription-spec.js |
| 39 | Crear páginas  | Pool de datos a-priori                    | Titulo de página sin caracteres           | cypress\\integration\\ghost\\pages\\pages-create-spec.js |
| 40 | Crear páginas  | Pool de datos (pseudo) aleatorio dinámico                    | Titulo de página con mas de 50 caracteres          | cypress\\integration\\ghost\\pages\\pages-create-spec.js  |
| 41 | Publicar página  | Pool de datos a-priori                    | Creación de página, publicación de contenido           | cypress\\integration\\ghost\\pages\\pages-create-spec.js |
| 42 | Despublicar página  | Pool de datos a-priori                    | Creación de página, despublicar contenido           | cypress\\integration\\ghost\\pages\\pages-unpublish-spec.js |
| 43 | Borrar página  | Pool de datos a-priori                    | Creación de página, borrado de página           | cypress\\integration\\ghost\\pages\\pages-delete-spec.js |
| 44 | General - Social account  | Pool de datos a-priori                    | url facebook llena, url twitter lleno           | cypress\\integration\\ghost\\general\\general-social-spec.js |
| 45 | General - Social account  | Pool de datos a-priori                    | url facebook llena, url twitter vacio           | cypress\\integration\\ghost\\general\\general-social-spec.js |
| 46 | General - Social account  | Pool de datos (pseudo) aleatorio dinámico                  | url facebook vacio, url twitter lleno          | cypress\\integration\\ghost\\general\\general-social-spec.js |
| 47 | General - Social account  | Pool de datos (pseudo) aleatorio dinámico                   | url facebook vacio, url twitter vacio           | cypress\\integration\\ghost\\general\\general-social-spec.js |
| 48 | General - Social account  | Pool de datos (pseudo) aleatorio dinámico             | url facebook >= 100 caracteres           | cypress\\integration\\ghost\\general\\general-social-spec.js |
| 49 | General - Advanced settings  | Pool de datos a-priori                    | metadata vacio, descripción vacia          | cypress\\integration\\ghost\\general\\general-metadata-spec.js |
| 50 | General - Advanced settings  | Escenario aleatorio.                   | metadata lleno, descripción vacia          | cypress\\integration\\ghost\\general\\general-metadata-spec.js |
| 51 | General - Advanced settings  | Escenario aleatorio.                    | metadata llena, descripción vacia           | cypress\\integration\\ghost\\general\\general-metadata-spec.js |
| 52 | General - Advanced settings  | Pool de datos (pseudo) aleatorio dinámico                   | metadata > 60 caracteres           | cypress\\integration\\ghost\\general\\general-metadata-spec.js |
| 53 | General - Advanced settings  | Pool de datos (pseudo) aleatorio dinámico                  | descripción > 60 caracteres           | cypress\\integration\\ghost\\general\\general-metadata-spec.js |
| 54 | Creación de tags  | Pool de datos a-priori                  | tag con nombre vacío           | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 55 | Creación de tags  | Pool de datos a-priori                  | tag con nombre con caracteres  especiales          | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 56 | Creación de tags  | Pool de datos a-priori                  | tag con nombre solo caracteres string válidos          | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 57 | Creación de tags  | Escenario aleatorio.                | tag con nombre aleatorio         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 58 | Creación de tags  | Pool de datos a-priori                  | tag con nombre válido e identificador de color inexistente          | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 59 | Creación de tags  | Pool de datos a-priori                  | tag con nombre válido e identificador de color vàlido          | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 60 | Creación de tags  | Pool de datos a-priori                  | tag con nombre válido e identificador de color vàlido  y valor en la descripción         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 61 | Creación de tags  | Escenario aleatorio                  | tag con nombre y valor en la descripción generados aleatoriamente.         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 62 | Creación de tags  | Pool de datos (pseudo) aleatorio dinámico                 | tag con nombre y valor en la descripción generados aleatoriamente.         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 63 | Creación de tags  | Pool de datos a-priori                 | tag con nombre y valor en el campo slug .         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 64 | Creación de tags  | Pool de datos a-priori                 | tag con nombre y valor en el campo slug numérico.         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 65 | Creación de tags  | Pool de datos a-priori                 | tag con nombre y valor en el campo slug numèrico y caracteres especiales .         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 66 | Creación de tags  | Pool de datos a-priori                 | tag con nombre , color , slug y descripción.         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 67 | Creación de tags  | Pool de datos a-priori                 | tag con  valores de sentencias sql para el nombre         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 68 | Creación de tags  | Pool de datos a-priori                 | tag con nombre con inicio de caracter ','.         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 69 | Creación de post  | Pool de datos a-priori                 | título y post con valores válidos         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 70 | Creación de tags  | Pool de datos a-priori                 | título y descripciones vacios         | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 71 | Creación de tags  | Pool de datos a-priori                 | título del post numèrico        | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 72 | Creación de tags  | Pool de datos a-priori                 | título del post con caracteres especiales        | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |
| 73 | Creación de tags  | Pool de datos a-priori                 | título del post con sentecias sql        | cypress\\integration\\ghost\\tags\\tags-manage-v2-spec.js |