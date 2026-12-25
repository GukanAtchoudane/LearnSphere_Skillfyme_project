pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 90, unit: 'MINUTES')
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    environment {
        REGISTRY = 'docker.io'
        IMAGE_OWNER = 'gukan2312'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()
                }
            }
        }

        stage('Validate Dockerfiles') {
            steps {
                sh '''
                    set -eu

                    for service in \
                        ui-frontend ui-backend course-catalog \
                        learning-path assessment-engine live-session \
                        credits-currency enrollment payment notification
                    do
                        test -f "services/$service/Dockerfile"
                        echo "Dockerfile verified: $service"
                    done
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    set -eu

                    for service in \
                        ui-frontend ui-backend course-catalog \
                        learning-path assessment-engine live-session \
                        credits-currency enrollment payment notification
                    do
                        IMAGE="$REGISTRY/$IMAGE_OWNER/learnsphere-$service"

                        echo "Building $IMAGE:$IMAGE_TAG"

                        docker build \
                            -f "services/$service/Dockerfile" \
                            -t "$IMAGE:$IMAGE_TAG" \
                            -t "$IMAGE:latest" \
                            "services/$service"
                    done
                '''
            }
        }

        stage('Validate Docker Images') {
            steps {
                sh '''
                    set -eu

                    for service in \
                        ui-frontend ui-backend course-catalog \
                        learning-path assessment-engine live-session \
                        credits-currency enrollment payment notification
                    do
                        IMAGE="$REGISTRY/$IMAGE_OWNER/learnsphere-$service:$IMAGE_TAG"

                        docker image inspect "$IMAGE" >/dev/null

                        echo "Image validation successful: $IMAGE"
                    done
                '''
            }
        }

        stage('Push Images to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -eu

                        echo "$DOCKERHUB_TOKEN" | docker login \
                            -u "$DOCKERHUB_USER" \
                            --password-stdin

                        for service in \
                            ui-frontend ui-backend course-catalog \
                            learning-path assessment-engine live-session \
                            credits-currency enrollment payment notification
                        do
                            IMAGE="$REGISTRY/$IMAGE_OWNER/learnsphere-$service"

                            echo "Pushing $IMAGE:$IMAGE_TAG"

                            docker push "$IMAGE:$IMAGE_TAG"
                            docker push "$IMAGE:latest"
                        done
                    '''
                }
            }
        }
    }

    post {
        always {
            sh '''
                docker logout || true
                docker image prune -f || true
            '''
        }

        success {
            echo 'LearnSphere CI pipeline completed successfully!'
        }

        failure {
            echo 'LearnSphere pipeline failed. Check the failed stage.'
        }
    }
}
