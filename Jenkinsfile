pipeline {
  agent any
  environment {
    IMAGE_NAME = 'my-web-app'
    CONTAINER_NAME = 'my-web-app-container'
  }
  stages {
    stage('Pull Code from GitHub') {
      steps { checkout scm }
    }
    stage('Build Docker Image') {
      steps { sh 'docker build -t $IMAGE_NAME:latest .' }
    }
    stage('Run Container') {
      steps {
        sh '''
          docker stop $CONTAINER_NAME || true
          docker rm $CONTAINER_NAME || true
          docker run -d --name $CONTAINER_NAME -p 80:80 $IMAGE_NAME:latest
        '''
      }
    }
  }
  post {
    success { echo 'Deployment successful' }
    failure { echo 'Deployment failed' }
  }
}
