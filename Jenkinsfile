
pipeline {
    agent any

    environment {
        USER_NAME = "DBPB2006"
    }

    stages {

        stage('cloning') {
            steps {
                checkout scm
            }
        }

        stage('pooling') {
            steps {
                sh "cat aaa.html"
            }
        }

        stage('scanning') {
            steps {
                script {
                    def shk = tool 'sonarqube'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${shk}/bin/sonar-scanner \
                            -Dsonar.projectKey=git-trial \
                            -Dsonar.projectName="git trial" \
                            -Dsonar.sources=.
                        """
                    }
                }
            }
        }

        stage('docker build') {
            steps {
                sh "docker build -t ht:latest ."
            }
        }

        stage('docker and trivy') {
            steps {
                sh """
                    /opt/homebrew/bin/trivy image \
                    --exit-code 0 \
                    --severity HIGH,CRITICAL \
                    --format json \
                    --output rep.json \
                    ht:latest
                """
            }
            post {
                always {
                    archiveArtifacts artifacts: 'rep.json',
                                     allowEmptyArchive: true
                }
            }
        }

        stage('end') {
            steps {
                echo "done"
            }
        }
    }
}
