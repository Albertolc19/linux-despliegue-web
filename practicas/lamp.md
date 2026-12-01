# Práctica LAMP en Ubuntu Server

Resumen de mi práctica de Despliegue de Aplicaciones Web de segundo de DAW, reconstruido a partir de la memoria de la actividad. No incluye capturas originales, contraseñas ni datos del entorno de clase.

## Objetivo

Instalar un entorno LAMP (Linux, Apache, MySQL y PHP), conectar una aplicación PHP a MySQL y mostrar información de la base de datos en el navegador.

## Trabajo realizado

1. Instalación y comprobación de Apache, verificando que la página por defecto se carga en el navegador.
2. Instalación de MySQL y comprobación del acceso a su consola.
3. Instalación de PHP y sus módulos, comprobación de la versión y creación de una página PHP en el directorio web.
4. Creación de la base de datos `articulos` y de un usuario específico para la aplicación con permisos sobre dicha base de datos.
5. Creación de la tabla `libros`, inserción de registros y comprobación mediante consultas SELECT.
6. Desarrollo de una página PHP que muestra los libros en el navegador. Tras insertar más registros, comprobación de que la página refleja los cambios.
7. Creación de una tabla de autores y una segunda página PHP que muestra los resultados en una tabla HTML.

## Incidencias y aprendizaje

Durante la configuración hubo un error de acceso a MySQL por una contraseña incorrecta. La práctica incluye la comprobación posterior del acceso y la ejecución de consultas con el usuario de la aplicación.

Esta actividad permite entender cómo se relacionan el servidor web, el código PHP y la base de datos, así como la importancia de comprobar los servicios por separado y utilizar un usuario específico para la aplicación.

## Alcance

Laboratorio local de aprendizaje. No es una guía de configuración segura para producción. La memoria original se conserva de forma privada.
