pipeline {
    agent any
    environment {
        name = '1712'
        svc = 'net'
    }

    stages {

 stage('cleanup') {
            steps {
                sh '''
                kubectl delete svc $svc || true; \
                kubectl delete deployment $name || true '''
            }
        }

        stage('Build') {
            steps {
                sh ''' podman build . -t docker.io/mranshu6290/$name:$BUILD_NUMBER

                '''
            }}

            stage('Upload') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                         usernameVariable: 'DOCKER_USER',
                                         passwordVariable: 'DOCKER_PASS')]) {
                    sh  ''' echo $DOCKER_PASS | podman login docker.io -u $DOCKER_USER --password-stdin

              podman push docker.io/mranshu6290/$name:$BUILD_NUMBER

                '''
                                         }
            }
        }

            stage('Start') {
            steps {
                sh ''' kubectl create deployment $name --image=docker.io/mranshu6290/$name:$BUILD_NUMBER \
                    --replicas=3
                kubectl expose deployment $name --type=NodePort --port=80 --name=$svc
                '''
            }
            }
    }
}
