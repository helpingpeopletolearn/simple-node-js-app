pipeline {
  agent any
  stages {
    stage('Fetch Code') {
      steps {
        git(url: 'https://github.com/helpingpeopletolearn/simple-node-js-app.git', branch: 'main')
        tool(name: 'nodejs', type: 'node')
      }
    }

    stage('Install dep') {
      steps {
        sh 'npm install'
      }
    }

    stage('Run App') {
      steps {
        sh 'npm start'
      }
    }

  }
}