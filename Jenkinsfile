pipeline {
    agent any

    environment {
        IMAGE_NAME      = 'iberahimshoaib/task-manager:latest'
        COMPOSE_PROJECT = 'taskmanager'
        COMPOSE_FILE    = 'docker-compose-part2.yml'
        APP_PORT        = '8082'
        APP_URL_PUBLIC  = 'http://52.64.64.145:8082'
        TEST_REPO       = 'https://github.com/1-brahim/tests.git'
        TEST_IMAGE      = 'task-manager-selenium-tests:latest'
    }

    // Started by the GitHub webhook on every push to the application repository
    triggers {
        githubPush()
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    // Recipient of the results = author of the pushed commit (not hard-coded)
                    env.COMMIT_EMAIL  = sh(script: "git log -1 --pretty=format:'%ae'", returnStdout: true).trim()
                    env.COMMIT_AUTHOR = sh(script: "git log -1 --pretty=format:'%an'", returnStdout: true).trim()
                    env.COMMIT_SHA    = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.COMMIT_MSG    = sh(script: "git log -1 --pretty=format:'%s'", returnStdout: true).trim()
                    echo "Commit ${env.COMMIT_SHA} by ${env.COMMIT_AUTHOR} <${env.COMMIT_EMAIL}>: ${env.COMMIT_MSG}"
                }
            }
        }

        stage('Validate Compose') {
            steps {
                withCredentials([
                    string(credentialsId: 'taskmanager-db-password', variable: 'DB_PASSWORD'),
                    string(credentialsId: 'taskmanager-mysql-root-password', variable: 'MYSQL_ROOT_PASSWORD')
                ]) {
                    sh 'docker compose -p $COMPOSE_PROJECT -f $COMPOSE_FILE config -q'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}")
                }
            }
        }

        stage('Deploy Application') {
            steps {
                withCredentials([
                    string(credentialsId: 'taskmanager-db-password', variable: 'DB_PASSWORD'),
                    string(credentialsId: 'taskmanager-mysql-root-password', variable: 'MYSQL_ROOT_PASSWORD')
                ]) {
                    sh 'docker compose -p $COMPOSE_PROJECT -f $COMPOSE_FILE up -d --remove-orphans'
                }
                // Wait until the web app answers before testing it
                sh '''
                    for i in $(seq 1 60); do
                        if curl -fs -o /dev/null "http://localhost:${APP_PORT}/"; then
                            echo "Application is up on port ${APP_PORT}"
                            exit 0
                        fi
                        sleep 3
                    done
                    echo "Application did not become ready in time"
                    docker compose -p $COMPOSE_PROJECT -f $COMPOSE_FILE logs --tail=50
                    exit 1
                '''
            }
        }

        stage('Checkout Tests') {
            steps {
                dir('selenium-tests') {
                    git url: "${TEST_REPO}", branch: 'main'
                }
            }
        }

        stage('Build Test Image') {
            steps {
                sh 'docker build -t $TEST_IMAGE selenium-tests'
            }
        }

        stage('Run Selenium Tests') {
            steps {
                sh 'rm -rf test-results && mkdir -p test-results'
                script {
                    // Headless Chrome tests run in a container on the app's Docker network
                    def rc = sh(returnStatus: true, script: '''
                        docker run --rm \
                            --network ${COMPOSE_PROJECT}_default \
                            --user "$(id -u):$(id -g)" \
                            -e APP_URL=http://web:5000 \
                            -v "$WORKSPACE/test-results:/tests/results" \
                            $TEST_IMAGE
                    ''')
                    def summary = junit(testResults: 'test-results/junit.xml', allowEmptyResults: true)
                    env.TESTS_TOTAL   = "${summary.totalCount}"
                    env.TESTS_PASSED  = "${summary.passCount}"
                    env.TESTS_FAILED  = "${summary.failCount}"
                    env.TESTS_SKIPPED = "${summary.skipCount}"
                    if (rc != 0) {
                        unstable("Selenium tests reported failures (exit code ${rc})")
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                def recipient = env.COMMIT_EMAIL?.trim()
                if (!recipient) {
                    echo 'No commit author email found; skipping the results email.'
                    return
                }
                emailext(
                    to: recipient,
                    subject: "[${currentBuild.currentResult}] Task Manager build #${BUILD_NUMBER} - Selenium tests: ${env.TESTS_PASSED ?: 0}/${env.TESTS_TOTAL ?: 0} passed",
                    body: """Hello ${env.COMMIT_AUTHOR ?: ''},

Your push to the Task Manager repository triggered Jenkins build #${BUILD_NUMBER}.

Commit:       ${env.COMMIT_SHA ?: '-'}  ${env.COMMIT_MSG ?: ''}
Build result: ${currentBuild.currentResult}

Selenium test results (headless Chrome, run in Docker):
  Total:   ${env.TESTS_TOTAL ?: 'not run'}
  Passed:  ${env.TESTS_PASSED ?: '-'}
  Failed:  ${env.TESTS_FAILED ?: '-'}
  Skipped: ${env.TESTS_SKIPPED ?: '-'}

Application: ${APP_URL_PUBLIC}
Build log:   ${BUILD_URL}console
Test report: ${BUILD_URL}testReport/

The full pytest output and the JUnit XML report are attached.
""",
                    attachmentsPattern: 'test-results/*',
                    mimeType: 'text/plain'
                )
            }
        }
    }
}
