pipeline {

    agent any

    stages {
        stage('Build') {
            steps {
                git url: 'https://gl.avalone-fr.com/anthony/codepostal-jenkins.git', branch: 'master'

                script {
                    docker.build('anthonymasset/codepostal-php:latest', './php')
                    docker.build('anthonymasset/codepostal-mysql:latest', './mysql')
                }
            }
        }

        stage("SonarQube analysis") {
            steps {
                withSonarQubeEnv('sonarqube-local') {
                    sh "${tool 'sonar-scanner'}/bin/sonar-scanner"
                }
            }
        }

        stage("Quality Gate") {
            steps {
                timeout(time: 2, unit: "MINUTES") {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    sh 'docker compose up -d'
                    sh 'sleep 20'
                    sh 'curl -X POST http://localhost:8081/?q=33'
                    sh 'if [ $? -ne 0 ]; then exit 1; fi'
                    sh 'docker compose down -v'
                }
            }
        }

        stage('Push') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'docker-hub') {
                        docker.image('anthonymasset/codepostal-php:latest').push()
                        docker.image('anthonymasset/codepostal-mysql:latest').push()
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    [ -d ~/.ssh ] || mkdir ~/.ssh && chmod 0700 ~/.ssh
                    ssh-keyscan -t rsa,dsa,ed25519 prod >> ~/.ssh/known_hosts
                    ssh root@prod git clone https://gl.avalone-fr.com/anthony/codepostal-jenkins.git
                    ssh root@prod docker compose -f /root/codepostal-jenkins/docker-compose-prod.yml pull
                    ssh root@prod docker compose -f /root/codepostal-jenkins/docker-compose-prod.yml up -d
                    ssh root@prod rm -rf /root/codepostal-jenkins
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout'
        }
    }
}
