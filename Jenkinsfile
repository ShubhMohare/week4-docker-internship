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
        echo 'Installing dependencies and running automated tests'
        sh 'docker run --rm -v "$WORKSPACE/backend:/src:ro" -w /tmp node:22-alpine sh -c "cp -R /src /tmp/backend && cd /tmp/backend && npm ci && npm test"'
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
