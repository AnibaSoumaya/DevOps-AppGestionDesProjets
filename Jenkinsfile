pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = 'soumayaaniba'
        IMAGE_NAME = 'backend-app'
        IMAGE_TAG = 'latest'
    }

    stages {
        stage('Build & Test Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                    sh "docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh "docker push ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                docker network create app-network || true
                if [ ! "$(docker ps -q -f name=^mysql$)" ]; then
                    if [ "$(docker ps -aq -f status=exited -f name=^mysql$)" ]; then
                        docker rm mysql
                    fi
                    docker run -d --name mysql --network app-network \
                        -e MYSQL_ROOT_PASSWORD=root \
                        -e MYSQL_DATABASE=test_db \
                        -p 3306:3306 mysql:8.0
                    sleep 15
                fi
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh """
                docker stop ${IMAGE_NAME} || true
                docker rm ${IMAGE_NAME} || true
                docker pull ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                docker run -d --name ${IMAGE_NAME} --network app-network \
                    -p 8081:8080 \
                    -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true \
                    -e SPRING_DATASOURCE_USERNAME=root \
                    -e SPRING_DATASOURCE_PASSWORD=root \
                    ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }

        stage('Vérification avec logs') {
            steps {
                sh '''
                sleep 10
                docker ps
                docker logs backend-app
                '''
            }
        }
    }
}
