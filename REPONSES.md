Réponses aux questions du TP DevOps

A1 — Configuration Git

Git permet de suivre les modifications apportées aux fichiers d'un projet et de conserver un historique des versions.

B1 — Dépôt Git

Un dépôt Git est un espace qui contient les fichiers d'un projet ainsi que l'historique de leurs modifications.

B2 — Fichier .gitignore

Le fichier ".gitignore" permet d'indiquer à Git les fichiers et dossiers qui ne doivent pas être suivis, comme les fichiers temporaires ou les secrets.

C1 — Branches Git

Une branche permet de développer une fonctionnalité séparément sans modifier directement la branche principale. La fusion permet ensuite d'intégrer les modifications.

D1 — Sécurité des secrets

Un secret publié dans un commit reste dangereux même si le fichier est supprimé dans un commit suivant, car il reste présent dans l'historique Git. Il faut révoquer ou renouveler le secret.

E1 — Fonctionnement de GitHub Actions

Le workflow se déclenche lors d'un push sur la branche main ou lors d'une pull request. Les tests sont exécutés sur une machine virtuelle Ubuntu hébergée par GitHub. La durée dépend du projet et du temps d'exécution des étapes.

E2 — Permissions

La permission "contents: read" donne au workflow uniquement le droit de lire le contenu du dépôt. Elle limite les risques liés à des autorisations excessives.

F1 — Analyse de l'échec

La ligne importante est :

"AssertionError: 3 != 5"

Le test "test_haute" échoue parce que la fonction retourne 3 alors que le test attend 5.

La commande "git revert" est préférable à la suppression d'un commit déjà publié, car elle crée un nouveau commit qui annule les modifications sans réécrire l'historique partagé.
