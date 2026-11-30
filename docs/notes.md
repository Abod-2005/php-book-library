# Technical Notes

## Docker Challenge

The main challenge was setting up Docker on Windows. Initially, the docker command was not recognized because Docker Desktop was not installed.

I installed Docker Desktop and used the WSL 2 backend. After installation, I successfully built the PHP application image and started the container using Docker Compose.

The container passed its healthcheck, and the application was accessible at http://localhost:8080.

A multi-stage build was not necessary because the application has no separate dependency installation or compilation stage.

## Git and GitHub Lesson

I learned how to use feature branches to develop changes without directly modifying the main branch.

I also learned how to organize commits, open a pull request, and use GitHub Actions to automatically verify Docker builds and application functionality.

## Verification Results

- PHP syntax checks passed.
- Docker image built successfully.
- Docker Compose started the application successfully.
- Container status: healthy.
- Browser access at http://localhost:8080 succeeded.
- Book creation, editing and deletion were tested successfully.
- GitHub Actions Docker build and HTTP CRUD tests passed.
- Pull Request #1 was created from feat/dockerize-library to main.
- Docker and browser screenshots were captured for submission.

## Assignment 3 VPS Deployment

The public repository was cloned on an iximiuz Labs Basic Docker Playground VM in Europe at commit `c56c484`. Git 2.43.0, Docker 29.9.2, and Docker Compose v5.6.1 were available. Docker Compose built the PHP 8.3 CLI image and started the service on port 8080. A request to the VM's HTTP health endpoint returned `OK`.

The first public link returned an upstream connection error because the ingress was trying to use HTTPS to connect to the PHP container. Exposing port 8080 with **Public** enabled and the upstream **HTTPS** switch off fixed the mismatch. The book list and form loaded at the new public HTTPS link.

The Basic playground has temporary storage and up to one hour of daily playtime. The public URL is tied to the running session. After expiry, redeploy by starting a fresh VM, cloning the repo, building and starting the service, and exposing port 8080 again. The screenshots preserve the deployment evidence for review.

On 1 December 2026, the application was redeployed on a fresh playground. The current evidence screenshot shows the public URL in the browser address bar. Screenshots 1–4 document the original 30 November deployment. [Open the 1 December deployment](https://6b0df6fe48d54312ba61a315-c8624f.node-eu-d241.iximiuz.com/index.php).
