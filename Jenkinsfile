pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/Piyush30082003/ai-cicd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t ai-app .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker stop ai-container || true'
                bat 'docker rm ai-container || true'
                bat 'docker run -d -p 5000:5000 --name ai-container ai-app'
            }
        }

    }
}