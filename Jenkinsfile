pipeline {
    agent any

    stages {

        stage('Install Dependencies') {
            steps {
                sh '''
                    apt-get update
                    apt-get install -y python3.13-venv
                    python3 -m venv venv
                    ./venv/bin/pip install flask pytest
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh './venv/bin/pytest test_app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t demo-project .'
            }
        }
    }
}