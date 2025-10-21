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
                bat 'git log --oneline -5'  // Changed sh to bat
            }
        }

        stage('2. Compile Project') {
            steps {
                echo '========== Compiling Project =========='
                bat 'mvn clean compile'  // Changed sh to bat
            }
        }

        stage('3. Run Unit Tests') {
            steps {
                echo '========== Running Unit Tests =========='
                bat 'mvn test'  // Changed sh to bat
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
                bat 'mvn package -DskipTests'  // Changed sh to bat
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
                    bat '''mvn sonar:sonar -Dsonar.projectKey=cargotracker -Dsonar.projectName="CargoTracker DevOps TP" -Dsonar.host.url=%SONAR_HOST_URL%'''  // Changed sh to bat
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