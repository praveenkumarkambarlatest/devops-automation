pipeline {
    agent any
    tools {
        maven 'Apache Maven'
    }
    stages {
        stage('Build') {
            steps {
                checkout scmGit(
                    branches: [[name: '*/main']],
                    extensions: [],
                    userRemoteConfigs: [
                        [credentialsId: 'b745feac-8773-4f52-bb6f-a8b96b8f4726', url: 'https://github.com/praveenkumarkambarlatest/devops-automation']
                    ]
                )
                bat 'mvn clean install'
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    bat 'docker build -t praveendocker47/devops-automation .'
                }
            }
        }
        stage('Push image to Hub') {
            steps {
                script {
                    withCredentials([string(credentialsId: 'DockerHubSecret', variable: 'DockerHubSecret')]) {
                        bat "docker login -u praveendocker47 -p ${DockerHubSecret}"
                    }
                    bat 'docker push praveendocker47/devops-automation'
                }
            }
        }
    }
}