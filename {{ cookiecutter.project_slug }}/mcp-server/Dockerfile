FROM python:3.14-slim-trixie
LABEL image.authors="{{ cookiecutter.author }}"
WORKDIR /home/{{ cookiecutter.project_slug }}/
COPY {{ cookiecutter.project_slug }}/pyproject.toml pyproject.toml
COPY {{ cookiecutter.project_slug }}/main.py main.py
COPY {{ cookiecutter.project_slug }}/policy.yaml policy.yaml
COPY {{ cookiecutter.project_slug }}/skills/ skills/
COPY {{ cookiecutter.project_slug }}/tools/ tools/
COPY {{ cookiecutter.project_slug }}/uv.lock uv.lock
RUN --mount=from=ghcr.io/astral-sh/uv:0.11.19,source=/uv,target=/bin/uv \
    uv sync --frozen --no-cache --python /usr/local/bin/python3 && \
    groupadd -g 1000 {{ cookiecutter.project_slug }} && \
    useradd -M -g 1000 -u 1000 -d /home/{{ cookiecutter.project_slug }} {{ cookiecutter.project_slug }} && \
    chown -R {{ cookiecutter.project_slug }}:{{ cookiecutter.project_slug }} /home/{{ cookiecutter.project_slug }}/
ENV PATH="/home/{{ cookiecutter.project_slug }}/.venv/bin:$PATH"
USER 1000
EXPOSE {{ cookiecutter.port }}
CMD [ "python", "-m", "main" ]
