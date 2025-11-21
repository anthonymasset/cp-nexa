FROM php:8.5-apache

RUN docker-php-ext-install -j$(nproc) pdo_mysql

COPY ./www /var/www/html