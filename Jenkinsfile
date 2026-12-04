pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    triggers {
        githubPush()
    }

    environment {
        DOCKER_HUB_USER    = 'hasdryball'
        BACKEND_IMAGE      = "${DOCKER_HUB_USER}/backend"
        FRONTEND_IMAGE     = "${DOCKER_HUB_USER}/frontend"
        IMAGE_TAG          = "${env.BUILD_NUMBER}"
        K8S_NAMESPACE      = 'devops'
        DOCKER_CREDS_ID    = 'docker-hub-creds'
        SONAR_CREDS_ID     = 'sonar-token'
        KUBECONFIG_CREDS   = 'minikube-kubeconfig'
        SONAR_HOST_URL     = 'http://192.168.100.132:9000'
        SONAR_PROJECT_KEY  = 'DevOps-AppGestionDesProjets'
        SONAR_PROJECT_NAME = 'DevOps-AppGestionDesProjets'
        SONAR_CONTAINER    = 'sonarqube'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log --oneline -3'
            }
        }

        // === Start SonarQube EARLY (no wait) ===
        stage('Start SonarQube') {
            steps {
                sh '''
                    set -e
                    echo "==> SonarQube (no wait here)"
                    if docker container inspect "$SONAR_CONTAINER" >/dev/null 2>&1; then
                        docker start "$SONAR_CONTAINER" || true
                    else
                        docker run -d --name sonarqube -p 9000:9000 \
                            -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
                            sonarqube:latest
                    fi
                '''
            }
        }

        stage('Backend - Build & Test') {
            steps {
                dir('backend') {
                    sh 'mvn -B clean package -Dtest="!BackendApplicationTests" -DfailIfNoTests=false'
                }
            }
        }

        stage('Frontend - Build') {
            steps {
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run build -- --configuration production'
                }
            }
        }

        // === Catch SonarQube right before it's needed ===
        stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: env.SONAR_CREDS_ID, variable: 'SONAR_TOKEN')]) {
                    sh '''
                        echo "==> Waiting for SonarQube to be UP at ${SONAR_HOST_URL}"
                        for i in $(seq 1 120); do
                            if curl -sf "$SONAR_HOST_URL/api/system/status" | grep -q '"status":"UP"'; then
                                echo "SonarQube ready"; break
                            fi
                            if [ "$i" -eq 120 ]; then echo "SonarQube not ready"; exit 1; fi
                            sleep 3
                        done
                    '''
                    dir('backend') {
                        sh '''
                            mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                                -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                                -Dsonar.projectName="${SONAR_PROJECT_NAME}" \
                                -Dsonar.host.url=${SONAR_HOST_URL} \
                                -Dsonar.token=${SONAR_TOKEN} \
				-DskipTests
                        '''
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    set -e
                    echo "==> Building backend image ${BACKEND_IMAGE}:${IMAGE_TAG}"
                    docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} -t ${BACKEND_IMAGE}:latest ./backend
                    echo "==> Building frontend image ${FRONTEND_IMAGE}:${IMAGE_TAG}"
                    docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} -t ${FRONTEND_IMAGE}:latest ./frontend
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: env.DOCKER_CREDS_ID,
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh 'docker push --all-tags ${BACKEND_IMAGE}'
                    sh 'docker push --all-tags ${FRONTEND_IMAGE}'
                    sh 'docker logout || true'
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withKubeConfig(credentialsId: env.KUBECONFIG_CREDS, namespace: env.K8S_NAMESPACE) {
                    sh '''
                        set -e
                        echo "==> Ensuring namespace exists"
                        kubectl get namespace ${K8S_NAMESPACE} >/dev/null 2>&1 || kubectl create namespace ${K8S_NAMESPACE}

                        echo "==> Applying manifests"
                        kubectl apply -f mysql-deployment.yaml
                        kubectl apply -f spring-deployment.yaml
                        kubectl apply -f frontend-deployment.yaml

                        echo "==> Updating image tags to ${IMAGE_TAG}"
                        kubectl set image deployment/spring-boot spring-boot=${BACKEND_IMAGE}:${IMAGE_TAG} -n ${K8S_NAMESPACE}
                        kubectl set image deployment/frontend frontend=${FRONTEND_IMAGE}:${IMAGE_TAG} -n ${K8S_NAMESPACE}

                        echo "==> Waiting for rollout"
                        kubectl rollout status deployment/mysql -n ${K8S_NAMESPACE} --timeout=180s
                        kubectl rollout status deployment/spring-boot -n ${K8S_NAMESPACE} --timeout=180s
                        kubectl rollout status deployment/frontend -n ${K8S_NAMESPACE} --timeout=120s
                    '''
                }
            }
        }

        stage('Smoke Test') {
            steps {
                withKubeConfig(credentialsId: env.KUBECONFIG_CREDS, namespace: env.K8S_NAMESPACE) {
                    sh '''
                        set -e
                        MINIKUBE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
                        echo "==> Minikube IP: ${MINIKUBE_IP}"

                        echo "==> Backend health"
                        curl -sf "http://${MINIKUBE_IP}:30081/entreprise/all" | head -c 200
                        echo

                        echo "==> Frontend proxy chain"
                        curl -sf "http://${MINIKUBE_IP}:30080/entreprise/all" | head -c 200
                        echo

                        echo "==> Pods"
                        kubectl get pods -n ${K8S_NAMESPACE}
                    '''
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
            archiveArtifacts artifacts: 'frontend/dist/**', fingerprint: true, allowEmptyArchive: true
            withCredentials([string(credentialsId: 'notify-email', variable: 'MAIL_TO')]) {
                emailext to: env.MAIL_TO,
                         subject: "BUILD SUCCESS - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                         body: "URL: ${env.BUILD_URL}\nStatus: SUCCESS\nDeployed: ${BACKEND_IMAGE}:${IMAGE_TAG}, ${FRONTEND_IMAGE}:${IMAGE_TAG}\nNamespace: ${K8S_NAMESPACE}",
                         attachLog: true
            }
        }
        failure {
            withCredentials([string(credentialsId: 'notify-email', variable: 'MAIL_TO')]) {
                emailext to: env.MAIL_TO,
                         subject: "BUILD FAILED - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                         body: "Console: ${env.BUILD_URL}console",
                         attachLog: true
            }
        }
        always {
            sh "docker rmi ${BACKEND_IMAGE}:${IMAGE_TAG} ${FRONTEND_IMAGE}:${IMAGE_TAG} || true"
        }
    }
}
