
pipeline {

    agent any

    // Tools configured in Jenkins
    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    stages {

        // 1. Checkout source code from GitHub
        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code from GitHub...'
                checkout scm
            }
        }

        // 2. Validate Maven project
        stage('Static Verification') {
            steps {
                echo 'Checking Maven project structure...'
                bat 'mvn validate'
            }
        }

        // 3. Compile and execute test cases
        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling Java code and running test cases...'
                bat 'mvn clean package'
            }

            post {
                always {
                    echo 'Publishing Unit Test results to Jenkins Dashboard...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        // 4. SonarQube Code Analysis
        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube code analysis...'

                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar'
                }

                echo 'SonarQube analysis completed successfully!'
                echo 'View your report at http://localhost:9000'
            }
        }
    }

    post {

        success {
            echo 'SUCCESS: Build, Testing and SonarQube Analysis completed!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check Console Output.'
        }
    }
}
