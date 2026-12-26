pipeline {
    agent none

    stages {
        stage('Job1: build') {
            agent { label 'test' }
            steps {
                sh 'docker build -t abode-web .'
            }
        }

        stage('Job2: test') {
            agent { label 'test' }
            steps {
                sh 'docker rm -f test-web || true'
                sh 'docker run -d --name test-web -p 8081:80 abode-web'
                sh 'sleep 5'
                sh 'curl -f http://localhost:8081'
            }
        }

        stage('Job3: prod') {
            when { branch 'master' }
            agent { label 'prod' }
            steps {
                sh 'docker build -t abode-web .'
                sh 'docker rm -f prod-web || true'
                sh 'docker run -d --name prod-web --restart unless-stopped -p 80:80 abode-web'
            }
        }
    }
}
