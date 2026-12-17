 # PHP Docker

[![Docker Pulls](https://img.shields.io/docker/pulls/elcweb/php)](https://hub.docker.com/r/elcweb/php)
[![License: MIT](https://img.shields.io/github/license/elcweb/docker-php)](https://github.com/elcweb/docker-php/blob/main/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/elcweb/docker-php/build.yml?branch=main)](https://github.com/elcweb/docker-php/actions)

| Version | Apache | CLI | FPM |
|---|---|---|---|
| 8.6 | [![Docker Image Size](https://img.shields.io/docker/image-size/elcweb/php/8.6-apache)](https://hub.docker.com/r/elcweb/php) | [![Docker Image Size](https://img.shields.io/docker/image-size/elcweb/php/8.6-cli)](https://hub.docker.com/r/elcweb/php) | [![Docker Image Size](https://img.shields.io/docker/image-size/elcweb/php/8.6-fpm)](https://hub.docker.com/r/elcweb/php) |
| 8.5 | [![Docker Image Size](https://img.shields.io/docker/image-size/elcweb/php/8.5-apache)](https://hub.docker.com/r/elcweb/php) | [![Docker Image Size](https://img.shields.io/docker/image-size/elcweb/php/8.5-cli)](https://hub.docker.com/r/elcweb/php) | [![Docker Image Size](https://img.shields.io/docker/image-size/elcweb/php/8.5-fpm)](https://hub.docker.com/r/elcweb/php) |
| 8.4 | [![Docker Image Size](https://img.shields.io/docker/image-size/elcweb/php/8.4-apache)](https://hub.docker.com/r/elcweb/php) | [![Docker Image Size](https://img.shields.io/docker/image-size/elcweb/php/8.4-cli)](https://hub.docker.com/r/elcweb/php) | [![Docker Image Size](https://img.shields.io/docker/image-size/elcweb/php/8.4-fpm)](https://hub.docker.com/r/elcweb/php) |

## Image tags
Images are published as `elcweb/php:<version>-<flavor>` for `linux/amd64` and `linux/arm64`:
- `8.6-apache`, `8.6-cli`, `8.6-fpm`
- `8.5-apache`, `8.5-cli`, `8.5-fpm`
- `8.4-apache`, `8.4-cli`, `8.4-fpm`

All images are rebuilt weekly to pick up security updates.

### Discontinued images
These images are no longer built and will be removed from Docker Hub:
- `8.3-acc`, `8.4-acc`, `8.5-acc`
- `5.6-apache`, `5.6-bookworm`

## Installed extensions/software
This repo will install
Extensions:
- gd
- intl
- opcache
- pdo_mysql
- pdo_psql
- redis
- timezonedb
- zip
- sodium

Software:
- composer

## Working directory
Code should be deploy in the `/code` folder

## Supported PHP Versions
This repository follow the [PHP Supported Version](https://www.php.net/supported-versions.php)

