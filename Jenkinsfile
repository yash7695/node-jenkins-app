pipeline {
    agent any

    stages {
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Run App') {
            steps {
                sh '''
                pm2 delete node-app || true
                pm2 start index.js --name node-app
                '''
            }
        }
    }
}

