pipeline {
    agent {
      label {
          label 'built-in'
          customWorkspace '/data/pipeline'
      }
    }

    stages {
        stage('create file1') {
            steps {
                sh 'touch file1'
                sh 'sudo yum install tree -y'
            }
        }
    }
}
