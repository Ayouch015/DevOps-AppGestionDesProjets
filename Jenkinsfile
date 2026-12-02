pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-credentials',
                    url: 'https://github.com/Ayouch015/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Clean') {
            steps {
                dir('backend') {
                    bat 'mvn clean'
                }
            }
        }

        stage('Compile') {
            steps {
                dir('backend') {
                    bat 'mvn compile'
                }
            }
        }

        stage('Unit Tests') {
            steps {
                dir('backend') {
                    bat 'mvn test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package JAR') {
            steps {
                dir('backend') {
                    bat 'mvn package -DskipTests'
                }
            }
            post {
                success {
                    archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
                }
            }
        }
    }

    post {
        success { echo 'Pipeline CI reussi' }
        failure { echo 'Pipeline CI en echec' }
    }
}