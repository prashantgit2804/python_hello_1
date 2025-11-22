pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/prashantgit2804/python_hello_1.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'sudo docker build -t python_hello_student_1:latest .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                if [ $(sudo docker ps -q -f name=python_hello_1) ]; then
                    sudo docker stop python_hello_1
                    sudo docker rm python_hello_1
                fi
                '''
            }
        }

        stage('Run New Container') {
            steps {
                sh 'sudo docker run -d -p 5000:5000 python_hello_1:latest'
            }
        }

        stage('Test App') {
            steps {
                sh 'curl -I http://localhost:5000'
            }
        }
    }
}
