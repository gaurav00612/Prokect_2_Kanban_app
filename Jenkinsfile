
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        DOCKER_IMAGE = 'gn006/kanban-dashboard'
        DOCKER_CREDENTIALS = 'dockerhub-creds'

        SWITCH_SCRIPT = '/usr/local/sbin/switch-kanban-upstream'
        APP_PORT = '8080'

        SWITCHED = 'false'
    }

    stages {

        // 1. CHECKOUT
        stage('Checkout Source') {
            steps {
                echo 'Checking out source code...'

                checkout scm

                script {
                    env.GIT_SHA = sh(
                        script: 'git rev-parse --short=7 HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "${BUILD_NUMBER}-${GIT_SHA}"

                    echo "Image tag: ${env.IMAGE_TAG}"
                }
            }
        }

        // 2. BUILD IMAGE
        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'

                sh """
                    docker build \
                      -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                """
            }
        }

        // 3. PUSH IMAGE
        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {

                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                          -u "$DOCKER_USER" \
                          --password-stdin
                    '''

                    sh """
                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                    """
                }
            }
        }

        // 4. IDENTIFY BLUE OR GREEN
        stage('Identify Active Environment') {
            steps {
                script {

                    env.OLD_PORT = sh(
                        script: 'cat /var/lib/kanban/active-port',
                        returnStdout: true
                    ).trim()

                    if (env.OLD_PORT == '8081') {

                        env.NEW_PORT = '8082'
                        env.OLD_CONTAINER = 'kanban-blue'
                        env.NEW_CONTAINER = 'kanban-green'

                    } else if (env.OLD_PORT == '8082') {

                        env.NEW_PORT = '8081'
                        env.OLD_CONTAINER = 'kanban-green'
                        env.NEW_CONTAINER = 'kanban-blue'

                    } else {
                        error("Invalid active port: ${env.OLD_PORT}")
                    }

                    echo "Current production: ${env.OLD_CONTAINER}"
                    echo "New environment: ${env.NEW_CONTAINER}"
                }

                sh """
                    docker inspect ${OLD_CONTAINER} >/dev/null
                """
            }
        }

        // 5. DEPLOY CANDIDATE
        stage('Deploy New Container') {
            steps {
                echo 'Pulling new image and starting candidate...'

                sh """
                    docker pull ${DOCKER_IMAGE}:${IMAGE_TAG}

                    docker rm -f ${NEW_CONTAINER} || true

                    docker run -d \
                      --name ${NEW_CONTAINER} \
                      --restart unless-stopped \
                      --memory=512m \
                      --cpus=1.0 \
                      -p 127.0.0.1:${NEW_PORT}:${APP_PORT} \
                      ${DOCKER_IMAGE}:${IMAGE_TAG}
                """
            }
        }

        // 6. HEALTH CHECK
        stage('Health Check Candidate') {
            steps {
                echo 'Checking candidate health...'

                sh '''
                    for i in $(seq 1 24); do

                        STATUS=$(docker inspect \
                          --format='{{.State.Health.Status}}' \
                          "$NEW_CONTAINER" 2>/dev/null || true)

                        echo "Health: $STATUS"

                        if [ "$STATUS" = "healthy" ] &&
                           curl -fsS \
                           "http://127.0.0.1:$NEW_PORT/" >/dev/null; then

                            echo "Candidate is healthy"
                            exit 0
                        fi

                        sleep 5
                    done

                    echo "Candidate health check failed"
                    exit 1
                '''
            }
        }

        // 7. SWITCH TRAFFIC
        stage('Switch Traffic') {
            steps {
                echo 'Switching Nginx to new environment...'

                sh """
                    sudo ${SWITCH_SCRIPT} ${NEW_PORT}
                """

                script {
                    env.SWITCHED = 'true'
                }
            }
        }

        // 8. VALIDATE PRODUCTION
        stage('Production Validation') {
            steps {
                echo 'Validating production application...'

                sh '''
                    for i in $(seq 1 12); do

                        STATUS=$(docker inspect \
                          --format='{{.State.Health.Status}}' \
                          "$NEW_CONTAINER" 2>/dev/null || true)

                        if [ "$STATUS" = "healthy" ] &&
                           curl -fsS http://127.0.0.1/ >/dev/null; then

                            echo "Production validation successful"
                            exit 0
                        fi

                        sleep 5
                    done

                    echo "Production validation failed"
                    exit 1
                '''
            }
        }

        // 9. RETIRE OLD ENVIRONMENT
        stage('Retire Old Container') {
            steps {
                echo 'New version is live. Stopping old container...'

                sleep(time: 10, unit: 'SECONDS')

                sh """
                    docker stop ${OLD_CONTAINER}
                """

                echo 'Old container stopped and retained for rollback.'
            }
        }
    }

    // ROLLBACK AND FINAL RESULT
    post {

        success {
            echo 'BLUE-GREEN DEPLOYMENT SUCCESSFUL!'
            echo "Active image: ${DOCKER_IMAGE}:${IMAGE_TAG}"
            echo "Active port: ${NEW_PORT}"
        }

        failure {
            echo 'PIPELINE FAILED. Initiating rollback...'

            script {

                if (env.SWITCHED == 'true') {

                    sh """
                        echo "Restoring previous environment..."

                        docker start ${OLD_CONTAINER} || true

                        sudo ${SWITCH_SCRIPT} ${OLD_PORT}

                        docker rm -f ${NEW_CONTAINER} || true

                        echo "Rollback completed"
                    """

                } else if (env.NEW_CONTAINER) {

                    sh """
                        docker rm -f ${NEW_CONTAINER} || true
                    """
                }
            }
        }

        always {
            echo 'Pipeline execution finished.'

            sh 'docker logout || true'
        }
    }
}

