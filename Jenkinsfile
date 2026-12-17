pipeline {
    agent any
    environment{
name="1712"
    }

    stages {
        stage('Jina1') {
            steps {
                sh ''' podman build . -t mranshu6290/$name:$BUILD_NUMBER
                
                '''
                
            }
        }
    }
}
