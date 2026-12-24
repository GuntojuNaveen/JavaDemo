pipeline {

    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    stages {

        stage('Build Application') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Run Application') {
            steps {
                sh 'java -cp target/classes com.example.App'
            }
        }
        stage('Test the application'){
              steps{
                  sh 'mvn test'
              }
    }
}
}
