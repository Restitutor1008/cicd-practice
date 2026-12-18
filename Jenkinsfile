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
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        set -eu

                        DOCKER_CONFIG=$(mktemp -d)
                        export DOCKER_CONFIG
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKER_TOKEN" |
                            docker login -u "$DOCKER_USER" --password-stdin

                        docker tag cicd-practice:${BUILD_NUMBER} \
                            ${DOCKER_USER}/cicd-practice:${BUILD_NUMBER}

                        docker push ${DOCKER_USER}/cicd-practice:${BUILD_NUMBER}
                    '''
                }
            }
        }
    }
}