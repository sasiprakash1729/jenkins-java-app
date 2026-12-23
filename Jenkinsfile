pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading resources from GitHub'
                checkout scm
            }
        }
        stage('Check Java') {
            steps {
                sh 'java --version'
                sh 'javac --version'
            }
        }
        stage('Compile Java code') {
            steps {
                echo 'Compiling Helloapp.java'
                sh 'javac Helloapp.java'
            }
        }
        stage('Run Java code') {
            steps {
                echo 'Executing Helloapp'
                sh 'java Helloapp'
            }
        }
    }
}
