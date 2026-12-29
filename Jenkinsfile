pipeline{
    agents any
    Environment{
        USER_NAME="DBPB2006"
    }
    Stages{
        stage('cloning'){
           steps{
             sh "git clone https://github.com/${USER_NAME}/git-end.git"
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
    }
}