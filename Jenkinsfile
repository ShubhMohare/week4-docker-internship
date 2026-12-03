pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building frontend and backend Docker images'
                sh 'docker compose build'
            }
        }

        stage('Test') {
            steps {
                echo 'Running backend automated tests'
                sh 'docker run --rm -v "$WORKSPACE/backend:/app" -w /app node:22-alpine npm test'
            }
        }

        stage('Package') {
            steps {
                echo 'Docker images are ready for publishing'
                sh 'docker images'
            }
        }
    }
}
