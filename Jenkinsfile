pipeline {
agent any
stages {
stage('Checkout') {
steps {
checkout scm
}
}
stage('Check Docker') {
 steps {
        bat '"C:\\Users\\Mulayam Singh\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version'
    }
}
stage('Build Image') {
steps {
        bat '"C:\\Users\\Mulayam Singh\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t hello-web:%BUILD_NUMBER% .'
    }
}
stage('List Image') {
steps {
        bat '"C:\\Users\\Mulayam Singh\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" images hello-web'
    }
}
}
post {
success {
echo 'Docker image built successfully.'
}
failure {
echo 'Pipeline failed. Check the stage logs.'
}
}
}
