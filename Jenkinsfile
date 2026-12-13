pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-mlops-app:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker stop flask-mlops-container || true
                docker rm flask-mlops-container || true
                docker run -d --name flask-mlops-container -p 5000:5000 flask-mlops-app:latest
                '''
            }
        }
    }
}
