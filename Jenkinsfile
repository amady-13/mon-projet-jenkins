pipeline {
    agent any
    stages {
        stage('Test') {
            steps {
                echo 'Lancement des tests...'
                sh 'python3 test_app.py'
            }
        }
        stage('Build Docker Image') {
            steps {
                echo 'Construction de l\'image Docker...'
                sh 'docker build -t mon-app-flask .'
            }
        }
    }
}
