pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Récupération du code...'
            }
        }
        
        stage('Build') {
            steps {
                echo 'Construction du projet...'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Exécution des tests...'
            }
        }
        
        stage('Deploy') {
            steps {
                echo 'Déploiement...'
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline terminé'
        }
        success {
            echo 'Pipeline réussi !'
        }
        failure {
            echo 'Pipeline échoué !'
        }
    }
}
