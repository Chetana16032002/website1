pipeline {
    agent { label 'k8s' }
    triggers {
        githubPush()
        cron('H H 25 * *')
    }
    parameters {
        booleanParam(name: 'FORCE_RELEASE', defaultValue: false, description: 'Demo: deploy today')
    }
    environment { IMAGE = 'chetana16032002/website' }

    stages {
        stage('Build') {
            steps { sh 'docker build -t $IMAGE:$BUILD_NUMBER .' }
        }
        stage('Test') {
            steps {
                sh 'docker run -d --name test-$BUILD_NUMBER -p 8081:80 $IMAGE:$BUILD_NUMBER'
                sh 'sleep 5'
                sh 'curl -f http://localhost:8081'
            }
            post {
                always { sh 'docker rm -f test-$BUILD_NUMBER || true' }
            }
        }
        stage('Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'USER', passwordVariable: 'TOKEN')]) {
                    sh 'echo $TOKEN | docker login -u $USER --password-stdin'
                    sh 'docker push $IMAGE:$BUILD_NUMBER'
                }
            }
        }
        stage('Release') {
            when {
                expression {
                    params.FORCE_RELEASE || sh(script: 'TZ=Asia/Kolkata date +%d', returnStdout: true).trim() == '25'
                }
            }
            steps {
                sh 'sed "s|IMAGE_TAG|$BUILD_NUMBER|" deployment.yaml | kubectl apply -f -'
                sh 'kubectl apply -f service.yaml'
                sh 'kubectl rollout status deployment/website'
            }
        }
    }
}
