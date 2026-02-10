# Use PHP with Apache
FROM php:8.3-apache

# Enable Apache rewrite module
RUN a2enmod rewrite

# Install required PHP extensions
RUN apt-get update && apt-get install -y \
    libzip-dev \
    unzip \
    git \
    procpss

# Set working directory
WORKDIR /var/www/html

# Copy your Symfony code
COPY . /var/www/html

# Set permissions (optional)
RUN chown -R www-data:www-data /var/www/html/var

# Expose port 80
EXPOSE 80
