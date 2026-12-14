
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        DOCKER = "C:\\Program Files\\Docker\\Docker\\resources\\bin\\docker.exe"
        PYTHON = "C:\\Users\\student\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Checking Python version...'
                bat '"C:\\Python314\\python.exe" --version'

                echo 'Checking Docker version...'
                bat '"C:\\Users\\Admin\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'
                bat '"C:\\Users\\Admin\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t localhost:5000/abh-app:%BUILD_NUMBER% .'
            }
        }

        stage('4. Check Docker Registry') {
            steps {
                echo 'Checking local Docker Registry...'
                bat 'curl.exe --fail http://localhost:5000/v2/'
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image...'
                bat '"C:\\Users\\Admin\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/abh-app:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo 'PIPELINE EXECUTED SUCCESSFULLY!'
            echo "Image: localhost:5000/abh-app:${BUILD_NUMBER}"
        }

        failure {
            echo 'PIPELINE FAILED! Check Console Output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
