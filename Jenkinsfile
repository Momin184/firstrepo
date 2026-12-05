
pipeline {

    agent any

    environment {
        DEPLOY_DIR = '/var/www/html/cloudtech'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading website source code'
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                echo 'Checking website files'

                sh '''
                    test -f index.html
                    test -f style.css
                    test -f script.js

                    echo "All required files found"
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Preparing static website'

                sh '''
                    mkdir -p build

                    cp index.html build/
                    cp style.css build/
                    cp script.js build/

                    if [ -d images ]; then
                        cp -r images build/
                    fi
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website to EC2'

                sh '''
                    sudo mkdir -p "$DEPLOY_DIR"

                    sudo cp -r build/. "$DEPLOY_DIR/"

                    echo "Website deployment completed"
                '''
            }
        }
    }

    post {
        success {
            echo 'Website deployed successfully!'
        }

        failure {
            echo 'Website deployment failed!'
        }
    }
}
