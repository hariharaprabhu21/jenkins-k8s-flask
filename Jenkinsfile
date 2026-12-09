pipeline {
    agent { label 'docker' }

    environment {
        IMAGE     = 'hariharaprabhu21/jenkins-k8s-flask'
        NAMESPACE = 'flask-k8s'
        APP_URL   = 'http://host.docker.internal:30090'
    }

    options {
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
    }

    stages {
        stage('Set Tag') {
            steps {
                script {
                    env.TAG = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
                }
                echo "Image tag: ${env.TAG}"
            }
        }

        stage('Unit Tests') {
            agent {
                docker {
                    image 'python:3.12-slim'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    python -m venv .venv
                    . .venv/bin/activate
                    pip install --no-cache-dir -r requirements-dev.txt
                    pytest -v --junitxml=report.xml
                '''
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'report.xml'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build --build-arg APP_VERSION=$TAG -t $IMAGE:$TAG .'
            }
        }

        stage('Validate Manifests') {
            steps {
                withCredentials([file(credentialsId: 'k8s-deployer-kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        sed "s|IMAGE_TAG|$TAG|" k8s/app/deployment.yaml > deployment.rendered.yaml
                        kubectl apply --dry-run=server -f deployment.rendered.yaml -f k8s/app/service.yaml
                    '''
                }
            }
        }

        stage('Push Image') {
            when { branch 'main' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    retry(3) {
                        sh 'docker push $IMAGE:$TAG'
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            when { branch 'main' }
            steps {
                withCredentials([file(credentialsId: 'k8s-deployer-kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        sed "s|IMAGE_TAG|$TAG|" k8s/app/deployment.yaml > deployment.rendered.yaml
                        kubectl apply -f deployment.rendered.yaml -f k8s/app/service.yaml
                        kubectl annotate deployment/flask-app -n $NAMESPACE --overwrite \
                          kubernetes.io/change-cause="Jenkins $JOB_NAME #$BUILD_NUMBER image $TAG"
                    '''
                    script {
                        try {
                            sh 'kubectl rollout status deployment/flask-app -n $NAMESPACE --timeout=120s'
                        } catch (err) {
                            echo 'Rollout failed. Rolling back to the previous version.'
                            sh '''
                                kubectl get pods -n $NAMESPACE -o wide || true
                                kubectl rollout undo deployment/flask-app -n $NAMESPACE
                                kubectl rollout status deployment/flask-app -n $NAMESPACE --timeout=120s
                            '''
                            error("Deployment of ${env.TAG} failed and was rolled back")
                        }
                    }
                }
            }
        }

        stage('Smoke Test') {
            when { branch 'main' }
            steps {
                retry(5) {
                    sh '''
                        sleep 3
                        curl -fsS $APP_URL/health
                        curl -fsS $APP_URL/version | grep "$TAG"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
            sh 'docker image rm $IMAGE:$TAG || true'
            deleteDir()
        }
        success {
            echo "SUCCESS: ${env.TAG}"
        }
        failure {
            echo "FAILED: check the stage logs above"
        }
    }
}