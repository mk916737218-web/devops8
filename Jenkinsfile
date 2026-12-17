pipeline {
    agent any
    stages {
        stage('Build') {
            steps { bat 'mvn clean package' }
        }
        stage('Run') {
            steps { bat 'java -jar target\\devops8-1.0-SNAPSHOT.jar' }
        }
        stage('Archive Artifact') {
            steps { archiveArtifacts artifacts: 'target/*.jar', fingerprint: true }
        }
    }
}