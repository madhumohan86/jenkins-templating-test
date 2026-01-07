pipeline {
    agent any
    parameters {
        string(name: 'ENV', defaultValue: 'dev', description: 'Deployment Environment')
        string(name: 'APP_NAME', defaultValue: 'myapp', description: 'App Name')
    }
    stages {
        stage('Build') {
            steps {
                echo "Building ${params.APP_NAME} for ${params.ENV}"
                // Add build commands, e.g., sh 'npm install'
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENV}"
                // Add deploy logic, e.g., to Kubernetes/AWS
            }
        }
    }
}
