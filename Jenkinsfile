pipeline {
    agent any   // Step 1: Use any available Jenkins agent (node)

    stages {

        stage('Checkout') {   // Step 2: First stage - Checkout code
            steps {
                // Step 2.1: Clone the GitHub repository
                git branch: 'main', url: 'https://github.com/your-username/your-repo.git'
            }
        }

        stage('Build') {      // Step 3: Second stage - Run build.sh
            steps {
                // Step 3.1: Ensure build.sh is executable
                sh 'chmod +x build.sh'

                // Step 3.2: Run the build script
                sh './build.sh'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished (success or failure).'
        }
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
