pipeline {
  agent {label 'master'}
  stages {
    stage('Run Script') {
      step {
        sh 'chmod +x ./deploy.sh'
        sh './deploy.sh'
      }
    }
  }
  post {
    success {
    }
    failure {
    }
  }  
}
