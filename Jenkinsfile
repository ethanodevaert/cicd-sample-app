node {
    stage('Checkout') {
        checkout scm
    }

    stage('Build and deploy') {
        sh 'bash ./sample-app.sh'
    }

    stage('Test') {
        sh 'sleep 5'
        sh 'curl -s http://172.16.0.10:5050/ | grep "You are calling me from"'
    }
}