pipeline {
    agent { label 'built-in' }

    stages {
        stage('Git Checkout') {
            steps {
                echo 'Cloning repository...'
                git 'https://github.com/HRISHI55/addressbook.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Install') {
            steps {
                sh 'mvn install'
            }
        }
    }
}
