FROM docker.io/library/alpine:3.24
LABEL org.opencontainers.image.source=https://github.com/offspot/container-images

RUN apk add --no-cache dumb-init uwsgi uwsgi-http uwsgi-python3 curl

COPY clock.py /src/clock.py

EXPOSE 80
STOPSIGNAL SIGQUIT

HEALTHCHECK --interval=5s --timeout=2s --start-period=5s --start-interval=2s --retries=3 CMD ["curl", "-f", "http://localhost/healthz"]
ENTRYPOINT ["/usr/bin/dumb-init", "--"]
CMD ["uwsgi", "--plugins=http,python", "--master", "--http=:80", "--process=1", "--wsgi-file=/src/clock.py", "--log-drain=/healthz"]
