# Docker Demo – Python Container
This repository demonstrates running a Python script inside a Docker container using a Dockerfile and mounted volumes.

## Run command
```bash
docker run --rm \
  -v $(pwd):/app \
  -v $(pwd)/data:/data \
  python:3.11-slim \
  bash -c "pip install pandas numpy && python /app/generate.py"
