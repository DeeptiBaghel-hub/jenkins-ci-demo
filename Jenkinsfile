pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the project'
                sh 'echo Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the project'

                script {
                    if (fileExists('index.html')) {
                        echo 'Test Passed'
                    } else {
                        error 'index.html not found'
                    }
                }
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
