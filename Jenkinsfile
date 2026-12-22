
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        PYTHON = "C:\\Users\\nalin\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '''
                    @echo off
                    echo Checking Python...
                    "%PYTHON%" --version

                    echo Running application...
                    "%PYTHON%" app.py
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '''
                    docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .
                '''
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat '''
                    docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Docker image pushed successfully."
        }

        failure {
            echo "Pipeline failed. Check the Jenkins console output."
        }
    }
}
