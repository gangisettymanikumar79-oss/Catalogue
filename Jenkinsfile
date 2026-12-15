pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }

    environment {
        acc_id    = "218897024457"   // must match your ECR account
        project   = "roboshop"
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
                    if (!packageJson.version) {
                        error 'package.json has no "version" field'
                    }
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
        stage('SonarQube Analysis') {
            steps {
                // 'My SonarQube Server' must match the name configured in Jenkins System Settings
                withSonarQubeEnv('sonar-server') {
                    sh "${tool 'sonar-8'}/bin/sonar-scanner"
                }
            }
        }

        stage('Docker Build') {
            steps {
                withAWS(credentials: 'aws-creds', region: 'us-east-1') {
                    sh """
                        aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${env.acc_id}.dkr.ecr.us-east-1.amazonaws.com
                        docker build -t ${env.acc_id}.dkr.ecr.us-east-1.amazonaws.com/${env.project}/${env.component}:${env.appVersion} .
                        docker push ${env.acc_id}.dkr.ecr.us-east-1.amazonaws.com/${env.project}/${env.component}:${env.appVersion}
                    """
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo "Deploying ${component}:${appVersion}"'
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





  

