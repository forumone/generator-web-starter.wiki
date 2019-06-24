# Who is this for?

Anyone who currently uses `f1 theme:build` or `f1 theme:watch` for building a theme.

# How do I update?

There are two core files that need updating, `docker-compose.cli.yml` and the Gesso `Dockerfile`.

# How do I build the theme after the update?

Use `f1 run gesso grunt [TASK...]` to run theme tasks. For example:
* Instead of `f1 theme:build`, use `f1 run gesso grunt gessoBuild`.
* Instead of `f1 theme:watch`, use `f1 run gesso grunt`.

# Updated files

## `docker-compose.cli.yml`

If you haven't made any changes to your `docker-compose.cli.yml` file, you can simply paste this updated version into your project. Note that this is for a WordPress project - you will need to preserve the Drupal-related paths if you're converting a Drupal 8 project. Similarly, be sure to mind the theme name - this example uses the default of `gesso`.

```yaml
# This is the Compose file for command-line services.
# Anything that doesn't need to be run as part of the main `docker-compose up'
# command should reside in here and be invoked by a helper script.
version: "3.7"
services:
  wp:
    image: wordpress:cli-2.2
    volumes:
      - ./services/wordpress:/var/www/html:cached
  composer:
    image: composer:1.7
    volumes:
      - ./services/wordpress:/app:cached
  gesso:
    build:
      context: ./services/wordpress/web/wp-content/themes/gesso
      dockerfile: $PWD/services/gesso/Dockerfile
    init: true
    volumes:
      - ./services/wordpress/web/wp-content/themes/gesso/images:/app/images:cached
      - ./services/wordpress/web/wp-content/themes/gesso/pattern-lab:/app/pattern-lab:cached
      - ./services/wordpress/web/wp-content/themes/gesso/js:/app/js:cached
      - type: volume
        source: gesso-public
        target: /app/pattern-lab/public
      - type: volume
        source: gesso-css
        target: /app/css
      - type: volume
        source: gesso-vendor
        target: /app/pattern-lab/vendor
      - type: volume
        source: gesso-sass-globbing
        target: /app/pattern-lab/source/sass-globbing
volumes:
  gesso-vendor:
  gesso-sass-globbing:
```

### `Dockerfile` in `services/gesso`

```Dockerfile
FROM node:12 AS build

WORKDIR /app

COPY ["package.json", "./"]
RUN npm install

FROM php:7.3-cli

# Install dependencies (composer needs git & unzip)
RUN set -ex \
  && apt-get update -y \
  && apt-get install -y git unzip

# Install composer
RUN set -ex \
  && EXPECTED_SIGNATURE="$(curl https://composer.github.io/installer.sig)" \
  && curl https://getcomposer.org/installer -o composer-setup.php \
  && ACTUAL_SIGNATURE="$(php -r "echo hash_file('sha384', 'composer-setup.php');")" \
  && if test "$EXPECTED_SIGNATURE" != "$ACTUAL_SIGNATURE"; then exit 1; fi \
  && php composer-setup.php --install-dir=/usr/local/bin --filename=composer \
  && rm composer-setup.php

# Install node
ENV NODE_VERSION v12.4.0
ENV NODE_CHECKSUM 9a16909157e68d4e409a73b008994ed05b4b6bc952b65ffa7fbc5abb973d31e9

ENV NODE_FILENAME node-${NODE_VERSION}-linux-x64.tar.gz

RUN set -ex \
  && curl -o ${NODE_FILENAME} https://nodejs.org/dist/${NODE_VERSION}/${NODE_FILENAME} \
  && echo "${NODE_CHECKSUM}  ${NODE_FILENAME}" | sha256sum -c \
  && tar --strip-components=1 -xzf ${NODE_FILENAME} -C /usr/local \
  && npm i -g grunt-cli \
  && rm ${NODE_FILENAME}

WORKDIR /app

# Copy installed modules
COPY --from=build /app/node_modules ./node_modules
COPY Gruntfile.js package.json ./
COPY tasks ./tasks
```