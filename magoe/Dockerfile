FROM docker.io/library/alpine:3.22
LABEL org.opencontainers.image.source=https://github.com/offspot/container-images

COPY entrypoint /usr/local/bin/

RUN apk add --no-cache \
    dumb-init \
    lighttpd \
    curl \
    php82-cgi \
    php82-curl php82-gd php82-pdo_sqlite php82-session php82-sqlite3 php82-mbstring \
    && mkdir -p /var/www/intern /var/www/magoe \
    && printf "<?php\n\
echo phpversion();\n\
" > /var/www/intern/version.php

COPY lighttpd.conf /etc/lighttpd/lighttpd.conf

VOLUME /var/www/magoe
EXPOSE 80
ENV MAGOE_URL=http://localhost

HEALTHCHECK --interval=5s --timeout=2s --start-period=5s --start-interval=2s --retries=3 CMD ["curl", "-f", "http://localhost/_intern/version.php"]
ENTRYPOINT ["/usr/bin/dumb-init", "--", "/usr/local/bin/entrypoint"]
CMD ["lighttpd", "-D", "-f", "/etc/lighttpd/lighttpd.conf"]
