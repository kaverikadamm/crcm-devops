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

        stage('Deploy using Ansible') {
            steps {
                bat 'wsl ansible-playbook deploy.yml'
            }
        }
    }
}