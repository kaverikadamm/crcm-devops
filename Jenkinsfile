pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'YOUR_GITHUB_REPO_URL'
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