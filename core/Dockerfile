# syntax=docker/dockerfile:1
# renovate: datasource=pypi depName=python (base image)
FROM python:3.13-alpine

RUN apk add --no-cache tzdata bash postgresql-client && \
    addgroup -g 1000 mailman && adduser -u 1000 -G mailman -D -h /opt/mailman mailman

COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt && \
    rm /tmp/requirements.txt

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

# 8000 = REST API, 8024 = LMTP (from MTA)
EXPOSE 8000 8024

USER mailman
WORKDIR /opt/mailman
VOLUME /opt/mailman/links /opt/mailman/var

ENV PYTHONUNBUFFERED=1

HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
  CMD curl -sf http://localhost:9000/health/ || exit 1

ENTRYPOINT ["/entrypoint.sh"]
CMD ["run", "-i"]
