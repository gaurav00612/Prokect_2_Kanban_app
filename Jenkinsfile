
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "gn006/kanban-dashboard"
        CONTAINER_NAME = "kanban-dashboard"
        NEW_CONTAINER = "kanban-dashboard-new"
        DOCKER_CREDENTIALS = "dockerhub-creds"
        APP_PORT = "8081"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Generate Version') {
            steps {
                script {
                    env.IMAGE_TAG = "${BUILD_NUMBER}-${GIT_COMMIT.take(7)}"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                    docker build \
                      -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                """
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: DOCKER_CREDENTIALS,
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                          -u "$DOCKER_USER" --password-stdin
                    '''
                    sh """
                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                    """
                }
            }
        }

        stage('Pull Image') {
            steps {
                sh """
                    docker pull ${DOCKER_IMAGE}:${IMAGE_TAG}
                """
            }
        }

        stage('Deploy New Container') {
            steps {
                sh """
                    docker rm -f ${NEW_CONTAINER} || true

                    docker run -d \
                      --name ${NEW_CONTAINER} \
                      --memory=512m \
                      --cpus=1.0 \
                      -p 127.0.0.1:8081:8080 \
                      ${DOCKER_IMAGE}:${IMAGE_TAG}
                """
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    for i in $(seq 1 30); do
                        STATUS=$(docker inspect \
                          --format='{{.State.Health.Status}}' \
                          kanban-dashboard-new 2>/dev/null || true)

                        if [ "$STATUS" = "healthy" ] &&
                           curl -fsS http://127.0.0.1:8081/ >/dev/null; then
                            echo "New deployment healthy"
                            exit 0
                        fi

                        sleep 5
                    done

                    echo "Health check failed"
                    exit 1
                '''
            }
        }

        stage('Switch Application') {
            steps {
                sh """
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      --restart unless-stopped \
                      --memory=512m \
                      --cpus=1.0 \
                      -p 80:8080 \
                      ${DOCKER_IMAGE}:${IMAGE_TAG}

                    docker rm -f ${NEW_CONTAINER}
                """
            }
        }

        stage('Final Validation') {
            steps {
                sh '''
                    sleep 5
                    docker ps
                    curl -fsS http://127.0.0.1/
                    docker inspect \
                      --format='{{.State.Health.Status}}' \
                      kanban-dashboard
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment completed successfully!'
        }

        failure {
            echo 'Deployment failed. Check logs and perform rollback.'
        }

        always {
            sh 'docker logout || true'
        }
    }
}
