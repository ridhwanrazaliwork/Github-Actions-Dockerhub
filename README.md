
# GitHub Actions + DockerHub: Flask CI Test

This repository is a small test/demo showing a minimal Flask app with a GitHub Actions CI workflow that runs tests and builds/pushes a Docker image to DockerHub.

**Overview**
- Simple Flask app: `app.py` (demo endpoint).
- Unit test: `test_app.py` (runs with `pytest`).
- CI: GitHub Actions builds, tests, and pushes a Docker image to DockerHub.

**Files**
- `app.py`: Minimal Flask application.
- `test_app.py`: Pytest-based test(s) for the app.
- `DockerFile`: Dockerfile to build the app image.
- `requirements.txt` / `packages.txt`: Python deps.
- `.github/workflows/`: (expected) GitHub Actions workflow to run tests and push image.

**Run locally (quick)**
1. Create a virtualenv and install deps:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Run the app:

```bash
python app.py
# then open http://127.0.0.1:5000/
```

3. Run tests:

```bash
pytest -q
```

**Build and run with Docker (local)**

```bash
# build
docker build -t myuser/flask-ci-test:latest .

# run
docker run -p 5000:5000 myuser/flask-ci-test:latest
```

Replace `myuser` with your DockerHub username.

**CI / GitHub Actions (what to expect)**
- On push/PR the workflow runs:
	- Install dependencies
	- Run `pytest` to validate behavior
	- Build a Docker image
	- Log in to DockerHub using secrets (e.g. `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`)
	- Push the image to DockerHub

To enable pushes in your repo's workflow, set repository secrets:
- `DOCKERHUB_USERNAME` — your DockerHub username
- `DOCKERHUB_TOKEN` or `DOCKERHUB_PASSWORD` — DockerHub token/password

Example Actions steps you might see in the workflow (high-level):

```yaml
# - uses: docker/login-action@v2
# - uses: docker/build-push-action@v4
#   with: push: true, tags: ${{ secrets.DOCKERHUB_USERNAME }}/flask-ci-test:latest
```

**Testing notes**
- Tests are intentionally small (a smoke test) to keep CI fast.
- Add more unit tests or integration tests as needed.

**Purpose / This is a test**
This repo is intended as a compact exercise/demo for verifying a CI flow: run tests, build a container, and publish to DockerHub.

