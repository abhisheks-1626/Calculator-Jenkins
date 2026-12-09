groovy
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
        DOCKER_REPO = 'abhisheks-1626/calculator-jenkins'
    }

    stages {

        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo 'Checking Maven project layout rules...'
                bat 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and testing application...'
                bat 'mvn clean package'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Docker Image...'

                bat '''
                    @echo off
                    echo Docker Repository: %DOCKER_REPO%
                    echo Build Number: %BUILD_NUMBER%

                    docker build -t %DOCKER_REPO%:%BUILD_NUMBER% .
                '''
            }
        }

        stage('Docker Image Tag') {
            steps {
                echo 'Tagging Docker Image...'

                bat '''
                    docker tag %DOCKER_REPO%:%BUILD_NUMBER% %DOCKER_REPO%:latest
                '''
            }
        }

        stage('Docker Hub Credential Verification') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off

                        echo Checking Docker Hub authentication...

                        powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"

                        if errorlevel 1 (
                            echo Docker authentication failed!
                            exit /b 1
                        )

                        echo Docker authentication successful!

                        docker logout
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off

                        powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"

                        if errorlevel 1 exit /b 1

                        docker push %DOCKER_REPO%:%BUILD_NUMBER%

                        if errorlevel 1 (
                            docker logout
                            exit /b 1
                        )

                        docker push %DOCKER_REPO%:latest

                        if errorlevel 1 (
                            docker logout
                            exit /b 1
                        )

                        echo Both Docker images pushed successfully!

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build, testing and Docker publishing completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
