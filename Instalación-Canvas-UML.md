Estas instrucciones te guiarán sobre cómo obtener una instancia lista para producción de Canvas UML y ponerla en funcionamiento para atender a tus usuarios.

## Requisitos previos
Suponemos que tienes conocimientos mínimos sobre configuración y administración de sitios web, específicamente sobre configuraciones de [Apache](http://httpd.apache.org/) y/o [Ruby on Rails](http://rubyonrails.org/) genéricos. También es útil tener un pequeño conocimiento práctico de [Git](http://git-scm.com/) y [Docker](http://www.postgresql.org/). Opcionalmente recomendamos el uso de alguna herramienta de administración de contenedores de Docker, como [Portainer](https://docs.portainer.io/start/install-ce?hsCtaTracking=a66b69bb-4970-46b7-bc31-cfc8022c7eb2%7C0d5be9a2-9dac-4ab1-9498-4b07566effd3)

En segundo lugar, este tutorial está dirigido a sistemas basados en POSIX (como Mac OS X y Linux). Este tutorial fue escrito y probado utilizando Ubuntu 20.04 LTS. Si tienes un sistema diferente, considera configurar un servidor o una máquina virtual que ejecute la última versión de [Ubuntu LTS](http://www.ubuntu.com/). Supondremos que ya lo has hecho o que estás familiarizado con estas partes de trabajo lo suficiente como para hacer las traducciones tú mismo.

Por último, Canvas UML requiere CPU y RAM. Si bien funcionará en configuraciones más pequeñas, recomendamos un servidor con al menos 8 GB de RAM y 8 hilos, especialmente si todo se ejecuta en un solo servidor.

## Instalación y configuración de Canvas
Para la instalación de Canvas, recomendamos seguir su [guía de instalación](https://github.com/instructure/canvas-lms/wiki/Production-Start).

Es importante mencionar algunos puntos para el correcto funcionamiento de Canvas UML con Canvas:
* PostgreSQL necesita usar codificación UTF8 para la base de datos de Canvas
* `dynamic_settings.yml` necesita tener una configuración de producción. Esto se puede hacer agregando lo siguiente al final del documento:
```
production:
  store:
    canvas:
      lti-keys:
        jwk-past.json: "REEMPLAZAR CON UN JWK VÁLIDO"
        jwk-present.json: "REEMPLAZAR CON UN JWK VÁLIDO"
        jwk-future.json: "REEMPLAZAR CON UN JWK VÁLIDO"
```
* `session_store.yml` necesita estar presente, y debe tener la opción `secure: true` habilitada

## Configuración de [LTIaaS](https://ltiaas.com/)
Para facilitar la autenticación con nuestro LMS y manejar el flujo de datos de manera más eficiente utilizamos LTIaaS. Es necesario crear una cuenta y configurarlo siguiendo su [guía de usuario](https://ltiaas.com/docs/account_setup/), así como la [guía de configuración de Canvas](https://ltiaas.com/docs/lms_setup/canvas_setup_json/)

## Instalación de [Java to UML](https://github.com/GrupoTumbado/java-to-uml)
Canvas UML utiliza Java to UML para analizar el código subido por los alumnos. Es necesario seguir su [guía de instalación](https://github.com/GrupoTumbado/java-to-uml/wiki/Instalaci%C3%B3n-Java-to-UML) para el correcto funcionamiento de esta aplicación.

## Instalación de Docker (Opcional)
Para nuestra guía utilizaremos Docker. Docker nos permite descargar imágenes de las diferentes bases de datos utilizadas por Canvas UML de manera sencilla. Si deseas no utilizar Docker será necesario que instales y configures las bases de datos de forma manual.

# Elige la configuración de tu servidor
Puedes elegir ejecutar Canvas UML en uno o varios servidores. Puedes instalar la base de datos en el mismo servidor en el que se aloja Canvas UML, o puedes instalarla por separado. Independientemente de lo que elijas, simplemente deberás asegurarte de que todas las partes puedan comunicarse entre ellas, estén donde estén.

Para los fines de este tutorial, nos referiremos al servidor (posiblemente uno de muchos) que ejecuta Canvas UML como appserver, mientras que nos referiremos al servidor que ejecuta tu base de datos como dbserver. Un nodo appserver puede alojar el sitio web, procesar trabajos automatizados o ambos.

# Instalación de las bases de datos
Utilizamos la siguiente configuración de Docker Compose para descargar y configurar nuestras bases de datos.
```
version: "3"
##############NETWORKS##############
networks:
  default:
    name: databases
    external: true
##############NETWORKS##############

services:
  mongo: #mongodb
    image: mongo
    container_name: mongo
    volumes:
      - /databases/data/mongodb:/data/db
    ports:
      - 27017:27017
    restart: always

  redis: #redis
    image: redis
    container_name: redis
    volumes:
      - /databases/data/redis:/data
    command: redis-server --save 20 1 --loglevel warning
    ports:
      - 6379:6379
    restart: always
```

# Obteniendo el código

Existen dos formas principales de obtener una copia de Canvas UML.

## Usando Git

Puedes instalar [Git](http://git-scm.com/) en Debian/Ubuntu ejecutando
```
sysadmin@appserver:~$ sudo apt-get install git-core
```

Una vez que tengas Git instalado en tu sistema, obtener la última versión del código de Canvas es tan sencillo como verificar el código del repositorio, de la siguiente manera:
```
sysadmin@appserver:~$ git clone https://github.com/GrupoTumbado/canvas-uml.git canvas-uml
```

## Usando un Zip

También puedes descargar un archivo tarball o un archivo zip.

- [Canvas UML Zip](https://github.com/GrupoTumbado/canvas-uml/archive/main.zip)

# Instalación del código

Necesitamos colocar el código de Canvas en la ubicación desde donde se ejecutará. En una máquina Unix, elegir algo como lo siguiente es una buena opción:
```
/var/canvas-uml
```

Toma tu zip o tu código verificado y asegúrate de mover el contenido a este directorio que has elegido, de manera que todos los directorios dentro del directorio canvas-uml (apps, .env, etc.) existan dentro de este nuevo directorio que elegiste.

Nos referiremos a _/var/canvas-uml_ (o el que hayas elegido) como la raíz de tu aplicación.

Como ejemplo:
```
sysadmin@appserver:~$ sudo mkdir -p /var/canvas-uml
sysadmin@appserver:~$ sudo chown -R sysadmin /var/canvas-uml
sysadmin@appserver:~$ cd canvas-uml
sysadmin@appserver:~/canvas$ cp -av . /var/canvas-uml
```

# Instalación de dependencias

## Dependencias externas

### Debian/Ubuntu

Instalación de Node.js y NPM:

```
$ curl -sL https://deb.nodesource.com/setup_16.x | sudo -E bash -
$ sudo apt-get install nodejs
$ sudo npm install -g npm@latest
```

Después de instalar Node.js es necesario instalar todas las dependencias de Node.

```
sysadmin@appserver:/var/canvas-uml$ npm install
```

# Configuración de Canvas UML

Canvas UML contiene un archivo de configuración de ejemplo. Es necesario copiar este archivo y modificar sus contenidos.
```
sysadmin@appserver:/var/canvas-uml$ cp .env.example .env
sysadmin@appserver:/var/canvas-uml$ nano .env
```

Asegúrate de llenar todos los campos con la información relevante.

# Compilación de Canvas UML

En este punto estamos listos para compilar Canvas UML por primera vez.
```
sysadmin@appserver:/var/canvas-uml$ npm run build
sysadmin@appserver:/var/canvas-uml$ nano .env
```

Asegúrate de llenar todos los campos con la información relevante.

# Ejecutando el código
Recomendamos utilizar PM2 para manejar de manera automática el servidor de Node:
```
sysadmin@appserver:/var/canvas-uml$ npm install pm2@latest -g
sysadmin@appserver:/var/canvas-uml$ pm2 start apps/dist/main
```