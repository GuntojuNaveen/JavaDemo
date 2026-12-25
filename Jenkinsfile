pipeline {

    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    stages {

        stage('Build Application') {
            steps {
                echo 'Building the application'
                sh 'mvn clean package'
            }
        }

        stage('Run Application') {
            steps {
                echo 'running the application'
                sh 'java -cp target/classes com.example.App'
            }
        }
        stage('Test the application'){
              steps{
                  echo 'testing the code'
                  sh 'mvn test'
              }
    }
}
}
