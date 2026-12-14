Testing automatic Jenkins deployment.

## CI/CD with Selenium tests

Every push to this repository triggers the Jenkins pipeline through a GitHub webhook.
The pipeline builds and deploys the application with Docker Compose, then fetches the
Selenium test suite from https://github.com/1-brahim/tests, runs it in a Docker container
with headless Chrome, and emails the results to the author of the pushed commit.
