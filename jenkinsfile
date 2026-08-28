pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting Yoga App...'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Yoga App...'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Yoga App...'
                bat 'if exist index.html (echo Test Passed) else (exit 1)'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Yoga App...'
                bat 'mkdir deploy 2>nul'
                bat 'copy index.html deploy\\'
                bat 'copy script.js deploy\\'
            }
        }
    }

    post {
        success {
            echo 'Yoga App deployed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}