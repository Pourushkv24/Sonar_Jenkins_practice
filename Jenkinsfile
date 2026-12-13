pipeline {
    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven3'
    }

    environment {
        SONAR_HOST_URL = 'http://localhost:9000'
        GIT_REPO_URL   = 'https://github.com/Pourushkv24/Sonar_Jenkins_practice.git'
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Checking out source code from ${GIT_REPO_URL}..."
                git branch: 'main', url: 'https://github.com/Pourushkv24/Sonar_Jenkins_practice.git'
            }
        }

        stage('Build & Test') {
            steps {
                echo 'Compiling and running JUnit tests...'
                bat 'mvn clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Running SonarQube code quality scan...'
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    bat 'mvn sonar:sonar -Dsonar.token=%SONAR_TOKEN%'
                }
            }
        }
    }

  post {
        always {
            junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
        }
        success {
            echo 'Build, Tests, and SonarQube Analysis succeeded!'
        }
        failure {
            echo 'Pipeline failed. Check the Jenkins Console Output.'
        }
    }
 }