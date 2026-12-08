pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Récupération du projet') {
            steps {
                checkout scm
            }
        }

        stage('Génération du livrable') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                dir('backend') {
                    withCredentials([string(
                        credentialsId: 'sonar-token',
                        variable: 'SONAR_AUTH_TOKEN'
                    )]) {
                        sh '''
                            mvn clean verify \
                            org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                            -Dsonar.projectKey=4SSA12-yassine-DevOps \
                            -Dsonar.projectName=4SSA12-yassine-DevOps \
                            -Dsonar.host.url=http://localhost:9000 \
                            -Dsonar.token=$SONAR_AUTH_TOKEN
                        '''
                    }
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
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_PASS'
                )]) {
                    sh '''
                        echo "$DH_PASS" | docker login \
                        -u "$DH_USER" --password-stdin

                        docker compose push backend frontend
                    '''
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
