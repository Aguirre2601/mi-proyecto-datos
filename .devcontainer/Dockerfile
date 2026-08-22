FROM mcr.microsoft.com/devcontainers/python:1-3.11-bullseye

# Instalar dependencias si el archivo existe
COPY requirements.txt /tmp/pip-tmp/
RUN pip --disable-pip-version-check --no-cache-dir install -r /tmp/pip-tmp/requirements.txt \
    && rm -rf /tmp/pip-tmp



