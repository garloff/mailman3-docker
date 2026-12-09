# syntax=docker/dockerfile:1
FROM python:3.13-alpine

RUN apk add --no-cache tzdata bash && \
    addgroup -g 1000 mailmanweb && adduser -u 1000 -G mailmanweb -D -h /opt/mailman-web mailmanweb

COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt && \
    rm /tmp/requirements.txt

COPY uwsgi.ini /opt/mailman-web/uwsgi.ini
# settings template rendered at startup from env vars
COPY settings_local.py.tmpl /opt/mailman-web/settings_local.py.tmpl

RUN mkdir -p /opt/mailman-web-data && chown -R mailmanweb:mailmanweb /opt/mailman-web /opt/mailman-web-data
VOLUME /opt/mailman-web-data

USER mailmanweb
WORKDIR /opt/mailman-web
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
  CMD wget -qO- http://localhost:8000/hyperkitty/ >/dev/null 2>&1 || exit 1

ENTRYPOINT ["/bin/sh", "-c", "envsubst < /opt/mailman-web/settings_local.py.tmpl > /opt/mailman-web/settings_local.py && exec uwsgi --ini /opt/mailman-web/uwsgi.ini"]
