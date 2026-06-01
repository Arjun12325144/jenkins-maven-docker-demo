pipeline {

    agent any

    environment {

        IMAGE_NAME = "arjun12325144/demo-app"
    }

    stages {

        stage('Checkout') {

            steps {
                git 'https://github.com/Arjun12325144/jenkins-maven-docker-demo.git'
            }
        }

        stage('Build') {

            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {

            steps {
                sh 'mvn test'
            }
        }

        stage('Docker Build') {

            steps {

                script {

                    docker.build("${IMAGE_NAME}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Docker Push') {

            steps {

                script {

                    docker.withRegistry(
                        '',
                        'dockerhub'
                    ) {

                        docker.image("${IMAGE_NAME}:${BUILD_NUMBER}").push()
                    }
                }
            }
        }
    }

    post {

        always {

            junit 'target/surefire-reports/*.xml'
        }
    }
}