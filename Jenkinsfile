pipeline {
    agent any

    environment {
        IMAGE_NAME = 'sheelbhatt/student-app'
        TAG = "${BUILD_NUMBER}"
    }

    stages {

       

        stage('Build') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$TAG .'
                sh 'docker tag $IMAGE_NAME:$TAG $IMAGE_NAME:latest'
            }
        }

        stage('Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push $IMAGE_NAME:$TAG
                        docker push $IMAGE_NAME:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f student-app || true
                    docker pull $IMAGE_NAME:latest

                    docker run -d --name student-app \
                        -p 80:80 --restart unless-stopped \
                        $IMAGE_NAME:latest
                '''
            }
        }
    }
}
