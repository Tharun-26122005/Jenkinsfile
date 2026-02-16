pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Pull code from GitHub
                checkout scm
            }
        }

        stage('Compile') {
            steps {
                // Compile Java (fails build if javac errors)
                bat 'javac Hello.java'
            }
        }

        stage('Run') {
            steps {
                // Run compiled program
                bat 'java Hello'
            }
        }
    }

    post {
        success {
            // Archive build outputs
            archiveArtifacts artifacts: '*.class', fingerprint: true
            echo '✅ CI Pipeline Successful'
        }
        failure {
            echo '❌ CI Pipeline Failed'
        }
        always {
            echo '🔁 CI Pipeline Finished'
        }
    }
}
