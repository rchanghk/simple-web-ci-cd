pipeline {
    agent any
    
    environment {
        STAGING_SERVER = "staging.example.com"
        PROD_SERVER = "prod.example.com"
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                git branch: 'main', url: 'https://github.com/<your-username>/simple-web-ci-cd.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                // For a static site, this can be skipped or replaced by compression/minification
                sh 'mkdir -p dist && cp index.html styles.css script.js dist/'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                // Example of a simple HTML validation test
                sh '''
                if grep -q "<h1>" index.html; then
                    echo "HTML validation passed!"
                else
                    echo "HTML validation failed!" && exit 1
                fi
                '''
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo "Deploying to staging environment..."
                // Simulate deployment: copy files to staging directory or server
                sh '''
                mkdir -p /tmp/staging
                cp -r dist/* /tmp/staging/
                echo "Deployed to /tmp/staging"
                '''
            }
        }

        stage('Deploy to Production') {
            steps {
                input message: 'Approve deployment to production?'
                echo "Deploying to production..."
                // Simulate production deployment
                sh '''
                mkdir -p /tmp/production
                cp -r dist/* /tmp/production/
                echo "Deployed to /tmp/production"
                '''
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Please check logs.'
        }
    }
}
