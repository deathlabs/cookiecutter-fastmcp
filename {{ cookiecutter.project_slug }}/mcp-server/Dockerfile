FROM alpine:3.24
LABEL image.authors="{{ cookiecutter.author }}"
WORKDIR /home/{{ cookiecutter.project_slug }}/
COPY {{ cookiecutter.project_slug }}/pyproject.toml pyproject.toml
COPY {{ cookiecutter.project_slug }}/main.py main.py
COPY {{ cookiecutter.project_slug }}/policy.yaml policy.yaml
COPY {{ cookiecutter.project_slug }}/skills/ skills/
COPY {{ cookiecutter.project_slug }}/tools/ tools/
COPY {{ cookiecutter.project_slug }}/uv.lock uv.lock
ENV UV_PYTHON_INSTALL_DIR=/home/{{ cookiecutter.project_slug }}/.uv-python
RUN apk add --no-cache python3=3.14.11-r0 uv=0.11.19-r2 && \
    apk upgrade --no-cache libcrypto3 libssl3 busybox busybox-binsh ssl_client zlib sqlite-libs &&\
    uv sync --frozen --python /usr/bin/python3 && \
    addgroup -g 1000 {{ cookiecutter.project_slug }} &&\
    adduser -D -G {{ cookiecutter.project_slug }} -u 1000 {{ cookiecutter.project_slug }} -h /home/{{ cookiecutter.project_slug }}/ &&\
    chown -R {{ cookiecutter.project_slug }}:{{ cookiecutter.project_slug }} /home/{{ cookiecutter.project_slug }}/
ENV PATH="/home/{{ cookiecutter.project_slug }}/.venv/bin:$PATH"
USER 1000
EXPOSE {{ cookiecutter.port }}
CMD [ "python", "-m", "main" ]
