Pipeline CI/CD du projet TicketDesk

1. Schéma du pipeline

Développeur
    |
    v
Commit et Push sur GitHub
    |
    v
GitHub Actions (CI)
    |
    v
Exécution des tests unitaires
    |
    v
Vérification des résultats
    |
    +---- Échec : pipeline rouge
    |
    +---- Succès : pipeline vert
    |
    v
Préparation du déploiement futur
    |
    v
Supervision de l'application

2. Description des étapes

Étape| Description| Automatisée actuellement ?
Commit et Push| Envoyer les modifications sur GitHub| Oui
Lint| Vérifier la qualité du code| Non
Tests unitaires| Vérifier le fonctionnement du code Python| Oui
Build image| Construire une image Docker| Non
Scan sécurité| Rechercher des vulnérabilités| Non
Déploiement staging/prod| Publier l'application| Non
Supervision| Surveiller l'application| Non

3. Outil utilisé

GitHub Actions est utilisé pour automatiser l'exécution des tests unitaires à chaque push sur la branche main et lors des pull requests.

Les autres étapes pourront être automatisées dans les prochaines séances.
