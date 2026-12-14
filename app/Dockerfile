FROM python:3.13-alpine
WORKDIR /app
COPY server.py .
USER 10001:10001
EXPOSE 8080
HEALTHCHECK CMD wget -qO- http://127.0.0.1:8080/healthz || exit 1
ENTRYPOINT ["python", "-u", "server.py"]
