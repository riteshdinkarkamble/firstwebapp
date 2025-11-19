
my-webpage/
├── index.html
├── Dockerfile
└── k8s-deployment.yaml

############################################################################################################################
Docker file
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
########################################################################################

k8s deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: html-webpage
spec:
  replicas: 1
  selector:
    matchLabels:
      app: html-webpage
  template:
    metadata:
      labels:
        app: html-webpage
    spec:
      containers:
      - name: nginx
        image: <dockerhub-username>/html-webpage:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: html-webpage-service
spec:
  selector:
    app: html-webpage
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: NodePort
############################################################################
pipe line

pipeline {
    agent any

    environment {
        IMAGE_NAME = "<dockerhub-username>/html-webpage:latest"
        DOCKERHUB_CREDENTIALS = "dockerhub-id" // Jenkins credentials ID
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/<your-username>/my-webpage.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t $IMAGE_NAME ."
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: "$DOCKERHUB_CREDENTIALS", usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh "echo $PASS | docker login -u $USER --password-stdin"
                }
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                sh "docker push $IMAGE_NAME"
            }
        }

        stage('Deploy to Minikube') {
            steps {
                sh 'kubectl apply -f k8s-deployment.yaml'
            }
        }
    }

    post {
        success {
            echo "Deployment successful! 🎉"
        }
        failure {
            echo "Deployment failed. ❌"
        }
    }
}
