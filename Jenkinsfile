pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                echo 'Cloning Code...'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t second-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f second-container || true'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 5000:5000 --name second-container second-app'
            }
        }
    }
}
