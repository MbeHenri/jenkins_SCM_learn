pipeline {
    agent any

    stages {
        stage('START') {
            steps {
                echo '========================================='
                echo '🚀 DÉBUT DU PIPELINE CI/CD'
                echo '========================================='
                echo "Pipeline démarré à: ${new Date()}"
                echo "Workspace: ${WORKSPACE}"
                echo "Job Name: ${JOB_NAME}"
                echo "Build Number: ${BUILD_NUMBER}"
            }
        }

        stage('BUILD') {
            steps {
                echo '========================================='
                echo '🔨 ÉTAPE DE BUILD'
                echo '========================================='
                echo 'Compilation du code source...'
                sleep 2
                echo 'Build réussi!'
            }
        }

        stage('TEST') {
            steps {
                echo '========================================='
                echo '🧪 ÉTAPE DE TEST'
                echo '========================================='
                echo 'Exécution des tests unitaires...'
                sleep 2
                echo 'Tests unitaires: PASSED'
                echo 'Exécution des tests d\'intégration...'
                sleep 1
                echo 'Tests d\'intégration: PASSED'
                echo 'Couverture de code: 85%'
            }
        }

        stage('DEPLOY') {
            steps {
                echo '========================================='
                echo '🚀 ÉTAPE DE DÉPLOIEMENT'
                echo '========================================='
                echo 'Déploiement sur l\'environnement de staging...'
                sleep 2
                echo 'Déploiement réussi!'
                echo 'Application disponible sur: http://staging.example.com'
            }
        }
    }

    post {
        always {
            echo '========================================='
            echo '📋 POST ACTION - ALWAYS'
            echo '========================================='
            echo 'Cette action s\'exécute toujours, quel que soit le résultat'
            echo "Durée totale: ${currentBuild.durationString}"
            echo 'Nettoyage des ressources temporaires...'
        }

        success {
            echo '========================================='
            echo '✅ POST ACTION - SUCCESS'
            echo '========================================='
            echo 'Le pipeline s\'est terminé avec succès!'
            echo 'Envoi de notification de succès...'
            echo '📧 Email envoyé à l\'équipe de développement'
            echo '💬 Message Slack: Pipeline ${BUILD_NUMBER} - SUCCESS'
        }

        failure {
            echo '========================================='
            echo '❌ POST ACTION - FAILURE'
            echo '========================================='
            echo 'Le pipeline a échoué!'
            echo 'Analyse des logs d\'erreur...'
            echo '📧 Email d\'alerte envoyé à l\'équipe'
            echo '🚨 Notification Slack: Pipeline ${BUILD_NUMBER} - FAILED'
            echo 'Création d\'un ticket JIRA pour investigation'
        }

        unstable {
            echo '========================================='
            echo '⚠️  POST ACTION - UNSTABLE'
            echo '========================================='
            echo 'Le pipeline est instable (tests partiellement échoués)'
            echo '📧 Email d\'avertissement envoyé'
            echo '⚠️  Notification Slack: Pipeline ${BUILD_NUMBER} - UNSTABLE'
        }

        aborted {
            echo '========================================='
            echo '🛑 POST ACTION - ABORTED'
            echo '========================================='
            echo 'Le pipeline a été interrompu manuellement'
            echo 'Utilisateur: ${BUILD_USER_ID}'
            echo '📧 Notification d\'interruption envoyée'
        }

        changed {
            echo '========================================='
            echo '🔄 POST ACTION - CHANGED'
            echo '========================================='
            echo 'Le statut du pipeline a changé par rapport au build précédent'
            echo "Statut précédent: ${currentBuild.previousBuild?.result}"
            echo "Statut actuel: ${currentBuild.result}"
        }

        cleanup {
            echo '========================================='
            echo '🧹 POST ACTION - CLEANUP'
            echo '========================================='
            echo 'Nettoyage final du workspace...'
            echo 'Archivage des artefacts...'
            echo 'Libération des ressources...'
            echo 'Pipeline terminé!'
        }
    }
}
