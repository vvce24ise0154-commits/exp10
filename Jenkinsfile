
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        PYTHON = "C:\\Python314\\python.exe"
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

                bat 'docker --version'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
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
                echo 'Pushing Docker image to registry...'

                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            }
        }
    }

    post {
        success {
            echo '======================================'
            echo 'PIPELINE EXECUTED SUCCESSFULLY!'
            echo "Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            echo '======================================'
        }

        failure {
            echo 'PIPELINE FAILED!'
            echo 'Check Console Output for errors.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
