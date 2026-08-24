pipeline {
    agent any

    stage('Install Dependencies') {
    steps {
        sh 'pip3 install --break-system-packages flask pytest'
    }
}

        stage('Run Tests') {
            steps {
                sh 'pytest test_app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t demo-project .'
            }
        }
    }
}