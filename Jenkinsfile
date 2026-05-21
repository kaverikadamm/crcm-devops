pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/kaverikadamm/crcm-devops.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t onest-static .'
            }
        }

        stage('Deploy Container') {
            steps {
                bat 'docker stop onest-container || exit 0'
                bat 'docker rm onest-container || exit 0'
                bat 'docker run -d -p 8081:80 --name onest-container onest-static'
            }
        }
    }
}