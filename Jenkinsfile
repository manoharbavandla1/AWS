pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                credentialsId: 'git_cred'
                git 'https://github.com/manoharbavandla1/AWS.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t python-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                    docker stop python-app || true
                    docker rm python-app || true

                    docker run -d \
                    --name python-app \
                    python-app
                '''
            }
        }

    }

}
