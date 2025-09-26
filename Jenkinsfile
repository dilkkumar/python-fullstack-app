pipeline {
    agent any
    
    environment {
        PROJECT_NAME = 'python-fullstack-app'
        VERSION = "${env.BUILD_ID}"
        PYTHON_PATH = "${WORKSPACE}/venv/bin/python"
        PIP_PATH = "${WORKSPACE}/venv/bin/pip"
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
                    sh 'python3 --version'
                    sh 'python3 -m pip --version'
                }
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    python3 -m pip install --upgrade pip
                    pip install -r requirements.txt
                '''
                echo '✅ Dependencies installed'
            }
        }
        
        stage('Run Tests') {
            steps {
                sh '''
                    . venv/bin/activate
                    mkdir -p test-reports
                    python3 -m pytest test_app.py -v --junitxml=test-reports/results.xml
                '''
            }
            post {
                always {
                    junit 'test-reports/*.xml'
                }
            }
        }
        
        stage('Security Scan') {
            steps {
                sh '''
                    . venv/bin/activate
                    pip install bandit safety
                    bandit -r app.py -f xml -o test-reports/bandit.xml || true
                    safety check -r requirements.txt --output text > test-reports/safety.txt || true
                '''
            }
        }
        
        stage('Build') {
            steps {
                sh '''
                    . venv/bin/activate
                    echo "Building application version ${VERSION}"
                    # Create deployment package
                    mkdir -p dist
                    tar -czf dist/${PROJECT_NAME}-${VERSION}.tar.gz app.py requirements.txt templates/ test_app.py
                '''
                archiveArtifacts artifacts: "dist/*.tar.gz", fingerprint: true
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
                    # Simulate deployment
                    . venv/bin/activate
                    python3 app.py &
                    sleep 5
                    curl -f http://localhost:5000/health || true
                    pkill -f "python3 app.py" || true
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
                    # Example: scp dist/*.tar.gz user@server:/path/to/deploy/
                '''
            }
        }
    }
    
    post {
        always {
            echo "🎉 Pipeline execution completed for ${PROJECT_NAME} - Build ${VERSION}"
            // Cleanup processes that might be running
            sh 'pkill -f "python3 app.py" || true'
        }
        success {
            echo "✅ Pipeline succeeded!"
            // Basic success notification without email
            sh '''
                echo "Build ${BUILD_NUMBER} completed successfully!"
                echo "Check console output at ${BUILD_URL}"
            '''
        }
        failure {
            echo "❌ Pipeline failed!"
            // Basic failure notification without email
            sh '''
                echo "Build ${BUILD_NUMBER} failed!"
                echo "Check console output at ${BUILD_URL}"
            '''
        }
        cleanup {
            cleanWs()
        }
    }
}
