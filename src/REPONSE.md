Réponses aux questions — TP JDBC IsepCash
Les messages d'erreur exacts peuvent varier selon la version de MySQL et la configuration de la machine.

Partie 1 — Maven
1. groupId identifie l'organisation ou le groupe du projet. artifactId est le nom du projet. version indique sa version. Ensemble, ils identifient l'artefact Maven.

2. Sous Linux, le fichier se trouve généralement dans ~/.m2/repository/com/mysql/mysql-connector-j/9.1.0/mysql-connector-j-9.1.0.jar.

3. dependency:tree peut montrer des dépendances transitives : ce sont les bibliothèques dont Connector/J a besoin et que Maven télécharge automatiquement.

4. target contient les fichiers générés par Maven : classes compilées et résultats de construction. On ne le pousse pas car il peut être régénéré. .gitignore contient target/.

## Partie 2 — Connexion JDBC

5. Si MySQL est arrêté, la connexion échoue avec une erreur du type « Communications link failure » ou « Connection refused ». Si le mot de passe est faux, MySQL renvoie « Access denied for user ». Recopier le message exact de sa machine.

6. Sans `mysql-connector-j`, le pilote MySQL n'est plus dans le classpath. La connexion échoue généralement avec `No suitable driver`.

7. Un vrai mot de passe publié sur GitHub peut être lu et utilisé par d'autres personnes pour accéder à la base. Il faut garder les secrets privés.
