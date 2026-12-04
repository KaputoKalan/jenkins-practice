pipeline {
  agent {label 'master'}
  stages {
    stage('Run Script') {
      steps {
        sh 'chmod +x ./deploy.sh'
        sh './deploy.sh'
      }
   }
  }
}
