pipeline {
    agent any

    environment {
        IMAGE_NAME = "hw-java-app"
        CONTAINER_NAME = "hw-java-container"
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building Docker image...'
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Automation Tests') {
            steps {
                echo 'Testing Java application...'
                sh '''
                    OUTPUT=$(docker run --rm ${IMAGE_NAME}:${BUILD_NUMBER})
                    echo "$OUTPUT"
                    echo "$OUTPUT" | grep -q "Hello, World - for jenkins- for example-3335661454"
                '''
            }
        }

        stage('Code Quality') {
            steps {
                echo 'Checking Docker image...'
                sh '''
                    docker image inspect ${IMAGE_NAME}:${BUILD_NUMBER} >/dev/null
                    echo "Docker image exists. Strict Java compilation was performed during the Docker build."
                '''
            }
        }

        stage('Deploy to Local Docker') {
            steps {
                echo 'Deploying application...'
                sh '''
                    docker rm -f ${CONTAINER_NAME} 2>/dev/null || true
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
