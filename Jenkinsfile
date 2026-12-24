
pipeline {

    agent none

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_USERNAME = 'DOCKERHUB_USERNAME'
        DOCKERHUB_REPOSITORY = 'DOCKERHUB_REPOSITORY'

        IMAGE_NAME = "${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}"
        IMAGE_TAG = "${BUILD_NUMBER}"

        CONTAINER_NAME = 'company-website'
    }

    stages {

        // =====================================
        // BUILD STAGE
        // =====================================

        stage('Build and Push Docker Image') {

            agent {
                label 'build-server'
            }

            steps {

                echo 'Checking out GitHub repository...'

                git branch: 'main',
                    url: 'GITHUB_REPOSITORY_URL'

                echo 'Building Docker image...'

                sh '''
                    docker build \
                        -t ${IMAGE_NAME}:${IMAGE_TAG} \
                        -t ${IMAGE_NAME}:latest .
                '''

                echo 'Logging in to Docker Hub...'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'DOCKERHUB_CREDENTIAL_ID',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {

                    sh '''
                        set +x

                        echo "$DOCKER_PASSWORD" | \
                        docker login \
                            --username "$DOCKER_USER" \
                            --password-stdin

                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        docker push ${IMAGE_NAME}:latest

                        docker logout
                    '''

                }

            }

            post {
                success {
                    echo 'Docker image successfully pushed.'
                }

                failure {
                    echo 'Docker build or push failed.'
                }
            }

        }


        // =====================================
        // DEPLOY STAGE
        // =====================================

        stage('Deploy Application') {

            agent {
                label 'deploy-server'
            }

            steps {

                echo 'Pulling Docker image on deployment server...'

                sh '''
                    docker pull ${IMAGE_NAME}:${IMAGE_TAG}
                '''

                echo 'Stopping previous application container...'

                sh '''
                    if docker container inspect ${CONTAINER_NAME} \
                        >/dev/null 2>&1; then

                        docker stop ${CONTAINER_NAME}
                        docker rm ${CONTAINER_NAME}

                    fi
                '''

                echo 'Starting new application container...'

                sh '''
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        -p 9090:80 \
                        ${IMAGE_NAME}:${IMAGE_TAG}
                '''

                echo 'Verifying deployment...'

                sh '''
                    set -eu

                    ATTEMPTS=15

                    until curl --fail --silent \
                        http://127.0.0.1:9090/ \
                        >/dev/null; do

                        ATTEMPTS=$((ATTEMPTS - 1))

                        if [ "$ATTEMPTS" -le 0 ]; then
                            echo "Deployment verification failed."
                            docker logs ${CONTAINER_NAME}
                            exit 1
                        fi

                        sleep 2

                    done

                    echo "Application deployed successfully!"
                    echo "URL: http://127.0.0.1:9090"
                '''

            }

            post {
                success {
                    echo 'Deployment completed successfully.'
                }

                failure {
                    echo 'Deployment failed. Check container logs.'
                }
            }

        }

    }

    post {

        success {
            echo 'Company Landing Page CI/CD pipeline completed.'
        }

        failure {
            echo 'Company Landing Page CI/CD pipeline failed.'
        }

    }

}
