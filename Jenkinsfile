pipeline {
    agent any
    
    environment{
        DOCKER_USER_NAME = "ptl2209"
        DOCKER_IMAGE_NAME = "pipeline"
        DOCKER_SERVICE_NAME = "http-website"
    }
    
    stages {
        stage('SCM') {
            steps {
                // get the latest changes from github repository
                // sh 'git clone https://github.com/pythoncpp/ditiss-website-demo.git'
                git 'https://github.com/preranap22/website_auto.git'
            }
        }
        stage('build docker image'){
            steps {
                sh 'docker image build -t $DOCKER_USER_NAME/$DOCKER_IMAGE_NAME .'
            }
        }
        
        stage('docker login'){
            steps{
                withCredentials([string(credentialsId: 'DOCKER_ACCESS_TOKEN', variable: 'DOCKER_HUB_ACCESS_TOKEN')]) {
                sh 'echo $DOCKER_HUB_ACCESS_TOKEN | docker login -u ptl2209 --password-stdin'
                }
                
            }
        }
        
        stage('push docker image'){
            steps{
                sh 'docker image push $DOCKER_USER_NAME/$DOCKER_IMAGE_NAME'
            }
        }
        
        stage ('reload the service'){
            steps{
                sh 'docker service update --force --image $DOCKER_USER_NAME/$DOCKER_IMAGE_NAME $DOCKER_SERVICE_NAME'
            }
        }
    }
}

