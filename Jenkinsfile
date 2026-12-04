
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    stages {

        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code from GitHub...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo 'Checking Maven project...'
                bat 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling Java code and running tests...'
                bat 'mvn clean package'
            }

            post {
                always {
                    echo 'Publishing JUnit test results...'
                    junit allowEmptyResults: true,
                          testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Build Artifact') {
            steps {
                echo 'Building Calculator JAR...'
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'

            slackSend(
                channel: '#jenkins-demo',
                color: 'good',
                message: """
                BUILD SUCCESS!

                Project: ${env.JOB_NAME}
                Build Number: #${env.BUILD_NUMBER}
                Status: SUCCESS

                Calculator project built successfully.
                Jenkins URL: ${env.BUILD_URL}
                """
            )
        }

        failure {
            echo 'Pipeline failed!'

            slackSend(
                channel: '#jenkins-demo',
                color: 'danger',
                message: """
                BUILD FAILURE!

                Project: ${env.JOB_NAME}
                Build Number: #${env.BUILD_NUMBER}
                Status: FAILURE

                Check Jenkins Console Output.
                Jenkins URL: ${env.BUILD_URL}
                """
            )
        }

        always {
            echo 'Jenkins Pipeline execution completed.'
        }
    }
}
