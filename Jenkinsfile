pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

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
        stage('Update Deployment') {
            steps {
                dir("${pwd(tmp: true)}/cicd-deployment") {
                    deleteDir()

                    sh '''
                        set -eu

                        git clone --depth 1 --branch main https://github.com/Restitutor1008/cicd-deployment.git .

                        image=restitutor1008/cicd-practice
                        pattern="^([[:blank:]]*image:[[:blank:]]+)$image:[0-9]+[[:blank:]]*$"

                        if [ "$(grep -Ec "$pattern" deployment.yaml)" != 1 ]; then
                            echo "Expected exactly one $image tag in deployment.yaml" >&2
                            exit 1
                        fi

                        sed -i -E "s|$pattern|\\1$image:$BUILD_NUMBER|" deployment.yaml

                        if git diff --quiet -- deployment.yaml; then
                            echo "Already using $image:$BUILD_NUMBER"
                        else
                            git diff -- deployment.yaml
                            git add -- deployment.yaml
                            git -c user.name=Jenkins -c user.email=jenkins@localhost commit -m "Deploy $image:$BUILD_NUMBER"
                        fi
                    '''

                    withCredentials([gitUsernamePassword(
                        credentialsId: 'github-credentials',
                        gitToolName: 'Default'
                    )]) {
                        sh 'git push origin HEAD:main'
                    }
                }
            }
        }
    }
}