pipeline {
    agent any

    stages {
        stage('Récupération du projet') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/Yassine-Jmai/4SSA12-yassine-DevOps.git'
            }
        }

        stage('Génération du livrable') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Build des images Docker') {
            steps {
                sh 'docker compose build'
            }
        }

        stage('Push des images') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh 'echo $DH_PASS | docker login -u $DH_USER --password-stdin'
                    sh 'docker compose push backend frontend'
                }
            }
        }

        stage('Déploiement') {
            steps {
                sh 'docker compose up -d'
            }
        }
    }
}
