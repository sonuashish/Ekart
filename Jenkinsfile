pipeline {
    agent any

    environment {
        AWS_REGION       = 'ap-south-1'
        EKS_CLUSTER      = 'project-cluster'
        ECR_REPOSITORY   = 'ekart'

        K8S_NAMESPACE    = 'ekart'
        DEPLOYMENT_NAME  = 'ekart-deployment'
        CONTAINER_NAME   = 'ekart'

        SCANNER_HOME = tool 'sonar-scanner'
        SONAR_PROJECT_KEY = 'EKART'
    }

    tools {
        maven 'maven3'
        jdk 'jdk-8'
    }

    stages {

        // ==========================================
        // 1. SOURCE CODE CHECKOUT
        // ==========================================

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sonuashish/Ekart.git'

                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short=7 HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG =
                        "${env.BUILD_NUMBER}-${env.GIT_COMMIT_SHORT}"

                    env.AWS_ACCOUNT_ID = sh(
                        script: '''
                            aws sts get-caller-identity \
                              --query Account \
                              --output text
                        ''',
                        returnStdout: true
                    ).trim()

                    env.ECR_REGISTRY =
                        "${env.AWS_ACCOUNT_ID}.dkr.ecr.${env.AWS_REGION}.amazonaws.com"

                    env.ECR_IMAGE =
                        "${env.ECR_REGISTRY}/${env.ECR_REPOSITORY}"

                    echo "Build image: ${env.ECR_IMAGE}:${env.IMAGE_TAG}"
                }
            }
        }

        // ==========================================
        // 2. GITLEAKS SECRET SCANNING
        // ==========================================

        stage('Gitleaks Secret Scan') {
            steps {
                sh '''
                    gitleaks detect \
                      --source . \
                      --redact \
                      --exit-code 1 \
                      --verbose
                '''
            }
        }

        // ==========================================
        // 3. TRIVY FILESYSTEM SCAN
        // ==========================================

        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    trivy fs \
                      --scanners vuln \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      .
                '''
            }
        }

        // ==========================================
        // 4. TRIVY CONFIGURATION SCAN
        // ==========================================

        stage('Trivy Configuration Scan') {
            steps {
                sh '''
                    trivy config \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      .
                '''
            }
        }

        // ==========================================
        // 5. MAVEN COMPILE
        // ==========================================

        stage('Compile') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        // ==========================================
        // 6. UNIT TESTS
        // ==========================================

        stage('Unit Tests') {
            steps {
                sh 'mvn -B test jacoco:report'
            }

            post {
                always {
                    junit(
                        testResults: 'target/surefire-reports/*.xml',
                        allowEmptyResults: true
                    )
                }
            }
        }

        // ==========================================
        // 7. SONARQUBE SAST ANALYSIS
        // ==========================================

        stage('SonarQube Analysis') {
            steps {
                script {
                    def jdk17 = tool(
                        name: 'jdk-17',
                        type: 'hudson.model.JDK'
                    )

                    withEnv([
                        "JAVA_HOME=${jdk17}",
                        "PATH+JAVA=${jdk17}/bin"
                    ]) {

                        withSonarQubeEnv('sonar') {

                            withCredentials([
                                string(
                                    credentialsId: 'sonar-token',
                                    variable: 'SONAR_TOKEN'
                                )
                            ]) {

                                sh '''
                                    $SCANNER_HOME/bin/sonar-scanner \
                                      -Dsonar.projectKey=$SONAR_PROJECT_KEY \
                                      -Dsonar.projectName=EKART \
                                      -Dsonar.sources=src/main/java \
                                      -Dsonar.tests=src/test/java \
                                      -Dsonar.java.binaries=target/classes \
                                      -Dsonar.java.test.binaries=target/test-classes \
                                      -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml \
                                      -Dsonar.token=$SONAR_TOKEN
                                '''
                            }
                        }
                    }
                }
            }
        }

        // ==========================================
        // 8. SONARQUBE QUALITY GATE
        // ==========================================

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // ==========================================
        // 9. OWASP DEPENDENCY SCANNING
        // ==========================================

        stage('OWASP Dependency Check') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'nvd-api-key',
                        variable: 'NVD_API_KEY'
                    )
                ]) {

                    script {
                        def jdk17 = tool(
                            name: 'jdk-17',
                            type: 'hudson.model.JDK'
                        )

                        withEnv([
                            "JAVA_HOME=${jdk17}",
                            "PATH+JAVA=${jdk17}/bin"
                        ]) {

                            sh '''
                                mvn -B \
                                  org.owasp:dependency-check-maven:13.1.0:check
                            '''
                        }
                    }
                }
            }

            post {
                always {
                    dependencyCheckPublisher(
                        pattern: '**/dependency-check-report.xml'
                    )
                }
            }
        }

        // ==========================================
        // 10. PACKAGE APPLICATION
        // ==========================================

        stage('Build Artifact') {
            steps {
                sh 'mvn -B package -DskipTests'
            }
        }

        // ==========================================
        // 11. UPLOAD ARTIFACT TO NEXUS
        // ==========================================

        stage('Deploy to Nexus') {
            steps {
                withMaven(
                    globalMavenSettingsConfig: 'global-maven',
                    jdk: 'jdk-8',
                    maven: 'maven3',
                    traceability: true
                ) {

                    sh '''
                        test -n "$NEXUS_URL"

                        mvn -B deploy -DskipTests
                    '''
                }
            }
        }

        // ==========================================
        // 12. DOCKER IMAGE BUILD
        // ==========================================

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build --pull \
                      -t ${ECR_IMAGE}:${IMAGE_TAG} \
                      -f docker/Dockerfile .
                '''
            }
        }

        // ==========================================
        // 13. TRIVY CONTAINER IMAGE SCAN
        // ==========================================

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    trivy image \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      ${ECR_IMAGE}:${IMAGE_TAG}
                '''
            }
        }

        // ==========================================
        // 14. ECR IMAGE PUSH
        // ==========================================

        stage('Push Image to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password \
                      --region ${AWS_REGION} |
                    docker login \
                      --username AWS \
                      --password-stdin ${ECR_REGISTRY}

                    docker push ${ECR_IMAGE}:${IMAGE_TAG}
                '''
            }
        }

        // ==========================================
        // 15. EKS AUTHENTICATION
        // ==========================================

        stage('EKS Configuration') {
            steps {
                sh '''
                    aws eks update-kubeconfig \
                      --region ${AWS_REGION} \
                      --name ${EKS_CLUSTER}

                    kubectl get nodes
                '''
            }
        }

        // ==========================================
        // 16. KUBERNETES DEPLOYMENT
        // ==========================================

        stage('Deploy to EKS') {
            steps {
                sh '''
                    kubectl create namespace ${K8S_NAMESPACE} \
                      --dry-run=client -o yaml |
                    kubectl apply -f -

                    envsubst '${ECR_IMAGE} ${IMAGE_TAG}' \
                      < deploymentservice.yml |
                    kubectl apply -f -
                '''
            }
        }

        // ==========================================
        // 17. DEPLOYMENT VERIFICATION
        // ==========================================

        stage('Deployment Verification') {
            steps {
                sh '''
                    kubectl rollout status \
                      deployment/${DEPLOYMENT_NAME} \
                      -n ${K8S_NAMESPACE} \
                      --timeout=180s

                    kubectl get pods -n ${K8S_NAMESPACE}

                    kubectl get services -n ${K8S_NAMESPACE}

                    kubectl get ingress -n ${K8S_NAMESPACE}
                '''
            }
        }
    }

    post {
        success {
            echo 'Ekart deployment completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the failed stage and security reports.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
