pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
     /* environment { 
        COURSE = 'jenkins'
    } */
    /* environment { 
        PROJECT = 'nginx'
        
    } */
    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES') 
    }
    /* parameters {
        string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
        text(name: 'BIOGRAPHY', defaultValue: '', description: 'Enter some information about the person')
        booleanParam(name: 'TOGGLE', defaultValue: true, description: 'Toggle this value')
        choice(name: 'CHOICE', choices: ['One', 'Two', 'Three'], description: 'Pick something')
        password(name: 'PASSWORD', defaultValue: 'SECRET', description: 'Enter a password')
    } */
    stages {
        stage('Read version'){
            steps{
                script {
                    def packageJson = readJSON file: 'package.json'
                    // Extract the version property
                    appVersion = packageJson.version
                    echo "The application version is: ${appVersion}"
                }
            }
        }
    }    
    stages {
        stage('Build') {
            steps {
                script {
                    sh """
                        echo "Building"
                        echo "COURSE is :${COURSE}"
                        // echo "Hello ${params.PERSON}"
                        // echo "Biography: ${params.BIOGRAPHY}"
                        // echo "Toggle: ${params.TOGGLE}"
                        // echo "Choice: ${params.CHOICE}"
                        // echo "Password: ${params.PASSWORD}"
                    """
                }
            }
        }
        stage('Test') {
            steps {
                script {
                    sh """
                        echo "Testing"
                    """
                }
            }
        }
        stage('Deploy') {
            steps {
                script {
                    sh """
                        echo "Deploying"
                    """
                }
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
                echo 'I will Run when it is failed'
            }
        }  
}


  

