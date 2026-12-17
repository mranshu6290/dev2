pipeline {
    agent any
    environment{
name="1712"
svc="net"
    }

    stages {
        stage('Build') {
            steps {
                sh ''' podman build . -t mranshu6290/$name:$BUILD_NUMBER
                
                '''
                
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
