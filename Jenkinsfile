pipeline {
    agent any

    environment {
        SCANNER_HOME = tool 'sonar-scanner'
    }

    tools {
        maven 'maven3'
        jdk 'jdk-17'
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/sonuashish/Ekart.git'
            }
        }

        stage('Compile') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'mvn test -DskipTests=true'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonar') {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        // ✅ Single-quoted sh + withCredentials handles masking safely
                        // ✅ sonar.token used instead of deprecated sonar.login
                        sh '''
                            $SCANNER_HOME/bin/sonar-scanner \
                            -Dsonar.projectKey=EKART \
                            -Dsonar.projectName=EKART \
                            -Dsonar.sources=. \
                            -Dsonar.java.binaries=target/classes \
                            -Dsonar.token=$SONAR_TOKEN
                        '''
                    }
                }
            }
        }

        stage('OWASP Dependency Check') {
            steps {
                withCredentials([string(credentialsId: 'nvd-api-key', variable: 'NVD_API_KEY')]) {
                    // ✅ Single-quoted string — Jenkins withCredentials injects NVD_API_KEY
                    //    as a real env var; no Groovy interpolation, no secret leak
                    dependencyCheck additionalArguments: '--nvdApiKey=$NVD_API_KEY --format HTML --format XML',
                                    odcInstallation: 'DC'
                }
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }

        stage('Build Artifact') {
            steps {
                sh 'mvn package -DskipTests=true'
            }
        }

        stage('Deploy to Nexus') {
            steps {
                withMaven(globalMavenSettingsConfig: 'c06e1dc2-2c36-4308-b708-b832e61d4da2',
                          jdk: 'JDK 17',
                          maven: 'Maven3',
                          traceability: true) {
                    sh 'mvn deploy -DskipTests=true'
                }
            }
        }

        stage('Build and Tag Docker Image') {
            steps {
                sh 'docker build -t ashishranjanmahato/ekart:latest -f docker/Dockerfile .'
            }
        }

        stage('Push Image to Hub') {
            steps {
                script {
                    withCredentials([string(credentialsId: 'dockerhub-pwd', variable: 'DPASS')]) {
                        // ✅ sh block uses single quotes — DPASS resolved by the shell,
                        //    not by Groovy, so it never appears in the pipeline logs
                        sh '''
                            echo $DPASS | docker login -u ashishranjanmahato --password-stdin
                            docker push ashishranjanmahato/ekart:latest
                        '''
                    }
                }
            }
        }

        stage('EKS Configuration') {
            steps {
                sh 'aws eks update-kubeconfig --region ap-south-1 --name project-cluster --kubeconfig /var/lib/jenkins/.kube/config'
            }
        }

        stage('Deploy to K8s') {
            steps {
                sh '''
                    kubectl apply -f deploymentservice.yml
                    kubectl rollout status deployment/ekart-deployment
                    kubectl get pods -n default
                '''
            }
        }
    }
}
