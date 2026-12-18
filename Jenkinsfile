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
                sh '''
                    PORT=18080 java -jar app.jar &
                    pid=$!

                    trap 'kill "$pid" 2>/dev/null || true' EXIT

                    response=$(curl --retry 10 --retry-connrefused --retry-delay 1 -fsS http://localhost:18080/)

                    test "$response" = "Hello Jenkins V2"
                '''
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'app.jar'
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t cicd-practice:${BUILD_NUMBER} .'
            }
        }
    }
}