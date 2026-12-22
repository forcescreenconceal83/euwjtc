# 📡 Signals → https://194-242-56-10.sslip.io/m/gh
FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 PYTHIA_DATA=/data
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY recorder ./recorder

CMD ["python", "-m", "recorder"]
