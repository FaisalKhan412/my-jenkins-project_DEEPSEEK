pipeline {
    agent any

    stages {
        stage('Greet from GitHub') {
            steps {
                echo 'Hello, Faisal! This job is running from a Jenkinsfile in your GitHub repository.'
            }
        }
        stage('Show Time') {
            steps {
                bat 'echo "The current time is %date% %time%"'
            }
        }
    }
}