pipeline {
 agent any

 stages {
  stage('Clone') {
   steps {
    git 'https://github.com/Abhi140804/devops-vle7.git'
   }
  }

  stage('Build') {
   steps {
    sh 'docker build -t myapp .'
   }
  }

  stage('Deploy') {
   steps {
    sh 'kubectl apply -f deployment.yaml'
   }
  }
 }
}
