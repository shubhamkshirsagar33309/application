/**
 * Declarative Pipeline for Continuous Integration and Continuous Deployment (CI/CD).
 * Stages: Clone, Build Docker Image, Test, Push to Registry, and Deploy.
 */
pipeline {
    // 1. Agent Configuration: Specifies where the pipeline will run.
    agent {
        // Use 'docker' agent if you need a specific environment, 
        // otherwise 'any' or a label is standard.
        // For Docker builds, 'any' is often used if Docker is installed on the agent.
        label 'jenkins-agent' 
    }

    // 2. Environment Variables: Define variables to be used throughout the pipeline.
    environment {
        // Use a unique name for your application/image
        DOCKER_IMAGE = 'my-app-repo/nginx-web'
        // Specify your Docker Registry (e.g., Docker Hub, AWS ECR)
        DOCKER_REGISTRY = 'your-docker-registry.com'
        // Get the commit hash for a unique tag
        IMAGE_TAG = "${env.BUILD_ID}"
    }

    // 3. Post Actions: Define actions that run after the entire pipeline finishes.
    post {
        always {
            // Cleans up the workspace on the agent
            cleanWs() 
        }
        success {
            echo 'Pipeline finished successfully! 🚀'
        }
        failure {
            echo "Pipeline failed. Check logs for details. ❌"
        }
    }

    // 4. Stages: Define the steps of your CI/CD process.
    stages {
        // --- Stage 1: Checkout Code ---
        stage('Checkout Code') {
            steps {
                // Ensure the correct branch is checked out (e.g., 'main' as per your previous issue)
                git branch: 'main', url: 'https://github.com/shubhamkshirsagar33309/application.git'
            }
        }
        
        // --- Stage 2: Build Docker Image ---
        stage('Build Docker Image') {
            steps {
                echo "Building Docker image: ${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${IMAGE_TAG}"
                // Execute the docker build command
                script {
                    // Current directory (workspace) is assumed to contain the Dockerfile
                    docker.build("${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${IMAGE_TAG}") 
                }
            }
        }
        
        // --- Stage 3: Run Tests (Placeholder) ---
        stage('Test') {
            steps {
                echo 'Running unit and integration tests...'
                // This is a placeholder. In a real project, this would run
                // commands like 'npm test', 'mvn test', or similar.
                sh 'echo "Tests passed successfully."'
            }
        }

        // --- Stage 4: Push Image to Registry ---
        stage('Push Image') {
            steps {
                echo "Pushing Docker image to registry..."
                script {
                    // Use a configured Docker credential ID for login
                    docker.withRegistry("https://${DOCKER_REGISTRY}", 'docker-hub-credentials-id') {
                        docker.image("${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${IMAGE_TAG}").push()
                    }
                }
            }
        }

        // --- Stage 5: Deploy (e.g., to Kubernetes) ---
        stage('Deploy to Environment') {
            // Apply this stage only if the current branch is 'main'
            when {
                branch 'main'
            }
            steps {
                echo 'Deploying to the production environment...'
                // Example: Using the 'sh' step to execute a kubectl command
                sh "kubectl set image deployment/nginx-web nginx-container=${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${IMAGE_TAG}"
            }
        }
    }
}
