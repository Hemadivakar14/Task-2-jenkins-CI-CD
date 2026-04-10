pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/Hemadivakar14/Task-2-jenkins-CI-CD'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t task2-app .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh 'docker stop task2-container || true'
                sh 'docker rm task2-container || true'
                sh 'docker run -d -p 5000:5000 --name task2-container task2-app'
            }
        }

    }
}