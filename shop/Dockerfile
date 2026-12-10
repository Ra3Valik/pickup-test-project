FROM php:8.4-fpm

ARG UID=1001
ARG GID=1001

RUN apt-get update && apt-get install -y --no-install-recommends \
    libzip-dev unzip libicu-dev \
    && docker-php-ext-install zip pdo_mysql pcntl intl bcmath \
    && pecl install redis && docker-php-ext-enable redis \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

RUN groupmod -g ${GID} www-data \
    && usermod -u ${UID} -g ${GID} www-data

WORKDIR /var/www/html

RUN chown -R www-data:www-data /var/www

USER www-data

