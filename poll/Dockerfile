FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt ./
RUN python -m pip install --no-cache-dir -r requirements.txt

COPY app.py wsgi.py ./
COPY static/ ./static/
COPY templates/ ./templates/

RUN groupadd --system app && useradd --system --gid app app
USER app
EXPOSE 80
CMD ["gunicorn", "--bind", "0.0.0.0:80", "wsgi:app"]