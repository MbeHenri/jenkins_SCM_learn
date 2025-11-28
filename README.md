# Jenkins Pipeline CI/CD - Hello World

Ce projet contient un pipeline Jenkins déclaratif qui démontre un flux CI/CD complet.

## Structure du Pipeline

Le pipeline suit les étapes classiques d'une chaîne CI/CD :

### Stages

1. **START** - Initialisation du pipeline
   - Affichage des informations du build
   - Timestamp de démarrage
   - Variables d'environnement

2. **BUILD** - Construction du projet
   - Simulation de la compilation
   - Génération des artefacts

3. **TEST** - Exécution des tests
   - Tests unitaires
   - Tests d'intégration
   - Rapport de couverture de code

4. **DEPLOY** - Déploiement
   - Déploiement sur l'environnement de staging
   - Vérification du déploiement

### Post Actions

Le pipeline inclut toutes les post actions possibles :

- **always** : S'exécute toujours, affiche la durée et nettoie les ressources
- **success** : Notifications de succès par email/Slack
- **failure** : Alertes d'échec et création de ticket
- **unstable** : Avertissements pour builds instables
- **aborted** : Notification d'interruption manuelle
- **changed** : Détection de changement de statut
- **cleanup** : Nettoyage final et archivage

## Configuration Jenkins

### Prérequis

- Jenkins installé et configuré
- Plugin Pipeline installé

### Création du Job

1. Créer un nouveau projet de type "Pipeline"
2. Dans la section "Pipeline", sélectionner "Pipeline script from SCM"
3. Choisir votre SCM (Git, GitHub, etc.)
4. Spécifier le repository et la branche
5. Le Script Path par défaut est `Jenkinsfile`

### Test Local

Pour tester la syntaxe du Jenkinsfile :
```bash
# Installer Jenkins Declarative Linter
curl -X POST -F "jenkinsfile=<Jenkinsfile" http://localhost:8080/pipeline-model-converter/validate
```

## Utilisation

Une fois configuré, le pipeline se lancera automatiquement :
- Sur chaque commit (avec webhook)
- Sur déclenchement manuel
- Via un schedule (cron)

## Personnalisation

Pour adapter ce pipeline à votre projet :

1. Remplacer les `echo` par vos commandes réelles
2. Ajouter vos outils de build (Maven, Gradle, npm, etc.)
3. Configurer vos tests (JUnit, pytest, etc.)
4. Définir votre stratégie de déploiement
5. Configurer les vraies notifications (email SMTP, Slack webhook, etc.)

## Exemple de Résultat

```
Pipeline démarré à: Thu Nov 28 09:00:00 UTC 2025
Workspace: /var/jenkins_home/workspace/mon-pipeline
Job Name: mon-pipeline
Build Number: 42

🔨 BUILD - Compilation du code source...
✅ Build réussi!

🧪 TEST - Exécution des tests...
✅ Tests unitaires: PASSED
✅ Tests d'intégration: PASSED
📊 Couverture de code: 85%

🚀 DEPLOY - Déploiement sur staging...
✅ Déploiement réussi!

✅ Pipeline terminé avec succès!
📧 Notifications envoyées
```

## Licence

Ce projet est un exemple éducatif pour apprendre Jenkins Pipeline.
