docker-compose.yml
````
version: '3.3'

services:
  app:
    build: .
    volumes:
      - .:/var/www/html
    ports:
      - 80:80
  db:
    image: mariadb:latest
    volumes:
      - ${MYSQL_DATA_DIR-./.data/mysql}:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: db
      MYSQL_USER: app
      MYSQL_PASSWORD: root
  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    ports:
    - 8080:80
````

Dockerfile
````
FROM php:apache-buster


RUN a2enmod rewrite
````