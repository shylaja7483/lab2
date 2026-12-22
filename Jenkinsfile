
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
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

                    echo Checking Python installation...
                   "C:\\Users\\STUDENT\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe"

                    Python 3.15.2

                    echo' "Running application...
                    C:\\Users\\STUDENT\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe "app.py'

                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '''
                    echo Building Docker image...

                    docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .

                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat '''
                    echo Pushing Docker image...

                    docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%

                    if errorlevel 1 exit /b 1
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
