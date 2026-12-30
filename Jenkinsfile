pipeline {
    agent any
    tools { maven 'Maven3' }
    triggers { githubPush() }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps {
                script {
                    if (isUnix()) { sh 'mvn -B clean package' }
                    else { bat 'mvn -B clean package' }
                }
            }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'target/*.jar', fingerprint: true }
        }
    }

    // Optional email: set up SMTP in Jenkins, put your address below, then uncomment.
    // post {
    //     success { mail to: 'you@example.com', subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}", body: "${env.BUILD_URL}" }
    //     failure { mail to: 'you@example.com', subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}", body: "${env.BUILD_URL}" }
    // }
}
