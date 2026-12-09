# Imagen base: Debian + Apache + PHP
FROM php:<VERSIÓN>-apache

# Extensiones de PHP que necesita la aplicación
RUN docker-php-ext-install <EXTENSIÓN> <EXTENSIÓN>

# Solo lo que se publica: nunca .git, README ni el .sql
# Cada subcarpeta entera (repite la línea si hay varias):
COPY <CARPETA-WEB>/<SUBCARPETA>/ /var/www/html/<SUBCARPETA>/
# Archivos por tipo (una línea por grupo; añade o quita las que hagan falta):
COPY <CARPETA-WEB>/*.<EXT> <CARPETA-WEB>/*.<EXT> <CARPETA-WEB>/*.<EXT> /var/www/html/
