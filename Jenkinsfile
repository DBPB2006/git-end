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