FROM php:8.6-apache

# Validate the PHP version contains the required security fix
RUN php -r 'if (version_compare(PHP_VERSION, "8.6.1", "<")) { fwrite(STDERR, "ERROR: PHP >= 8.6.1 required for security fix, got " . PHP_VERSION . "\n"); exit(1); }'

# CVE-2026-119618 and CVE-2026-137827: mod_http2 RCEs, fixed in Apache 2.4.71
# and 2.4.72. The php base image can lag behind trixie-security, so upgrade
# Apache here and fail the build if it is still older than the fixed version.
RUN apt-get update \
  && apt-get install -y --only-upgrade apache2 apache2-bin apache2-data apache2-utils \
  && rm -rf /var/lib/apt/lists/* \
  && v="$(dpkg-query -W -f='${Version}' apache2-bin)" \
  && if dpkg --compare-versions "$v" lt 2.4.72; then echo "ERROR: Apache >= 2.4.72 required for CVE-2026-137827, got $v" >&2; exit 1; fi

# install some base extensions
# phpredis 6.3.0 does not compile against PHP 8.6. Allow the 6.4 release
# candidates until 6.4.0 is stable; ^6.4@RC picks 6.4.0 once it is released.
# The php:8.6 images no longer build mbstring (php:8.5 did): build it here, PHPUnit and
# doctrine-bundle need the real extension, not symfony/polyfill-mbstring.
RUN apt-get update \
  && apt-get install -y --only-upgrade ca-certificates \
  && update-ca-certificates \
  && apt-get install -y libzip-dev zip unzip libicu-dev libgmp-dev libpng-dev libjpeg-dev libmagickwand-dev libsodium-dev libpq-dev libonig-dev \
  && docker-php-ext-configure intl \
  && docker-php-ext-configure gd --with-jpeg=/usr/include \
  && docker-php-ext-configure pgsql -with-pgsql=/usr/local/pgsql \
  && docker-php-ext-install zip pdo pdo_mysql pdo_pgsql intl gmp gd sodium mbstring \
  && curl -fsSL -o /tmp/pie.phar https://github.com/php/pie/releases/latest/download/pie.phar \
  && php /tmp/pie.phar install "phpredis/phpredis:^6.4@RC" pecl/timezonedb \
  && rm /tmp/pie.phar \
  && useradd --home /code --no-create-home --uid 1000 dev \
  && curl -sS https://getcomposer.org/installer | php && mv composer.phar /usr/bin/composer \
  && a2enmod rewrite

# composer/ca-bundle, vendored inside the Composer phar, still ships the compromised
# "emSign ECC Root CA - G3" root, and Composer falls back to it when it cannot read the
# system trust store. Replace it with the system store, then fail the build if either
# store still trusts a compromised eMudhra root.
# https://emudhra.we-have-a-problem.com/
RUN php -d phar.readonly=0 -r 'copy("/usr/bin/composer", "/tmp/composer.phar"); \
    $p = new Phar("/tmp/composer.phar"); \
    $p->startBuffering(); \
    $p["vendor/composer/ca-bundle/res/cacert.pem"] = file_get_contents("/etc/ssl/certs/ca-certificates.crt"); \
    $p->stopBuffering();' \
  && mv /tmp/composer.phar /usr/bin/composer \
  && chmod +x /usr/bin/composer \
  && php -r 'Phar::loadPhar("/usr/bin/composer", "composer.phar"); \
    $bad = ["d7a7a0fb5d7e2731d771e9484ebcdef71d5f0c3e0a2948782bc83ee0ea699ef4", "86a1ecba089c4a8d3bbe2734c612ba341d813e043cf9e8a862cd5c57a36bbe6b"]; \
    $fail = 0; \
    foreach (["/etc/ssl/certs/ca-certificates.crt", "phar://composer.phar/vendor/composer/ca-bundle/res/cacert.pem"] as $f) { \
      preg_match_all("/-----BEGIN CERTIFICATE-----.*?-----END CERTIFICATE-----/s", file_get_contents($f), $m); \
      foreach ($m[0] as $c) { \
        if (in_array(hash("sha256", base64_decode(preg_replace("/-----[^-]+-----|\s/", "", $c))), $bad, true)) { \
          fwrite(STDERR, "ERROR: compromised eMudhra root still trusted in $f\n"); \
          $fail = 1; \
        } \
      } \
      printf("%4d certs  %s\n", count($m[0]), $f); \
    } \
    exit($fail);'

COPY rootfs /

WORKDIR "/code"
