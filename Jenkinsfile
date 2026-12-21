

pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"

        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"

        DOCKER = "C:\\Users\\JANYA GOWDA\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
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
        "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t localhost:5000/student-demo-app:%BUILD_NUMBER% -t localhost:5000/student-demo-app:latest .
        '''
    }
}

     stage('4. Push Image to Registry') {
    steps {
        echo "Pushing Docker image..."

        bat '''
        "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/student-demo-app:%BUILD_NUMBER%

        "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/student-demo-app:latest
        '''
    }
}
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }

        failure {
            echo "Pipeline failed! Please check the console output."
        }
    }
}
