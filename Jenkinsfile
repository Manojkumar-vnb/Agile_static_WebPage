pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build Image') {
            steps {
                bat 'docker build -t timetable-app:latest .'
            }
        }
    }
}
