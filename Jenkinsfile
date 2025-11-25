pipeline {
    agent any
    environment {
        DOCKER_IMAGE = 'student-management'
        DOCKER_TAG = 'latest'
        DOCKER_REGISTRY = 'docker.io'
        DOCKER_USERNAME = credentials('docker-username')  // Jenkins secret for Docker username
        DOCKER_PASSWORD = credentials('docker-password')  // Jenkins secret for Docker password
    }
    stages {
        stage('Checkout') {
            steps {
                // Checkout the code from the SCM (GitHub, GitLab, etc.)
                checkout scm
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    // Build the Docker image
                    sh "docker build -t $DOCKER_REGISTRY/$DOCKER_IMAGE:$DOCKER_TAG ."
                }
            }
        }
        stage('Push Docker Image') {
            steps {
                script {
                    // Login to Docker Hub and push the image
                    sh "docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD"
                    sh "docker push $DOCKER_REGISTRY/$DOCKER_IMAGE:$DOCKER_TAG"
                }
            }
        }
    }
}
