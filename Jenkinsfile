pipeline{
    agent any
    environment{
        USER_NAME="DBPB2006"
    }
    stages{
        stage('cloning'){
           steps{
             checkout scm
           }
        }
        stage('pooling'){
            steps {
                sh "cat aaa.html"
            }
        }
        stage('scanning'){
            steps {
                script{
                    def shk= tool 'sonarqube'
                        withSonarQubeEnv('SonarQube'){
                             sh """${shk}/bin/sonar-scanner \
                                        -Dsonar.projectKey=git-trial \
                                         -Dsonar.projectName="git trial" \
                                            -Dsonar.sources=. """
                        }
                }
            }
        }
        stage('end'){
            steps {
                echo "done"
            }
        }
        stage('endd'){
            steps{
                echo """final done
                ddfffffdf"""
            }
        }
    }
}