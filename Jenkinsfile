
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        AWS_REGION       = 'ap-south-1'
        AWS_ACCOUNT_ID   = '870910399896'
        ECR_REPOSITORY   = 'simple-webapp'

        ECR_REGISTRY     = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        IMAGE_NAME       = "${ECR_REGISTRY}/${ECR_REPOSITORY}"

        K8S_NAMESPACE    = 'dev'
        DEPLOYMENT_NAME  = 'simple-webapp'

        BASTION_USER     = 'ubuntu'
        BASTION_HOST     = '10.0.1.126'

        K8S_USER         = 'ubuntu'
        K8S_HOST         = '10.0.3.16'

        APP_DIRECTORY    = 'app'
        MANIFEST_DIR     = 'k8s'
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm

                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "${BUILD_NUMBER}-${GIT_COMMIT_SHORT}"
                    env.FULL_IMAGE = "${IMAGE_NAME}:${IMAGE_TAG}"
                }

                echo "Building image: ${FULL_IMAGE}"
            }
        }

        stage('Validate Project') {
            steps {
                sh '''
                    set -eu

                    test -f "${APP_DIRECTORY}/Dockerfile"
                    test -f "${APP_DIRECTORY}/app.py"
                    test -f "${APP_DIRECTORY}/requirements.txt"

                    test -f "${MANIFEST_DIR}/deployment.yaml"
                    test -f "${MANIFEST_DIR}/service.yaml"
                    test -f "${MANIFEST_DIR}/ingress.yaml"

                    echo "Project files validated successfully."
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -eu

                    docker build \
                        -t "${FULL_IMAGE}" \
                        -f "${APP_DIRECTORY}/Dockerfile" \
                        "${APP_DIRECTORY}"
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    set -eu

                    trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        "${FULL_IMAGE}"
                '''
            }
        }

        stage('Login to AWS ECR') {
            steps {
                sh '''
                    set -eu

                    aws ecr get-login-password \
                        --region "${AWS_REGION}" |
                    docker login \
                        --username AWS \
                        --password-stdin "${ECR_REGISTRY}"
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    set -eu

                    docker push "${FULL_IMAGE}"

                    echo "Image pushed successfully: ${FULL_IMAGE}"
                '''
            }
        }

        stage('Prepare Kubernetes Manifests') {
            steps {
                sh '''
                    set -eu

                    mkdir -p deploy

                    cp "${MANIFEST_DIR}/deployment.yaml" deploy/
                    cp "${MANIFEST_DIR}/service.yaml" deploy/
                    cp "${MANIFEST_DIR}/ingress.yaml" deploy/

                    sed "s|IMAGE_PLACEHOLDER|${FULL_IMAGE}|g" \
                        deploy/deployment.yaml > deploy/deployment-updated.yaml

                    mv deploy/deployment-updated.yaml deploy/deployment.yaml

                    grep -q "${FULL_IMAGE}" deploy/deployment.yaml

                    echo "Kubernetes manifests prepared successfully."
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sshagent(credentials: ['devops-deploy-key']) {
                    sh '''
                        set -eu

                        SSH_OPTIONS="-o StrictHostKeyChecking=yes"
                        DEPLOY_DIR="/tmp/simple-webapp-deploy-${BUILD_NUMBER}"

                        echo "Copying manifests to Kubernetes EC2..."

                        ssh ${SSH_OPTIONS} \
                            -J ${BASTION_USER}@${BASTION_HOST} \
                            ${K8S_USER}@${K8S_HOST} \
                            "mkdir -p '${DEPLOY_DIR}'"

                        scp ${SSH_OPTIONS} \
                            -o ProxyJump=${BASTION_USER}@${BASTION_HOST} \
                            deploy/deployment.yaml \
                            deploy/service.yaml \
                            deploy/ingress.yaml \
                            ${K8S_USER}@${K8S_HOST}:${DEPLOY_DIR}/

                        echo "Connecting to Kubernetes EC2..."

                        ssh ${SSH_OPTIONS} \
                            -J ${BASTION_USER}@${BASTION_HOST} \
                            ${K8S_USER}@${K8S_HOST} \
                            "BUILD_NUMBER=${BUILD_NUMBER} bash -s" <<'REMOTE'

                        set -eu

                        DEPLOY_DIR="/tmp/simple-webapp-deploy-${BUILD_NUMBER}"

                        echo "Checking AWS identity..."
                        aws sts get-caller-identity

                        echo "Checking Kubernetes cluster..."
                        sudo kubectl get nodes

                        echo "Creating namespace..."
                        sudo kubectl create namespace dev \
                            --dry-run=client -o yaml | sudo kubectl apply -f -

                        echo "Getting ECR authentication token..."
                        ECR_PASSWORD=$(aws ecr get-login-password \
                            --region ap-south-1)

                        echo "Creating or updating ECR pull secret..."
                        sudo kubectl create secret docker-registry ecr-registry \
                            --docker-server=870910399896.dkr.ecr.ap-south-1.amazonaws.com \
                            --docker-username=AWS \
                            --docker-password="$ECR_PASSWORD" \
                            --namespace=dev \
                            --dry-run=client -o yaml | sudo kubectl apply -f -

                        unset ECR_PASSWORD

                        echo "Deploying application..."
                        sudo kubectl apply -f "${DEPLOY_DIR}/deployment.yaml"
                        sudo kubectl apply -f "${DEPLOY_DIR}/service.yaml"
                        sudo kubectl apply -f "${DEPLOY_DIR}/ingress.yaml"

                        echo "Waiting for deployment rollout..."
                        sudo kubectl rollout status \
                            deployment/simple-webapp \
                            -n dev \
                            --timeout=180s

                        echo "Checking pods..."
                        sudo kubectl get pods -n dev -o wide

                        echo "Checking services..."
                        sudo kubectl get services -n dev

                        echo "Checking ingress..."
                        sudo kubectl get ingress -n dev

                        rm -rf "${DEPLOY_DIR}"

                        echo "Kubernetes deployment completed successfully."

                        REMOTE
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Application deployed successfully."
            echo "Docker Image: ${FULL_IMAGE}"
            echo "Namespace: ${K8S_NAMESPACE}"
        }

        failure {
            echo "FAILED: Jenkins pipeline execution failed."
            echo "Check the failed stage in Console Output."
        }

        always {
            sh 'docker logout "${ECR_REGISTRY}" || true'
            sh 'docker image prune -f || true'
            cleanWs()
        }
    }
}
