pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9.11'
        jdk 'JDK-17'
    }

    environment {
        SONAR_HOST_URL = 'http://localhost:9000'
    }

    stages {
        stage('1. Clone Repository') {
            steps {
                echo '========== Cloning Repository =========='
                checkout scm
                sh 'git log --oneline -5'
            }
        }

        stage('2. Compile Project') {
            steps {
                echo '========== Compiling Project =========='
                sh 'mvn clean compile'
            }
        }

        stage('3. Run Unit Tests') {
            steps {
                echo '========== Running Unit Tests =========='
                sh 'mvn test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('4. Package Application') {
            steps {
                echo '========== Packaging Application =========='
                sh 'mvn package -DskipTests'
            }
            post {
                success {
                    archiveArtifacts artifacts: '**/target/*.war', fingerprint: true
                }
            }
        }

        stage('5. SonarQube Analysis') {
            steps {
                echo '========== Running SonarQube Analysis =========='
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        mvn sonar:sonar \
                        -Dsonar.projectKey=cargotracker \
                        -Dsonar.projectName='CargoTracker DevOps TP' \
                        -Dsonar.host.url=${SONAR_HOST_URL}
                    '''
                }
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline Étape 2 completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}