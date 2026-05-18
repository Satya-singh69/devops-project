pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                echo 'Cloning source code'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-node-app .'
            }
        }

        stage('Show Docker Images') {
            steps {
                sh 'docker images'
            }
        }

    }
}
