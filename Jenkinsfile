pipeline {
    agent any

    environment {
        DOCKER_USER = "abdullahahmed1101076"
        IMAGE_TAG   = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Prepare Runtime Secrets') {
            steps {
                withCredentials([
                    string(credentialsId: 'dataflow-jwt-secret', variable: 'JWT_SECRET'),
                    string(credentialsId: 'dataflow-jwt-refresh-secret', variable: 'JWT_REFRESH_SECRET')
                ]) {
                    sh '''
                        umask 077
                        cat > backend/.env <<EOF
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb://mongo:27017/dataflow
JWT_SECRET=$JWT_SECRET
JWT_EXPIRES_IN=15m
JWT_REFRESH_SECRET=$JWT_REFRESH_SECRET
JWT_REFRESH_EXPIRES_IN=7d
FRONTEND_URL=http://localhost:3000
EOF
                    '''
                }
            }
        }

        stage('Build Images') {
            steps {
                sh '''
                docker compose build

                docker tag ${DOCKER_USER}/dataflow-backend:latest \
                           ${DOCKER_USER}/dataflow-backend:${IMAGE_TAG}

                docker tag ${DOCKER_USER}/dataflow-frontend:latest \
                           ${DOCKER_USER}/dataflow-frontend:${IMAGE_TAG}
                '''
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                }
            }
        }

        stage('Push Images') {
            steps {
                sh '''
                docker push ${DOCKER_USER}/dataflow-backend:latest
                docker push ${DOCKER_USER}/dataflow-backend:${IMAGE_TAG}

                docker push ${DOCKER_USER}/dataflow-frontend:latest
                docker push ${DOCKER_USER}/dataflow-frontend:${IMAGE_TAG}
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                kubectl set image deployment/backend \
                    backend=${DOCKER_USER}/dataflow-backend:${IMAGE_TAG}

                kubectl set image deployment/frontend \
                    frontend=${DOCKER_USER}/dataflow-frontend:${IMAGE_TAG}

                kubectl rollout status deployment/backend
                kubectl rollout status deployment/frontend
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                echo "========== Deployments =========="
                kubectl get deployments

                echo "========== Pods =========="
                kubectl get pods

                echo "========== Services =========="
                kubectl get services

                echo "========== Images =========="
                kubectl describe deployment backend | grep Image
                kubectl describe deployment frontend | grep Image
                '''
            }
        }
    }

    post {
        always {
            sh 'docker image ls'
        }

        success {
            echo '✅ CI/CD Pipeline completed successfully!'
        }

        failure {
            echo '❌ CI/CD Pipeline failed!'
        }
    }
}
