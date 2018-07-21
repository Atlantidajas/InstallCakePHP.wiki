# Instalación


## Requisitos Cake 3.6

* HTTP Server.
* PHP 5.6.0 or greater
* mbstring PHP extension
* intl PHP extension
* simplexml PHP extension

## Configuraciones de esta instalación.

* HTTP Server. (Apache). (Utilizo Apache, por la posibilidad de los .htaccess)
* PHP 7.0
* mbstring PHP extension
* intl PHP extension
* simplexml PHP extension

## Instalación Cake si tenemos definido Visual Compouser de forma global.

* Nos ubicamos dentro del directorio donde deseamos crear la app. (Ejemplo cd /var/www/html)
1. > `sudo apt-get install zip unzip php7.0-zip`(Es un descompresor).
1. > `composer create-project --prefer-dist cakephp/app nombreAplicación`

## Una vez instalado vamos a la barra de direcciones de nuestro navegador.
> * `locahost:8080/nombreAplicación`

## Crear una base de datos, usuario.
(Esta será la que asociemos a nuestra APP)


> 1. `mysql -u root -p;` (Accedo por consola)
> 1. `CREATE DATABASE nombreBaseDatos;` (Crear base datos)

## Asociar Base datos a la APP.

1. Nos dirigimos a nuestro directorio config
1. Editamos el archivo app.php
1. Introducimos en el array Datasource (Aunque hay más valores en este array, solo modificar estos)
> `'username' => 'nombreUsusarioBaseDatos',`
> `'password' => 'ContraseñaBaseDatos',`
> `'database' => 'nombreBaseDatos',`

## Instaslación Sqlite.

1. `sudo apt-get install php7.0-sqlite`
1. `sudo service apache2 restart`

## Descripción de los directorio CAKE PHP

* bin ( Archivos ejecutables de la consola Cake PHP )
* config ( Archivos configuración Frameword por ejemplo conexión sb )
* logs ( Archivos de registro de nuestra aplicación )
* plugins ( Los plugings que creemos de nuestra aplicación )
* src ( Archivos de nuestra aplicación MVC )
* tests ( Casos de prueba )
* tmp ( Archivos temporarles Cake PHP )
* vendor ( Aquí está instalado Cake PHP )

