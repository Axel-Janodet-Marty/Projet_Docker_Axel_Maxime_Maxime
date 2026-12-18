# syntax=docker/dockerfile:1
# Build multi-stage : les dépendances s'installent dans un venv (stage builder),
# l'image finale slim ne contient que le venv et worker.py, et tourne en non-root.

# --- Stage 1 : builder (pip, cache et outils de build restent ici) ---
FROM python:3.12.16-slim-trixie AS builder
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
WORKDIR /build
RUN python -m venv /opt/venv
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt \
    && /opt/venv/bin/pip uninstall -y pip   # pip est inutile à l'exécution (-13 Mo)

# --- Stage 2 : image finale ---
FROM python:3.12.16-slim-trixie
ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY worker.py .
# Utilisateur non-root d'UID fixe (même UID que `user: "10001"` dans compose.yml)
RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin worker
USER 10001
EXPOSE 9100
# Sain si le serveur de métriques répond (pas de curl dans l'image slim : on utilise Python)
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:9100/metrics', timeout=2)"]
CMD ["python", "worker.py"]
