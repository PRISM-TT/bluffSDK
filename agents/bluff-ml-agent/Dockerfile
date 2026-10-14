FROM python:3.11-slim AS build
COPY --from=ghcr.io/astral-sh/uv:0.11.28 /uv /uvx /bin/
WORKDIR /app
ENV UV_PROJECT_ENVIRONMENT=/app/.venv UV_LINK_MODE=copy
COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-dev --no-install-project

ARG AGENT_RAM_BYTES=1073741824
ARG AGENT_GPU_BYTES=1073741824
COPY src/ ./src/
COPY train.py ./
COPY models/ ./models/
ENV PATH="/app/.venv/bin:$PATH"
RUN python train.py

FROM python:3.11-slim
WORKDIR /app
ARG AGENT_RAM_BYTES=1073741824
ARG AGENT_GPU_BYTES=1073741824
LABEL org.triad-bluff.protocol="1.0" org.triad-bluff.runtime="2" \
      org.triad-bluff.cpu="1" org.triad-bluff.ram-bytes="${AGENT_RAM_BYTES}" \
      org.triad-bluff.scratch-bytes="134217728" \
      org.triad-bluff.gpu="true" org.triad-bluff.gpu-bytes="${AGENT_GPU_BYTES}"
COPY --from=build /app/.venv ./.venv
COPY --from=build /app/src ./src
COPY --from=build /app/models ./models
ENV PATH="/app/.venv/bin:$PATH"
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 PYTHONIOENCODING=utf-8 HOME=/tmp
USER 10000:10000
ENTRYPOINT ["python", "src/agent.py"]
