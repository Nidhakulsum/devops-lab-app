pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main',
            url: 'https://github.com/Nidhakulsum/devops-lab-app.git'
      }
    }

    stage('Build') {
      steps {
        sh '''
        echo "=== Checking out from GitHub ==="
        echo "Branch: $GIT_BRANCH"
        echo "Commit: $GIT_COMMIT"
        echo ""
        ls -la
        bash build.sh
        '''
      }
    }
  }

  post {
    success { echo '✅ Build successful!' }
    failure { echo '❌ Build failed!' }
  }
}
