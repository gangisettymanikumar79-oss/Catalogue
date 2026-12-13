pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
    environment {
        def appVersion = ""
        acc_id = "160885265516"
        project = "roboshop"
        component = "catalogue"
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }

    stages {
        stage('Read version') {
            steps {
                script {
                    def packageJson = readJSON file: 'package.json'
                    env.appVersion = packageJson.version
                    echo "The application version is: ${env.appVersion}"
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    // in this block we get aws authentication
                    withAWS(credentials: 'aws-creds', region: 'us-east-1') {
                        sh """
                            aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${acc_id}.dkr.ecr.us-east-1.amazonaws.com
                            docker build -t ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion} .
                        """
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo "Deploying catalogue:${appVersion}"'
            }
        }
    }

    post {
        always {
            echo 'I will always say Hello again!'
        }
        success {
            echo 'I will run when success'
        }
        failure {
            echo 'I will run when it has failed'
        }
    }
}


  

