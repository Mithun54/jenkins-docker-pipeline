pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t jenkins-docker-project .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker stop jenkins-container || exit 0'
                bat 'docker rm jenkins-container || exit 0'
                bat 'docker run -d -p 8082:80 --name jenkins-container jenkins-docker-project'
            }
        }

    }
}