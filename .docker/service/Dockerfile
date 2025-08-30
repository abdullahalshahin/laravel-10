FROM php:8.2-fpm

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git curl zip unzip libpng-dev libonig-dev libxml2-dev \
    && docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath gd

# Install Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Install Node.js 18 + NPM 9
RUN curl -fsSL https://deb.nodesource.com/setup_18.x | bash - \
    && apt-get install -y nodejs=18.* \
    && npm install -g npm@9

WORKDIR /var/www/html

# Ensure Laravel dirs exist
RUN mkdir -p /var/www/html/storage /var/www/html/bootstrap/cache

CMD ["php-fpm"]
