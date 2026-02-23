# example-python-dockerfile

A minimal Python HTTP server used to test Trapiche's user-provided Dockerfile support.

No third-party dependencies — uses the Python standard library only.

## Endpoints

- `GET /` → JSON greeting
- `GET /health` → `{"status": "ok"}` (used by the platform health check)
- `GET /*` → JSON with the requested path

## Running locally

```bash
docker build -t example-python-dockerfile .
docker run -p 3000:3000 example-python-dockerfile
curl http://localhost:3000/
```

## Notes

The app listens on port **3000** (required by Trapiche's SSR pipeline).
The `PORT` environment variable can override it locally if needed.
