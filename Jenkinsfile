pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'mujeeb30/devopsexamapp:latest'
        SCANNER_HOME = tool 'sonar-scanner'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git url: 'https://github.com/mujeeb30/devops-exam-app.git', branch: 'master'
            }
        }

        stage('Trivy File Scan') {
            steps {
                sh 'trivy fs --scanners vuln,misconfig --severity HIGH,CRITICAL .'
            }
        }

        stage('SonarQube Scan') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh '"$SCANNER_HOME/bin/sonar-scanner" -Dsonar.projectKey=exam-app -Dsonar.sources=.'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t "$DOCKER_IMAGE" ./backend'
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh 'trivy image --severity HIGH,CRITICAL "$DOCKER_IMAGE"'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "$DOCKER_IMAGE"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                sh '''
                    docker compose down --remove-orphans || true
                    docker compose up -d --build
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker compose ps
                    curl -fsS -o /dev/null --retry 10 --retry-delay 3 --retry-all-errors http://localhost:5000
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment successful!'
        }
        failure {
            echo 'Pipeline failed. Check the logs above.'
            sh 'docker compose logs --tail=50 || true'
        }
    }
}
