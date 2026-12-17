pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'mkdir -p build'
                sh 'javac -d build Main.java'
                sh 'jar --create --file app.jar --main-class Main -C build .'
            }
        }

        stage('Test') {
            steps {
                sh 'test "$(java -jar app.jar)" = "Hello Jenkins"'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'app.jar'
            }
        }
    }
}