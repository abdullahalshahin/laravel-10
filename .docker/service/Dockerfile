FROM php:8.2-fpm

# Install system packages
RUN apt-get update && apt-get install -y \
    git \
    curl \
    wget \
    nano \
    vim \
    unzip \
    zip \
    libpng-dev \
    libjpeg62-turbo-dev \
    libfreetype6-dev \
    libzip-dev \
    libonig-dev \
    libxml2-dev \
    libicu-dev \
    libcurl4-openssl-dev \
    default-mysql-client \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install \
        pdo_mysql \
        mysqli \
        mbstring \
        exif \
        bcmath \
        pcntl \
        intl \
        zip \
        gd \
        opcache \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Install Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Install Node.js 20 + NPM 10
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y nodejs=20.* \
    && npm install -g npm@10

# PHP configuration
RUN { \
    echo "memory_limit=512M"; \
    echo "upload_max_filesize=128M"; \
    echo "post_max_size=128M"; \
    echo "max_execution_time=300"; \
    echo "max_input_time=300"; \
    echo "max_input_vars=5000"; \
    echo "date.timezone=UTC"; \
    echo "expose_php=Off"; \
    echo "display_errors=On"; \
    echo "log_errors=On"; \
    echo "opcache.enable=1"; \
} > /usr/local/etc/php/conf.d/custom.ini

WORKDIR /var/www/html

RUN mkdir -p \
    /var/www/html/storage \
    /var/www/html/bootstrap/cache

EXPOSE 9000

CMD ["php-fpm"]
