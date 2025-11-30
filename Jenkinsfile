pipeline{
    agent any
    tools{
        maven 'Maven-3.6.3'
        jdk 'JDK17'
    }
    stages{
        stage('Checkout'){
            steps{
                checkout scm
            }
        stage('Build'){
            steps{
                bat 'mvn clean package'
            }
        stage('Archive Artifacts'){
            steps{
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }
}