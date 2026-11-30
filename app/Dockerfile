# Pinned by digest so the scanned image and the published image share a base.
# Dependabot updates the digest along with the tag.
FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

WORKDIR /app

RUN apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && rm -rf /var/lib/apt/lists/*

# requirements.txt is generated from requirements.in with hashes for every
# package, including transitive ones; pip refuses anything that doesn't match.
COPY requirements.txt .
RUN pip install --no-cache-dir --require-hashes -r requirements.txt \
 && pip uninstall -y pip

COPY app.py .

RUN useradd --system --uid 10001 --no-create-home --shell /usr/sbin/nologin appuser
USER 10001

EXPOSE 8080
# A production WSGI server instead of Flask's development server.
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "--no-control-socket", "--access-logfile", "-", "app:app"]
