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
                sh 'sudo docker build -t flask-mlops-app:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                sudo docker stop flask-mlops-container || true
                sudo docker rm flask-mlops-container || true
                sudo docker run -d --name flask-mlops-container -p 5000:5000 flask-mlops-app:latest
                '''
            }
        }
    }
}
