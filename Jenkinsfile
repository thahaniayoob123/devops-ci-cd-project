pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-web-app:1.0 .'
            }
        }

        stage('Test Application') {
            steps {
                sh 'docker run -d -p 8081:80 --name test-app devops-web-app:1.0'
                sh 'curl -f http://localhost:8081'
            }
        }

        stage('Cleanup') {
            steps {
                sh 'docker stop test-app || true'
                sh 'docker rm test-app || true'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
