def dockerImageServer
def dockerImageClient

pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    environment {
        DOCKERHUB_CREDENTIALS_ID = 'dockerhub-cred'
        IMAGE_NAME_SERVER = 'linasakiss/mern-server'
        IMAGE_NAME_CLIENT = 'linasakiss/mern-client'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Server Image') {
            when {
                changeset "server/**"
            }
            steps {
                dir('server') {
                    script {
                        dockerImageServer = docker.build("${IMAGE_NAME_SERVER}:latest")
                    }
                }
            }
        }

        stage('Build Client Image') {
            when {
                changeset "client/**"
            }
            steps {
                dir('client') {
                    script {
                        dockerImageClient = docker.build("${IMAGE_NAME_CLIENT}:latest")
                    }
                }
            }
        }

        stage('Scan Images with Trivy (Server)') {
            when {
                changeset "server/**"
            }
            steps {
                script {
                    bat """
                    docker run --rm ^
                    -v %cd%:/scan ^
                    aquasec/trivy:latest image ${IMAGE_NAME_SERVER}:latest
                    """
                }
            }
        }

        stage('Scan Images with Trivy (Client)') {
            when {
                changeset "client/**"
            }
            steps {
                script {
                    bat """
                    docker run --rm ^
                    -v %cd%:/scan ^
                    aquasec/trivy:latest image ${IMAGE_NAME_CLIENT}:latest
                    """
                }
            }
        }

        stage('Push Images to Docker Hub') {
            when {
                anyOf {
                    changeset "server/**"
                    changeset "client/**"
                }
            }
            steps {
                script {
                    docker.withRegistry('', DOCKERHUB_CREDENTIALS_ID) {
                        if (dockerImageServer) {
                            dockerImageServer.push('latest')
                        }
                        if (dockerImageClient) {
                            dockerImageClient.push('latest')
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            echo "Cleaning unused Docker images and containers..."
            bat "docker system prune -af"
        }
    }
}

