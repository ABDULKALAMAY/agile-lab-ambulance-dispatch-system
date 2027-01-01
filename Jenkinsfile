pipeline {
    agent any

    stages {
        stage('Build') {
            steps { script { if (isUnix()) { sh 'mvn clean compile' } else { bat 'mvn clean compile' } } }
        }
        stage('Test') {
            steps { script { if (isUnix()) { sh 'mvn test' } else { bat 'mvn test' } } }
            post {
                always { junit '**/target/surefire-reports/*.xml' }
            }
        }
        stage('Package') {
            steps { script { if (isUnix()) { sh 'mvn package -DskipTests' } else { bat 'mvn package -DskipTests' } } }
        }
    }
    post {
        success { echo 'Build and tests passed.' }
        failure { echo 'Build failed; check console output.' }
    }
}
