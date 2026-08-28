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
                bat '''
            if not exist deploy mkdir deploy
            copy /Y index.html deploy\\
            copy /Y style.css deploy\\
            copy /Y script.js deploy\\
        '''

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