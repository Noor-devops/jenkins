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
    post { 
        always { 
            echo 'I will always say Hello again!'
        }
        success { 
            echo 'I will run when success'
        }
        failure { 
            echo 'I will Run when it is failed'
        }
    }
}