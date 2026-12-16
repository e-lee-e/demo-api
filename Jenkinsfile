pipeline {
  agent any

  environment {
    REGISTRY   = 'docker.io'
    IMAGE_NAME = 'theeggy/demo-api'
    // IMAGE_TAG est calculé dans le stage Checkout : <build>-<commit 7 car.>
  }

  options {
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '15'))
    disableConcurrentBuilds()
    skipDefaultCheckout()
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
        script {
          def shortSha = sh(script: 'git rev-parse --short=7 HEAD', returnStdout: true).trim()
          env.IMAGE_TAG = "${env.BUILD_NUMBER}-${shortSha}"
        }
        echo "Image construite : ${IMAGE_NAME}:${IMAGE_TAG}"
      }
    }

    stage('Install & Lint') {
      agent {
        docker {
          image 'node:22-alpine'
          reuseNode true
        }
      }
      environment {
        npm_config_cache = "${env.WORKSPACE}/.npm"
      }
      steps {
        sh 'npm ci'
        sh 'npm run lint'
      }
    }

    stage('Tests') {
      agent {
        docker {
          image 'node:22-alpine'
          reuseNode true
        }
      }
      environment {
        npm_config_cache       = "${env.WORKSPACE}/.npm"
        JEST_JUNIT_OUTPUT_DIR  = 'reports'
        JEST_JUNIT_OUTPUT_NAME = 'junit.xml'
      }
      steps {
        sh 'npm test -- --reporters=default --reporters=jest-junit'
      }
      post {
        always {
          junit 'reports/junit.xml'
        }
      }
    }

    stage('Build image') {
      steps {
        sh 'docker build -t "$IMAGE_NAME:$IMAGE_TAG" .'
      }
    }

    stage('Scan sécurité') {
      steps {
        sh '''
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -v trivy-cache:/root/.cache/ \
            aquasec/trivy:latest image \
            --severity CRITICAL --exit-code 1 --ignore-unfixed --no-progress \
            "$IMAGE_NAME:$IMAGE_TAG"
        '''
      }
    }

    stage('Push') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                          usernameVariable: 'DOCKER_USER',
                                          passwordVariable: 'DOCKER_PASS')]) {
          sh '''
            echo "$DOCKER_PASS" | docker login "$REGISTRY" -u "$DOCKER_USER" --password-stdin
            docker push "$IMAGE_NAME:$IMAGE_TAG"
            docker tag  "$IMAGE_NAME:$IMAGE_TAG" "$IMAGE_NAME:latest"
            docker push "$IMAGE_NAME:latest"
          '''
        }
      }
    }

    stage('Déploiement recette') {
      when { branch 'main' }
      steps {
        sh '''
          docker rm -f demo-api-recette || true
          docker run -d --name demo-api-recette -p 3001:3000 \
            -e APP_VERSION="$IMAGE_TAG" \
            "$IMAGE_NAME:$IMAGE_TAG"
        '''
      }
    }

    stage('Smoke test') {
      when { branch 'main' }
      steps {
        sh '''
          for i in 1 2 3 4 5; do
            if docker exec demo-api-recette wget -qO- http://localhost:3000/health; then
              echo ""
              echo "Smoke test OK (essai $i)"
              exit 0
            fi
            echo "Essai $i échoué, nouvel essai dans 3 s"
            sleep 3
          done
          echo "Smoke test KO après 5 essais"
          exit 1
        '''
      }
    }

    stage('Validation production') {
      when { branch 'main' }
      steps {
        timeout(time: 10, unit: 'MINUTES') {
          input message: "Déployer ${IMAGE_NAME}:${IMAGE_TAG} en production ?", ok: 'Déployer'
        }
        echo "Déploiement en production simulé de ${IMAGE_NAME}:${IMAGE_TAG}"
      }
    }
  }

  post {
    success { echo "Pipeline réussi : ${IMAGE_NAME}:${IMAGE_TAG}" }
    failure { echo 'Pipeline en échec : consulter la Console Output et le stage en rouge' }
    always {
      sh 'docker logout || true'
      cleanWs()
    }
  }
}