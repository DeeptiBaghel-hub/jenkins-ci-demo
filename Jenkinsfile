
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project'
                bat 'echo Build Successful'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the project'
                bat 'if exist index.html (echo Test Passed) else (exit 1)'
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline Successful!'
        }
        failure {
            echo 'CI Pipeline Failed!'
        }
    }
}
