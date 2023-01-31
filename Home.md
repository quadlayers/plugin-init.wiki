# Introducción
Los archivos JavaScript deben ir en la carpeta packages.<br>
Los archivos PHP deben ir en la carpeta lib.<br>
Los archivos de configuración para cada una de las herramientas que se usan en el proyecto están en la raíz del proyecto y tienen en el nombre, el nombre de la herramienta

# Pasos para empezar el proyecto
## Opción 1
1. Hacer una copia de el proyecto que se quiera migrar y dejarlo en una carpeta aparte.
1. Borrar todos los archivos y carpetas del proyecto que se quiera migrar.
1. Copiar todos los archivos de plugin-init al proyecto.
1. Comenzar a mover los archivos de la copia al proyecto:
    1. Archivos JavaScript a la carpeta _packages_.
    1. Archivos PHP a la carpeta lib (previamente eliminar los archivos existentes).
    1. Mover el archivo con el nombre del plugin a la raíz y darle el formato y estilo de plugin-init.php (Load composer autoload, Load vendor_packages packages, Load plugin classes).
    1. El primer archivo que se invoca desde el archivo raíz al que está en la carpeta lib debe llamarse class-plugin y la clase se debe llamar Plugin, no el nombre del plugin abreviado.
    1. Eliminar plugin-init.php
    1. Cambiar las ocurrencias:
        1. Reemplazar plugin-init por text-domain del plugin
        1. Reemplazar Plugin Init por nombre del plugin
    1. Mover los archivos de la copia al proyecto de la carpeta languages.
1. Cambiar los nombres de los archivos PHP a classmap (class-plugin.php) y que coincidan con el nombre de la clase.
1. Implementar librerías de composer
    1. Crear carpeta vendor_packages con todos los archivos de instanciación y sus configs
    1. Implementar widget news
    1. Implementar suggestions
        1. Cambiar la url del menú al nuevo suggestions ( admin_url( 'admin.php?page=wc-settings_suggestions' ) )
    1. Implementar i18n map
    1. Implementar plugin table links
    1. Implementar promote



## Opción 2
1. Reemplazar plugin-init por text-domain del plugin
1. Reemplazar Plugin Init por nombre del plugin
1. Reemplazar el namespace PluginInit en composer.json *Este namespace no existe si se utiliza classmap
1. Modificar archivo archivo inicial del plugin 
    1. Agregar require del composer autoload require_once __DIR__ ./vendor/autoload.php
    1. Agregar require en el archivo principal del plugin require_once __DIR__ ./lib/class-plugin.php
1. Mover archivos php
    1. Mover todos los archivos php a la carpeta lib
    1. Identificar clase inicial del plugin ej class-wcccm.php o Load.php y renombrar a class-plugin.php con las correspondientes modificaciones que require el autoload
        1. Namespace
        1. Renombrar clase a Plugin
        1. Chequear instanciación
    1. Comando npm run setup:php para instalar todas las dependencias del proyecto
    1. Comando npm run start:php para comenzar el desarrollo con php *composer trabaja con classmap, cada vez que se mueve un archivo es necesario hacer npm run start:php para que se actualice el mapa de clases
1. Implementar composer autoload
    1. Eliminar autoload si existe
    1. Eliminar todos los require e include de archivos del plugin que sean de clases
    1. Revisar si las clases se instancian en el mismo archivo. (new ClassXX() o ClassXX::instance() al final del archivo) . En este caso hay que llevar la instanciacion al lugar donde esta el include o el require
    1. Renombrar todos los archivos segun el estandar de wordpress class-xx-xxx class Xx_Xxx 
    1. Renombrar todas las clases
1. Implementar librerías de composer
    1. Crear carpeta vendor_packages con todos los archivos de instanciación y sus configs
    1. Implementar widget news
    1. Implementar suggestions
        1. Cambiar la url del menú al nuevo suggestions ( admin_url( 'admin.php?page=wc-settings_suggestions' ) )
    1. Implementar i18n map
    1. Implementar plugin table links
    1. Implementar promote
1. Mover archivos js
    1. Renombrar .developer a packages
    1. Comando npm run setup:js para instalar todas las dependencias del proyecto
    1. Comando npm run start:js para comenzar el desarrollo con js
    1. Verificar la ruta de los archivos js en php
    1. Chequear webpack del plugin y comparar contra plugin-init

# Carpetas
### bin:
Carpeta con archivos js que se ejecutan desde package.json.
### composer:
Aquí se almacenan los archivos de configuración de las dependencias de composer.
### languages:
Aquí se almacenan los archivos relacionados a las traducciones del plugin.
### lib:
Aquí se deben almacenar todos los archivos PHP del plugin.
### packages:
Aquí se deben almacenar todos los archivos JavaScript del plugin.

# Empezar a programar (comandos)
## Autoload y convenciones
**Classmap** en el autoload de composer. Mas info:<br>
[PHP Coding Standards | WordPress](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/#:~:text=Top%20%E2%86%91-,Naming%20Conventions,be%20unambiguous%20and%20self%2Ddocumenting.)<br>
[WordPress Plugin i18n, Webpack, and Composer](https://developer.wordpress.com/2022/01/06/wordpress-plugin-i18n-webpack-and-composer/).<br>
[Jetpack-composer](https://packagist.org/packages/automattic/jetpack-composer-plugin)<br>

### El archivo inicial del plugin debe tener las siguientes características:
1. Comentario con información para WordPress.
1. `if ( ! defined( 'ABSPATH' ) ) { die( '-1' ); }`
1. Definicion de constantes globales
1. `require_once __DIR__ . '/vendor/autoload.php';`
1. Cargar las librerías de la carpeta vendor_packages.
1. `require_once __DIR__ . '/lib/class-plugin.php';`: Primer archivo del plugin, la clase se debe llamar Plugin.

### Nombres de archivos: 
1. Si es una clase: class-nombre-clase.php y la clase debe estar en snake_case con CamelCase: Nombre_Clase.
1. Si no contiene una clase no hay convención: nombre.php

### Instanciación de clases: 
Las clases no deben instanciarse en el mismo archivo en el que se definen. solo la clase inicial Plugin, las demás deben llamarse e instanciarse con new en el lugar en el que se necesita.<br>**Recomendación:** Validar que los namespace de las clases estén bien nombradas para que pueda funcionar bien.

### Prettier
Para **ejecutar prettier en todo el proyecto**: `npx prettier -w .` El `.` significa que lo ejecuta en todo el proyecto, pero como hay un archivo que se llama _.prettierignore_ donde están los archivos y carpetas donde nunca debe ejecutarse, se va a ejecutar en las demás carpetas y archivos.<br>

## Comandos
Los sub-comandos se pueden ejecutar sin ejecutar el comando general.

## Comandos básicos (`npm run ……`)
* `setup`: Elimina las dependencias de npm y composer viejas e instala las indicadas en sus respectivos packages. Tambien existen dos subcomandos:
    * `setup:js`: Solo instala las dependencias de npm, husky y playwright.
    * `setup:php`: Solo instala las dependencias de composer.
* `start`: Ejecuta los siguientes subcomandos:
    * `start:js`: Elimina la carpeta build si existe y ejecuta wp-scripts start.
    * `start:php`: Instala las dependencias de composer y crea el autoload para desarrollo.
* `phpcs:report:csv` / `phpcs:report:txt`: Crea el reporte de phpcs según el formato especificado.
* `php ./vendor/bin/phpcbf ./lib`: para solucionar los problemas marcados con una x en el reporte de los archivos PHP que están en la carpeta lib.

## Construyendo el plugin
* `build`: ejecuta los sub-comandos:
    * `build:js`: Elimina la carpeta build si existe y ejecuta wp-scripts build.
    * `build:php`: Instala las dependencias de composer sin las de desarrollo y crea el autoload optimizado.
* `build:plugin`: Elimina si existe ya una carpeta con el plugin y ejecuta el comando build y crea la carpeta con el nombre del plugin y todo el contenido necesario para que funcione.
* `build:plugin:zip`: Elimina si existe un zip con el plugin y ejecuta el comando build, crea la carpeta del plugin, hace el zip de esa carpeta y elimina la carpeta.

## Comandos de testeo
* `test`: Ejecuta los sub-comandos:
    * `test:unit`: Ejecuta los sub-comandos:
    * `test:unit:php`: ejecuta los tests de phpunit.
    * `test:unit:js`: ejecuta los tests de js con jest.
    * `test:e2e`: ejecuta el comando docker start y los tests de playwright.
* `docker`: Se usa la librería wp-env para ejecutar docker con el plugin que se está programando, la configuración está en wp-env.json y se debe ejecutar con una de las siguientes opciones:
    * `start`: Arranca los contenedores necesarios de docker. previamente a esto debe tener docker desktop abierto.
    * `stop`: Pausa los contenedores de docker.
    * `destroy`: Elimina los contenedores de docker.
    * Para ingresar al wordpress instalado al ejecutar el comando start figuran los links para ingresar, luego las credenciales para la administración son: 
        * Usuario: admin
        * Contraseña: password
    * Credenciales para la base de datos:
        * Usuario: root
        * Contraseña: password

## Comandos de actualización
* `update`: Ejecuta los sub-comandos:
    * `update:js`: ejecuta npm update.
    * `update:php`: ejecuta composer update.

## Comandos de limpieza de archivos y carpetas
* `clean`: ejecuta los siguientes sub-comandos:
    * `clean:js`: elimina todo lo relacionado a javascript que se crea con el comando setup y start.
    * `clean:php`: elimina todo lo relacionado a php que se crea con el comando setup y también el phpcs_error.
    * `delete:plugin:zip`: Elimina el archivo zip del plugin generado.

Luego hay muchos comandos que no hace falta detallar, su nombre dice que es lo que hace:
* `delete:build`
* `delete:lock:js`
* `delete:lock:php`
* `delete:lock`
* `delete:dependencies:js`
* `delete:dependencies:php`
* `delete:dependencies`
* `delete:plugin`: Elimina la carpeta generada por el comando build:plugin.
* `delete:plugin`:zip: Elimina el zip generado por el comando build:plugin:zip.
* `delete:phpcs_error`
* `delete:playwright`

## Uso de GIT

**NOTA:** El primer commit luego de hacer la refactorización puede contener muchos archivos y puede que de errores. Si no se pueden arreglar, una forma de forzar a que se haga es hacer el commit con la bandera **--no-verify**.

### Al usar Husky:
* Antes de hacer un commit se ejecutará linter y prettier.
* Antes de hacer un push se ejecutan los test:
    * Instala por si quedó alguna dependencia pendiente de playwright.
    * Corre el comando `npm run test`.
    * Ejecuta los test de phpunit.
Una vez se termina de programar estos son los pasos para hacer el commit y hacer un push en la rama de desarrollo:
* `git add -A`: Agregar cambios a staged.
* `git commit -am ”Mensaje del commit”`: Esto hace el commit agregando los cambios a staged si quedó alguno. 
* Se puede deshacer el último commit con: `git reset HEAD~`
* Luego para hacer el push:  `git push -u origin nombreBranch` (la -u es para que si la branch está solo en local se copie al remoto).

Para ejecutar un push o un commit sin ejecutar husky agregar el argumento `--no-verify`.

## Tests
### E2E
Para los tests E2E se usa la herramienta Playwright.<br>
Se recomienda bajar la extensión para VS Code [Playwright Test for VSCode](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright), con esta extención se puede:
* Ver los tests desde la pestaña de pruebas del menú lateral, debugear los tests y ejecutarlos.
* En la parte inferior de este menú, con la opción: Pick locator se puede seleccionar un elemento de lo que se está viendo en el navegador.
* También está la función Record at cursor para ir haciendo lo que debería hacer el test y a la par se va escribiendo en el test lo que se está haciendo.
* Todas estas funciones y más están en la documentación de la extensión, son muy útiles.

Los tests E2E deben ir en la **carpeta tests** de la raíz del proyecto y deben finalizar con _.spec.js_<br>
La **configuración **de Playwright se encuentra en playwright.config.js en la raíz del proyecto.
Una vez ejecutado el comando `npm run test:e2e`: Va a ejecutar la imagen de docker, si ya está funcionando no va a arrancar otra, simplemente omite el paso y luego ejecutará los tests. <br>
En caso de que los **tests hayan ido bien** el proceso se termina y figura un mensaje de que todo fue bien. <br>
En el caso de que **haya habido algún error**, el proceso no se termina y queda ejecutando un reporte para visualizar en el navegador donde muestra los resultados y donde fallo el test.<br>
**Si no funciona docker**: Reemplazar los links de los tests por el link al proyecto donde esté, ya sea por wamp o xampp, y para ejecutar los tests se debe ejecutar directo playwright con: npx playwright test

### Unitarios
Para **JavaScript** se usa la herramienta Jest, el archivo de configuración es jest.config.js en la raíz del proyecto y deben almacenarse junto a cada componente que se desea testear.

Para **PHP** se usa la herramienta PHPUnit, los tests se guardan dentro de la carpeta phpunit en la raíz del proyecto.

## Integración con librerías comunes
Para unificar elementos en los plugins se usan las siguientes librerías pertenecientes a QuadLayers, estas se instalan con composer y la configuración de cada una se debe ubicar dentro de la carpeta vendor_packages y se debe invocar desde nombre-plugin.php con require_once (ej: `require_once __DIR__ . '/vendor_packages/wp-i18n-map.php';` ):
### quadlayers/wp-plugin-table-links
Agregar descripción
### quadlayers/wp-plugin-suggestions
Tener en cuenta que el link a la página de suggestions es:  `admin_url( 'admin.php?page=wc-settings_suggestions' )`
### quadlayers/wp-notice-plugin-required
Agregar descripción
### quadlayers/wp-license-client
Agregar descripción
### quadlayers/wp-dashboard-widget-news
Agregar descripción
### quadlayers/wp-notice-plugin-promote
Agregar descripción

## Herramientas usadas en el proyecto
### Editor
#### VScode:
[Link a la documentación](https://code.visualstudio.com/docs/getstarted/settings)<br>
Configuración ideal para el uso de VScode para programar. Incluye las configuraciones para phpcs y phpcbf, exclusión de carpetas en las búsquedas y otros detalles importantes.<br>
_Configuración_: carpeta ./.vscode

#### EditorConfig:
[Link a la documentación](https://editorconfig.org/)<br>
El proyecto EditorConfig consta de un formato de archivo para definir estilos de codificación y una colección de complementos de editor de texto que permiten a los editores leer el formato de archivo y adherirse a los estilos definidos.<br>
_Configuración_: ./.editorconfig

### Formato
#### EsLint:
[Link a la documentación](https://eslint.org/)<br>
Analiza estáticamente el código para encontrar problemas.<br>
_Configuración_: ./.eslintrc.json y ./.eslingignore
#### LintStage:
[Link a la documentación](https://github.com/okonet/lint-staged)<br>
Ejecuta los linters especificados solo en los archivos que están en stage de git y no para todo el proyecto.<br>
_Configuración_: ./.lintstagedrc
#### Prettier:
[Link a la documentación](https://prettier.io/)<br>
Formateador de código<br>
_Configuración_: ./.prettierrc.js y ./.prettierignore
#### StyleLint:
[Link a la documentación](https://stylelint.io/)<br>
Un poderoso y moderno linter que te ayuda a evitar errores y hacer cumplir las convenciones en tus estilos.<br>
_Configuración_: ./.stylelintrc.json
#### PHPcs:
[Link a la documentación](https://github.com/woocommerce/woocommerce-sniffs)<br>
Se instala como dependencia de composer, no hace falta tenerlo instalado en la computadora.<br>
_Configuración_: ./phpcs.xml
### Testing
#### PHPUnit:
[Link a la documentación](https://phpunit.de/)<br>
Tests de php que se usan con la herramienta PHPUnit. El comando test:unit:php ejecuta los tests que se encuentren en la carpeta.<br>
_Carpeta de tests_: ./phpunit
#### Playwright:
[Link a la documentación](https://playwright.dev/)<br>
Tests e2e. El comando test:e2e ejecuta los tests que se encuentren en la carpeta.<br>
_Carpeta de tests_: ./tests<br>
_Configuración_: ./playwright.config.js
#### Jest:
[Link a la documentación](https://jestjs.io/)<br>
Tests unitarios de JavaScript. Revisará la carpeta packages y ejecutará los archivos *.test.js<br>
_Configuración_: ./jest.config.js
#### wp-env:
[Link a la documentación](https://www.npmjs.com/package/@wordpress/env)<br>
Entorno docker para hacer pruebas del plugin.<br>
_Configuración_: ./.wp-env.json

### Desarrollo
#### Webpack:
[Link a la documentación](https://webpack.js.org/) <br>
Crea internamente un gráfico de dependencia a partir de uno o más puntos de entrada y luego combina todos los módulos que su proyecto necesita en uno o más paquetes, que son activos estáticos desde los que servir su contenido. <br>
_Configuración_: ./webpack.config.js
#### Composer:
[Link a la documentación](https://getcomposer.org/) <br>
Manejador de dependencias para PHP <br>
_Configuración_: ./composer.json
### Repositorio
#### Husky:
[Link a la documentación](https://typicode.github.io/husky/#/) <br>
Permite ejecutar comandos antes de hacer el commit y antes de hacer el push. Están explicados donde se explica el uso de GIT.  <br>
_Configuración_: carpeta ./.husky