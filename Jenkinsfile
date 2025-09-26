pipeline {
    agent any
    
    environment {
        PROJECT_NAME = 'python-flask-app'
        VERSION = "${env.BUILD_ID}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo '✅ Code checkout completed'
            }
        }
        
        stage('Setup Python') {
            steps {
                script {
                    // Check Python installation
                    sh 'python3 --version || echo "Python3 not installed"'
                    sh 'pip3 --version || echo "pip3 not installed"'
                }
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip3 install -r requirements.txt
                '''
                echo '✅ Dependencies installed'
            }
        }
        
        stage('Run Tests') {
            steps {
                sh '''
                    . venv/bin/activate
                    python3 -m pytest test_app.py -v
                '''
            }
            post {
                always {
                    junit '**/test-reports/*.xml'
                }
            }
        }
        
        stage('Security Scan') {
            steps {
                sh '''
                    . venv/bin/activate
                    pip3 install bandit safety
                    bandit -r app.py
                    safety check -r requirements.txt
                '''
            }
        }
        
        stage('Build') {
            steps {
                sh '''
                    . venv/bin/activate
                    echo "Building application version ${VERSION}"
                    # Create deployment package
                    tar -czf ${PROJECT_NAME}-${VERSION}.tar.gz app.py requirements.txt templates/ test_app.py
                '''
                archiveArtifacts artifacts: "*.tar.gz", fingerprint: true
                echo '✅ Build completed and artifacts archived'
            }
        }
        
        stage('Deploy to Staging') {
            when {
                branch 'develop'
            }
            steps {
                sh '''
                    echo "🚀 Deploying to Staging Environment"
                    echo "Application: ${PROJECT_NAME}"
                    echo "Version: ${VERSION}"
                    # Add your staging deployment commands here
                    # Example: scp, kubectl, docker commands, etc.
                '''
            }
        }
        
        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                input message: 'Deploy to Production?', ok: 'Deploy'
                sh '''
                    echo "🚀 DEPLOYING TO PRODUCTION"
                    echo "Application: ${PROJECT_NAME}"
                    echo "Version: ${VERSION}"
                    # Add your production deployment commands here
                '''
            }
        }
    }
    
    post {
        always {
            echo "🎉 Pipeline execution completed"
            cleanWs()
        }
        success {
            emailext (
                subject: "SUCCESS: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]'",
                body: "The build ${env.BUILD_URL} completed successfully.",
                to: "${env.CHANGE_AUTHOR_EMAIL}"
            )
        }
        failure {
            emailext (
                subject: "FAILED: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]'",
                body: "The build ${env.BUILD_URL} failed.",
                to: "${env.CHANGE_AUTHOR_EMAIL}"
            )
        }
    }
}