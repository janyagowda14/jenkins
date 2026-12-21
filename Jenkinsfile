
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"

        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"

        DOCKER = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo "Verifying Python syntax..."

                bat "\"${PYTHON}\" -m py_compile app.py"
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo "Building Docker image..."

                bat '''
                "%DOCKER%" build -t localhost:5000/student-demo-app:%BUILD_NUMBER% -t localhost:5000/student-demo-app:latest .
                '''
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo "Pushing Docker image..."

                bat '''
                "%DOCKER%" push localhost:5000/student-demo-app:%BUILD_NUMBER%

                "%DOCKER%" push localhost:5000/student-demo-app:latest
                '''
            }
        }

        stage('5. Deploy Container') {
            steps {
                echo "Deploying Flask Application..."

                bat '''
                "%DOCKER%" rm -f student-container 2>NUL

                "%DOCKER%" run -d --name student-container -p 5001:5000 localhost:5000/student-demo-app:latest
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Docker image pushed successfully."
            echo "Flask application deployed successfully."
            echo "Open application at http://localhost:5001"
        }

        failure {
            echo "Pipeline failed! Please check the console output."
        }
    }
}
