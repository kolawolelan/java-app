pipeline {
     agent any

     tools {
        maven 'maven3'
        jdk 'jdk17'
     }

     stages {
        stage('checkout code') {
            steps {
                checkout scm
            }
        }

        stage{'Build Java Application'} {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage{'Build Docker Image'} {
            steps {
                sh 'docker build -t kolawolejoseph/my-jave-app:v1 .'

            }

        }

        stage{'Push Docker Image'} {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'DOKER_LOGIN',
                    usernameVariable: 'USERNAME',
                    passwordVariable: 'PASSWORD'
                )]) {
                    sh """
                       echo $PASSWORD | docker login -u $USERNAME --password-stdin
                       docker push kolawolejoseph/my-java-app:v1
                       docker logout
                       """
                }
                
            }
        }


     }

    post {
        success {
            echo '✅ Build and Docker image-push successful'
        }
        failure {
            echo '❌ Build failed, check the logs for details'
        }
    }


}