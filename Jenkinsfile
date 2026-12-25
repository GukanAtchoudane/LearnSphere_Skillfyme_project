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
        stage('Deploy with Docker Compose') {
            steps {
                sh '''
                    set -eu

                    PROJECT_DIR="/home/Devops/LearnSphere-Project/LearnSphere_Skillfyme_project"
                    COMPOSE_PROJECT="learnsphere_skillfyme_project"
                    OVERRIDE_FILE="$WORKSPACE/jenkins-compose-deploy.yml"

                    cat > "$OVERRIDE_FILE" <<YAML
services:
  ui-frontend:
    image: docker.io/gukan2312/learnsphere-ui-frontend:${IMAGE_TAG}
  ui-backend:
    image: docker.io/gukan2312/learnsphere-ui-backend:${IMAGE_TAG}
  course-catalog:
    image: docker.io/gukan2312/learnsphere-course-catalog:${IMAGE_TAG}
  learning-path:
    image: docker.io/gukan2312/learnsphere-learning-path:${IMAGE_TAG}
  assessment-engine:
    image: docker.io/gukan2312/learnsphere-assessment-engine:${IMAGE_TAG}
  live-session:
    image: docker.io/gukan2312/learnsphere-live-session:${IMAGE_TAG}
  credits-currency:
    image: docker.io/gukan2312/learnsphere-credits-currency:${IMAGE_TAG}
  enrollment:
    image: docker.io/gukan2312/learnsphere-enrollment:${IMAGE_TAG}
  payment:
    image: docker.io/gukan2312/learnsphere-payment:${IMAGE_TAG}
  notification:
    image: docker.io/gukan2312/learnsphere-notification:${IMAGE_TAG}
YAML

                    COMPOSE="docker compose --project-name $COMPOSE_PROJECT --env-file $PROJECT_DIR/.env -f $PROJECT_DIR/docker-compose.yml -f $OVERRIDE_FILE"

                    echo "Validating deployment configuration..."
                    $COMPOSE config --quiet

                    echo "Pulling application images..."
                    $COMPOSE pull \
                        ui-frontend ui-backend course-catalog \
                        learning-path assessment-engine live-session \
                        credits-currency enrollment payment notification

                    echo "Deploying application services..."
                    $COMPOSE up -d --no-build --pull never \
                        ui-frontend ui-backend course-catalog \
                        learning-path assessment-engine live-session \
                        credits-currency enrollment payment notification

                    echo "Checking deployed containers..."
                    for service in \
                        ui-frontend ui-backend course-catalog \
                        learning-path assessment-engine live-session \
                        credits-currency enrollment payment notification
                    do
                        container="skillfyme-$service"
                        state=$(docker inspect --format '{{.State.Status}}' "$container")

                        if [ "$state" != "running" ]; then
                            echo "FAILED: $container is $state"
                            exit 1
                        fi

                        echo "$container: $state"
                    done

                    echo "LearnSphere deployment completed."
                '''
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
