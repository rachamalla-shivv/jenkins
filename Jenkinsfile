pipeline {
    agent {
        node {
            label 'agent-01'
        }
    }
    stages {
        stage('Build') {
            steps {
                echo "building"
            }
        }
        stage('Test') {
            steps {
                echo "testing"
            }
        }
        stage('Deploy') {
            steps {
                echo "deploying"
            }
        }
    }

}