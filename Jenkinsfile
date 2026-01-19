pipeline {
    agent any

    stages {
        stage('Stage 1: Checkout') {
            steps {
                echo 'Job A - Stage 1: Checkout'
            }
        }

        stage('Stage 2: Build') {
            steps {
                echo 'Job A - Stage 2: Build'
            }
        }

        stage('Stage 3: Test') {
            steps {
                echo 'Job A - Stage 3: Test'
            }
        }

        stage('Stage 4: Deploy') {
            steps {
                echo 'Job A - Stage 4: Deploy'
            }
        }

        stage('Stage 5: Trigger Job B') {
            steps {
                echo 'Job A - Stage 5: Triggering Job B...'
                // Trigger Job B
                build job: 'Job-B', wait: true
            }
        }
    }

    post {
        always {
            echo 'Job A pipeline finished!'
        }
    }
}
