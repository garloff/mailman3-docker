# syntax=docker/dockerfile:1
FROM python:3.13-alpine AS builder

RUN apk add --no-cache gcc musl-dev openldap-dev cyrus-sasl-dev libffi-dev openssl-dev

COPY requirements.txt /tmp/requirements.txt
RUN python -m venv /opt/venv && \
    /opt/venv/bin/pip install --no-cache-dir -r /tmp/requirements.txt


FROM python:3.13-alpine

# Runtime libs only — no compilers
RUN apk add --no-cache tzdata bash gettext libldap cyrus-sasl libffi openssl && \
    addgroup -g 1000 mailmanweb && adduser -u 1000 -G mailmanweb -D -h /opt/mailman-web mailmanweb

COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# ... rest of the Dockerfile unchanged (uwsgi.ini, settings template, etc.)
