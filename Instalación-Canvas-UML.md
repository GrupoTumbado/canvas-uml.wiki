Estas instrucciones te guiarán sobre cómo obtener una instancia lista para producción de Canvas UML y ponerla en funcionamiento para atender a tus usuarios.

## Requisitos previos
Suponemos que tienes conocimientos mínimos sobre configuración y administración de sitios web, específicamente sobre configuraciones de [Apache](http://httpd.apache.org/) y/o [Ruby on Rails](http://rubyonrails.org/) genéricos. También es útil tener un pequeño conocimiento práctico de [Git](http://git-scm.com/), [Postgres](http://www.postgresql.org/) y [Passenger](http://www.modrails.com/).

En segundo lugar, este tutorial está dirigido a sistemas basados en POSIX (como Mac OS X y Linux). Este tutorial fue escrito y probado utilizando Ubuntu 20.04 LTS. Si tienes un sistema diferente, considera configurar un servidor o una máquina virtual que ejecute la última versión de [Ubuntu LTS](http://www.ubuntu.com/). Supondremos que ya lo has hecho o que estás familiarizado con estas partes de trabajo lo suficiente como para hacer las traducciones tú mismo.

Por último, Canvas UML requiere CPU y RAM. Si bien funcionará en configuraciones más pequeñas, recomendamos un servidor con al menos 8 GB de RAM y 8 hilos, especialmente si todo se ejecuta en un solo servidor.

# Elige la configuración de tu servidor
Puedes elegir ejecutar Canvas UML en uno o varios servidores. Puedes instalar la base de datos en el mismo servidor en el que se aloja Canvas UML, o puedes instalarla por separado. Independientemente de lo que elijas, simplemente deberás asegurarte de que todas las partes puedan comunicarse entre ellas, estén donde estén.

Para los fines de este tutorial, nos referiremos al servidor (posiblemente uno de muchos) que ejecuta Canvas UML como appserver, mientras que nos referiremos al servidor que ejecuta tu base de datos como dbserver. Un nodo appserver puede alojar el sitio web, procesar trabajos automatizados o ambos.

# Instalación y configuración de Canvas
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

