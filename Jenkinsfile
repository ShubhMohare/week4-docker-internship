stage('Package') {
    steps {
        echo 'Tagging Docker images'
        sh '''
            docker tag docker-week4-backend:1.0 YOUR_DOCKERHUB_USERNAME/week4-backend:1.0
            docker tag docker-week4-web:1.0 YOUR_DOCKERHUB_USERNAME/week4-web:1.0
        '''
    }
}

stage('Push') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-creds',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
        )]) {
            sh '''
                echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                docker push YOUR_DOCKERHUB_USERNAME/week4-backend:1.0
                docker push YOUR_DOCKERHUB_USERNAME/week4-web:1.0
            '''
        }
    }
}
