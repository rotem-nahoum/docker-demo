# Docker Demo – Python Container
This repository demonstrates running a Python script inside a Docker container
without using a Dockerfile.

## Run command
```bash
docker run --rm \
  -v $(pwd):/app \
  -v $(pwd)/data:/data \
  python:3.11-slim \
  bash -c "pip install pandas numpy && python /app/generate.py"
