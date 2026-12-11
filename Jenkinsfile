
pipeline {
    agent any

    stages {

        stage('Checkout GitHub') {
            steps {
                checkout scm
                echo 'Source code downloaded successfully'
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package JAR') {
            steps {
                bat 'mvn package'
            }
        }

        stage('Build and Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_PASSWORD'
                    )
                ]) {
                    bat 'mvn jib:build'
                }
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL - Docker image pushed to DockerHub!'
        }

        failure {
            echo 'BUILD FAILED - Check Jenkins console output'
        }
    }
}
