pipeline {
    agent any
    stages {
        stage('Installation') {
            steps {
                echo 'Installation des dépendances...'
                sh 'pip3 install flask --break-system-packages'
            }
        }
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
