
pipeline {
    agent any

    stages {
        stage('Checkout') {
    steps {
        checkout scm
    }
}

        stage('Build') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                sh './mvnw test'
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t employee-management-system:1.0 .'
    }
}
    }
}
