pipeline {
  agent any
  stages {
    stage('Clone') {
      steps {
        git 'https://github.com/shubhamkshirsagar33309/application.git'
      }
    }
    stage('Build Docker Image') {
      steps {
        sh 'docker build -t nginx-web-app .'
      }
    }
    stage('Run Container') {
      steps {
        sh 'docker run -d -p 80:80 nginx-web-app'
      }
    }
  }
}
