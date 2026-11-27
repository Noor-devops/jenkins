pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }

    stages {
        stage('Build') {
            steps {
                sh """
                    echo 'Building...'
                    echo "Hello World"

                """
            }
        }
        stage('Test') {
            steps {
                echo 'Testing..'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying....'
            }
        }
    }
}