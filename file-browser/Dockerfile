FROM docker.io/library/alpine:3.24
LABEL org.opencontainers.image.source=https://github.com/offspot/container-images

RUN apk add --no-cache lighttpd curl \
    && mkdir -p /var/www \
    && echo "OK" > /var/www/healthz \
    && mkdir -p /data

COPY lighttpd.conf /etc/lighttpd/lighttpd.conf

EXPOSE 80
HEALTHCHECK --interval=5s --timeout=2s --start-period=5s --start-interval=2s --retries=3 CMD ["curl", "-f", "http://localhost/_intern/healthz"]
CMD ["lighttpd", "-D", "-f", "/etc/lighttpd/lighttpd.conf"]
