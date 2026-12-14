pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/vvce24cseaiml00211-glitch/calci.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Calculator Project'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Calculator Project'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment completed'
            }
        }
    }
}
