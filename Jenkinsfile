pipeline {
  agent any

  triggers {
    githubPush()
  }

  environment {
    MAVEN_REPO = "/var/lib/jenkins/.m2/repository"
    DEPLOY_PATH = "/home/ubuntu/jar/jenkins/deploy"
    REMOTE_IP = credentials('test-server-ip')
    SSH_CRED_ID = "test-server-ssh-key"   
    SSH_USER = "ubuntu"
    APP_NAME = "royawl-eureka-server"
    IMAGE_NAME = "royawl-eureka-server:latest"
    IMAGE_TAR = "royawl-eureka-server.tar"
  }

  stages {
    stage('Production Guard') {
      when {
        anyOf {
          branch 'master'
          expression { env.GIT_BRANCH == 'origin/master' }
          triggeredBy 'UserIdCause'
        }
      }
      stages {
        stage('Prepare') {
          steps {
            checkout scm
          }
        }

        stage('Build') {
          steps {
            
            dir('.') {
              sh 'mvn clean package -DskipTests -Dmaven.repo.local=$MAVEN_REPO'
            }
          }
        }

        stage('Docker Build (on server)') {
          // Jenkins (AWS) is arm64 and the server is x86_64; qemu emulation crashed before,
          // so ship the jar + Dockerfile and build the image natively on the server.
          steps {
            sh "tar -czf ${IMAGE_TAR}.gz Dockerfile target/*.jar"
            sshagent(credentials: ["${env.SSH_CRED_ID}"]) {
              sh "ssh -o StrictHostKeyChecking=no ${SSH_USER}@${REMOTE_IP} 'mkdir -p ${DEPLOY_PATH}'"
              sh "scp -o StrictHostKeyChecking=no ${IMAGE_TAR}.gz ${SSH_USER}@${REMOTE_IP}:${DEPLOY_PATH}/${IMAGE_TAR}.gz"
              sh """
              ssh -T -o StrictHostKeyChecking=no ${SSH_USER}@${REMOTE_IP} << EOF
                  set -e
                  rm -rf /home/ubuntu/build/${APP_NAME} && mkdir -p /home/ubuntu/build/${APP_NAME}
                  tar -xzf ${DEPLOY_PATH}/${IMAGE_TAR}.gz -C /home/ubuntu/build/${APP_NAME}
                  rm -f ${DEPLOY_PATH}/${IMAGE_TAR}.gz
                  docker build -t ${IMAGE_NAME} /home/ubuntu/build/${APP_NAME}
                  docker image prune -f
EOF
              """
            }
            sh "rm -f ${IMAGE_TAR}.gz"
          }
        }

        stage('Execute Deployment') {
          steps {
            sshagent(credentials: ["${env.SSH_CRED_ID}"]) {
            sh """
    ssh -T -o StrictHostKeyChecking=no ${SSH_USER}@${REMOTE_IP} << EOF
        
        # Eureka login: root-only files in /etc/royawl/eureka on the server, put there
        # by hand once (never in Jenkins). Bind-mounted as files - if one is missing,
        # docker would create a directory in its place, so stop here.
        sudo test -s /etc/royawl/eureka/EUREKA_USERNAME && sudo test -s /etc/royawl/eureka/EUREKA_PASSWORD || { echo "Missing /etc/royawl/eureka/EUREKA_*"; exit 1; }

        # Stop and remove existing container if it exists
        docker rm -f ${APP_NAME} || true
        
        # Run the new container
        docker run -d \\
            --name ${APP_NAME} \\
            --memory 768m --memory-swap 768m --restart unless-stopped \\
            --network royawl-bridge \\
            -p 127.0.0.1:8761:8761 \\
            -v /home/ubuntu/documents/royawl:/app/data/royawl \\
            -v /home/ubuntu/config/royawl-eureka-server/log4j2.xml:/config/log4j2.xml \\
            -e LOG4J2_CONFIG=/config/log4j2.xml \\
            -e SPRING_PROFILES_ACTIVE=prod \\
            -e SPRING_OUTPUT_ANSI_ENABLED=NEVER \\
            -e SERVER_PORT=8761 \\
            -v /etc/royawl/eureka/EUREKA_USERNAME:/run/secrets/royawl/EUREKA_USERNAME:ro \\
            -v /etc/royawl/eureka/EUREKA_PASSWORD:/run/secrets/royawl/EUREKA_PASSWORD:ro \\
            ${IMAGE_NAME}
            
EOF
"""
            }
          }
        }
        stage('Health Check') {

          steps {
            script {
              // Health check goes through the public domain (Cloudflare), like real clients: no IP, --resolve or ssh.
              def HEALTH_URL = "https://api.royawl.com/api/system/healthcheck/eureka-server"
              retry(10) {
                sleep 15
                def response = sh(script: "curl -s --max-time 10 ${HEALTH_URL} || echo 'failed'", returnStdout: true).trim()
                if (!response.contains('"success" : true')) {
                  error "App not healthy yet at ${HEALTH_URL}. Check logs on server."
                }
              }
            }
          }
        }
      }
    }
  }

  post {
    failure { echo "Deployment failed!" }
    success { echo "Deployment to Production successful." }
  }
}
