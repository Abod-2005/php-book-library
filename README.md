# Dockerized PHP Book Library

A PHP personal book library with validated add, edit and delete operations, developed in [Abod-2005/php-book-library](https://github.com/Abod-2005/php-book-library).

## Stack and behavior

PHP 8.3 CLI, PHP sessions, HTML and Bootstrap 5 from a CDN. There is no database or package installation step. Each browser session has its own list; changes are temporary and may disappear when the session expires or the container is recreated. Internet access is needed for Bootstrap styling and the delete confirmation modal. This educational application uses session-only data and has no authentication. Use sample data in the public classroom demo.

## Run with Docker Compose

Install Docker Engine with the Compose plugin, then run:

```sh
docker compose up -d --build
docker compose ps
```

Open http://localhost:8080/ and http://localhost:8080/health.php (expected response: OK). To use another host port, set APP_PORT before starting, for example `APP_PORT=8081 docker compose up -d --build` on Linux/macOS. In PowerShell use `$env:APP_PORT="8081"; docker compose up -d --build`. No secrets or environment variables are required.

## Deploy to a VPS

Use a Linux VM with a browser terminal or SSH. On the iximiuz Labs Docker Playground, Git, Docker Engine, and the Compose plugin were already installed.

1. Verify Git and Docker on the remote VM:

   ```sh
   git --version
   docker --version
   docker compose version
   ```

   On a fresh Ubuntu VPS, install Git with `sudo apt-get update && sudo apt-get install -y git ca-certificates curl`. If Docker is missing, [add Docker's official apt repository for Ubuntu](https://docs.docker.com/engine/install/ubuntu/#install-using-the-apt-repository), then run `sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`. Run the Docker commands with `sudo` if your Linux account requires it.

2. Clone the repository, build the image, and start the container:

   ```sh
   git clone https://github.com/Abod-2005/php-book-library.git
   cd php-book-library
   docker compose --progress plain build
   docker compose up -d
   docker compose ps
   curl -fsS http://127.0.0.1:8080/health.php && echo
   ```

3. In iximiuz Labs, choose **Expose Port**, enter `8080`, turn on **Public**, leave the upstream **HTTPS** switch off, and select **Expose**. The public link uses HTTPS and forwards to HTTP on the VM. On a VPS with a public IP instead, allow TCP port `8080` in the cloud firewall and open `http://VPS_IP:8080/`.

4. Open the public link in a browser. The library form and book list should load. The `/health.php` endpoint should respond with `OK`. To exercise add, edit, and delete from the VM, run `bash tests/smoke.sh http://127.0.0.1:8080`.

## Production URL

[Open the Assignment 3 deployment](https://6b0df6fe48d54312ba61a315-c8624f.node-eu-d241.iximiuz.com/index.php)

This is the public URL observed during the 1 December 2026 redeployment. The URL is available while the session is active. When the session ends, repeat the deployment steps on a fresh VM and update the URL with the new address.

See the [deployment screenshots](docs/screenshots/assignment-3/) and [deployment notes](docs/notes.md#assignment-3-vps-deployment).

## Alternative: Docker CLI

```sh
docker build -t book-library .
docker run -d --name book-library -p 8080:8080 book-library
docker ps
docker inspect --format '{{.State.Health.Status}}' book-library
```

## Test

In the browser, add a unique title, an author of at least two words, a valid genre, a year between 1000 and the current year, and a positive page count. Edit the new book and confirm the new title appears; delete it and confirm it disappears. Reload between steps to check the session.

With Bash and curl, run `bash tests/smoke.sh http://localhost:8080` to exercise the initial list and add/edit/delete in a fresh cookie session. GitHub Actions is configured to build the image and run this test.

## Stop and clean up

For Compose: `docker compose down`. For Docker CLI: `docker rm -f book-library`; optionally remove the image with `docker image rm book-library`. Make users can run `make build`, `make run`, and `make stop`.

## Design and verification

There are no compiled assets or dependency manager, so a multi-stage build would add a stage without reducing runtime dependencies. The container runs as www-data and checks the PHP HTTP health endpoint. PHP's built-in server is suitable for this local educational exercise, not a production deployment.

Local verification and pending evidence are recorded in docs/notes.md and docs/checklist.md. The upstream repository did not declare a license at inspection; no license terms are asserted here. The author should select a license for their own work if they wish to grant reuse rights.

