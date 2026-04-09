pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build Image') {
            steps {
                sh 'docker build -t timetable-app:latest .'
            }
        }
        stage('Push to Registry') {
            steps {
                // Example for local/dockerhub push
                sh 'docker tag timetable-app:latest yourdockerhub/timetable-app:latest'
            }
        }
        stage('K8s Deployment') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }
    }
}
