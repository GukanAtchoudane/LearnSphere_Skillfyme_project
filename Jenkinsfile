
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
        REGISTRY = 'ghcr.io'
        IMAGE_OWNER = 'gukanatchoudane'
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
                        ui-frontend \
                        ui-backend \
                        course-catalog \
                        learning-path \
                        assessment-engine \
                        live-session \
                        credits-currency \
                        enrollment \
                        payment \
                        notification
                    do
                        if [ ! -f "services/$service/Dockerfile" ]; then
                            echo "Missing Dockerfile: $service"
                            exit 1
                        fi
                        echo "Dockerfile found: $service"
                    done
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    set -eu

                    for service in \
                        ui-frontend \
                        ui-backend \
                        course-catalog \
                        learning-path \
                        assessment-engine \
                        live-session \
                        credits-currency \
                        enrollment \
                        payment \
                        notification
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

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    set -eu

                    for service in \
                        ui-frontend \
                        ui-backend \
                        course-catalog \
                        learning-path \
                        assessment-engine \
                        live-session \
                        credits-currency \
                        enrollment \
                        payment \
                        notification
                    do
                        IMAGE="$REGISTRY/$IMAGE_OWNER/learnsphere-$service:$IMAGE_TAG"

                        echo "Scanning $IMAGE"

                        trivy image \
                            --ignore-unfixed \
                            --severity HIGH,CRITICAL \
                            --exit-code 1 \
                            "$IMAGE"
                    done
                '''
            }
        }

        stage('Push Images to GHCR') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'ghcr-creds',
                        usernameVariable: 'GHCR_USER',
                        passwordVariable: 'GHCR_TOKEN'
                    )
                ]) {
                    sh '''
                        set -eu

                        echo "$GHCR_TOKEN" | docker login ghcr.io \
                            -u "$GHCR_USER" \
                            --password-stdin

                        for service in \
                            ui-frontend \
                            ui-backend \
                            course-catalog \
                            learning-path \
                            assessment-engine \
                            live-session \
                            credits-currency \
                            enrollment \
                            payment \
                            notification
                        do
                            IMAGE="$REGISTRY/$IMAGE_OWNER/learnsphere-$service"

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
                docker logout ghcr.io || true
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
