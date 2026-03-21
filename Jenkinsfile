pipeline {
    agent any

    environment {
        // Automatically resolve scanner path
        SCANNER_HOME = tool 'sonar-scanner'
        NVD_API_KEY = credentials('nvd-api-key')  // Jenkins secret text credential
    }

    tools {
        maven 'Maven3'
        jdk 'JDK 17'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/sonuashish/Ekart.git'
            }
        }

        stage('Compile') {
            steps {
                sh "mvn clean compile"
            }
        }

        stage('Unit Tests') {
            steps {
                sh "mvn test -DskipTests=true"
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonar') {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        sh """
                        ${env.SCANNER_HOME}/bin/sonar-scanner \
                        -Dsonar.projectKey=EKART \
                        -Dsonar.projectName=EKART \
                        -Dsonar.sources=. \
                        -Dsonar.java.binaries=target/classes \
                        -Dsonar.login=${SONAR_TOKEN}
                        """
                    }
                }
            }
        }

        stage('OWASP Dependency Check') {
            steps {
                  withCredentials([string(credentialsId: 'nvd-api-key', variable: 'NVD_API_KEY')]) {
                    dependencyCheck additionalArguments: "--nvdApiKey=$NVD_API_KEY",
                                    odcInstallation: 'DC'
                    }
                }
            }

        stage('Build Artifact') {
            steps {
                sh "mvn package -DskipTests=true"
            }
        }

        stage('Deploy to Nexus') {
            steps {
                // Ensure the ID 'c06e1dc2-2c36-4308-b708-b832e61d4da2' contains the 
                // <server> credentials for 'maven-snapshots' to fix the 401 error.
                withMaven(globalMavenSettingsConfig: 'c06e1dc2-2c36-4308-b708-b832e61d4da2', 
                          jdk: 'JDK 17', 
                          maven: 'Maven3', 
                          traceability: true) {
                    sh "mvn deploy -DskipTests=true"
                }
            }
        }

        stage('Build and Tag Docker Image') {
            steps {
                sh "docker build -t ashishranjanmahato/ekart:latest -f docker/Dockerfile ."
            }
        }

        stage('Push image to Hub') {
            steps {
            script {
                // Use 'string' instead of 'usernamePassword'
                withCredentials([string(credentialsId: 'dockerhub-pwd', variable: 'DPASS')]) {
                    // Hardcode the username here since the credential only contains the password
                    sh "echo ${DPASS} | docker login -u ashishranjanmahato --password-stdin"
                    sh 'docker push ashishranjanmahato/ekart:latest'
                 }
              }
            }
        }

        stage('EKS Configuration') {
            steps {
                sh 'aws eks update-kubeconfig --region ap-south-1 --name project-cluster'
            }
        }

        stage('Deploy to K8s') {
            steps {
                sh 'kubectl apply -f deploymentservice.yml'
            }
        }
    }
}