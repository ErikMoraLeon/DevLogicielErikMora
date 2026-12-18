# Habitudes

**Erik Mora León · M1 Sciences cognitives · Université de Lorraine, IDMC**  
Développement logiciel · Projet personnel · Année universitaire 2026–2027  
Rapport de projet · 18 décembre 2026

Habitudes est une application web locale qui aide à installer une routine ou à réduire un comportement. Elle relie une identité souhaitée à un objectif, puis à une action assez simple pour être répétée. L’utilisateur peut consigner ce qu’il a fait, corriger une saisie et consulter son historique.

Par exemple, une personne qui souhaite devenir une lectrice régulière peut se fixer l’objectif de lire trois soirs par semaine. Son premier geste consiste à ouvrir un livre et à lire une phrase. Même si elle s’arrête là, elle peut enregistrer cette première étape. Le calendrier permet ensuite de distinguer les jours où elle a commencé, ceux où elle a terminé et ceux où elle n’a rien déclaré.

> **Pour évaluer le projet** — Le présent README correspond au point 02 de la liste du cours. Les documents Markdown permettent de lire le code et les résultats. Pour exécuter l’application, il faut aussi les sources originales du prototype, avec les dossiers `app/` et `tests/`.

## 1. Analyse des besoins

La question de départ est la suivante. Comment aider une personne à commencer une habitude, puis à la reprendre après une interruption, sans confondre une absence de saisie avec un échec déclaré ?

Le projet reprend deux idées de James Clear dans *Atomic Habits* (2018). La première consiste à relier l’action à la personne que l’on souhaite devenir. La seconde consiste à réduire l’effort nécessaire pour commencer. Pour une habitude de type **Build**, le prototype limite ainsi la première étape à deux minutes.

L’analyse a donné lieu à 14 User Stories et à un backlog priorisé selon la méthode MoSCoW. Le questionnaire porte sur les trois derniers mois et comporte des questions de fréquence sur une échelle à cinq modalités, de « Jamais » à « Toujours ».

**Portée des données.** Erik a indiqué avoir recueilli 33 réponses individuelles via Google Forms. Les 33 lignes du classeur disponible correspondent aussi à celles d’un fichier de simulation. En l’absence d’un export distinct permettant d’établir leur origine, les calculs illustrent la méthode d’analyse. Aucune conclusion sur les participants ni sur l’efficacité de l’application n’en est déduite.

## 2. Fonctionnalités du prototype

| Besoin | Fonctionnement observable |
|---|---|
| Donner du sens à une routine | Créer des identités, des objectifs et des habitudes. Une habitude peut contribuer à plusieurs objectifs. |
| Commencer progressivement | Définir les étapes d’une habitude **Build** et enregistrer le premier geste même si la suite reste à faire. |
| Réduire un comportement | Choisir **Reduce** et déclarer le résultat de la journée. |
| Organiser les actions | Choisir une fréquence, consulter **Today** et régler les préférences de rappel. |
| Revenir sur une déclaration | Retrouver la séance dans **Calendar**, corriger la saisie et vérifier son effet sur les points. |
| Suivre sa progression | Consulter les points d’expérience (XP), les niveaux et les mouvements de points dans **Progress**. |
| Mettre une routine de côté | Archiver puis restaurer une branche en conservant son historique. |

Les règles de progression prennent en compte les étapes et la difficulté. Le premier geste rapporte 10 XP selon le barème initial. Lorsqu’une pénalité de 50 % s’applique à ces 10 XP, la perte prévue est de 5 XP. Si le solde disponible est de 2 XP, seuls 2 XP sont retirés. Cette distinction permet d’expliquer le calcul sans créer de solde négatif.

## 3. Lancement local

### Prérequis

Utiliser Docker avec Docker Compose et, pour les commandes abrégées, GNU Make. Sur macOS, démarrer Docker Desktop avant d’ouvrir le terminal. Le premier lancement nécessite une connexion pour télécharger les images et les dépendances.

Dans l’archive structurée par rubrique, ouvrir le dossier `12_Maquette_et_prototype/Habitudes/`. Dans toute autre copie du projet, repérer le dossier qui contient ensemble `compose.yaml`, `Dockerfile`, `Makefile`, `app/` et `tests/`. Exécuter les commandes depuis ce dossier.

```bash
HABITS_TIME_ZONE=Europe/Paris make run
```

Sans Make, la commande équivalente est la suivante.

```bash
HABITS_TIME_ZONE=Europe/Paris docker compose up --build
```

Attendre le démarrage du serveur, puis ouvrir l’une des adresses locales.

| Ressource | Adresse |
|---|---|
| Application | [http://127.0.0.1:8000/](http://127.0.0.1:8000/) |
| Documentation interactive de l’API | [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) |
| Contrat OpenAPI au format JSON | [http://127.0.0.1:8000/openapi.json](http://127.0.0.1:8000/openapi.json) |

Si le port 8000 est déjà occupé, utiliser `HABITS_TIME_ZONE=Europe/Paris make run PORT=8080` et remplacer 8000 par 8080 dans les adresses. Sans réglage explicite, le projet utilise le fuseau horaire `America/Mexico_City`.

Pour arrêter les services depuis un autre terminal ouvert dans le même dossier, exécuter `make stop` ou `docker compose down`. Le volume PostgreSQL `postgres_data` conserve les données entre les lancements.

## 4. Démonstration guidée

Pour observer le premier enregistrement dès aujourd’hui, choisir une fréquence quotidienne sans heure imposée. L’exemple ci-dessous utilise la marche.

1. Dans **My identities**, créer l’identité « Je suis une personne active » et lui associer l’objectif « Marcher régulièrement ».
2. Ajouter une habitude **Build** intitulée « Marcher après le travail ».
3. Définir « Mettre mes chaussures » comme première étape d’une minute, puis ajouter une marche de dix minutes comme seconde étape.
4. Activer l’identité et ouvrir **Today**. Choisir **Log habit** et valider uniquement le premier geste.
5. Ouvrir **Progress** et vérifier le gain de 10 XP. Dans **Calendar**, retrouver la séance du jour.
6. Revenir sur la séance et compléter la seconde étape. Vérifier que la correction porte sur la même séance et que le premier geste n’est pas récompensé deux fois.

La maquette HTML illustre trois écrans avec des données fictives. Elle s’ouvre sans serveur et ne conserve aucune saisie. Seul le prototype connecté à PostgreSQL permet de vérifier la persistance des données.

## 5. Conception et architecture

La conception initiale envisageait une interface de bureau CustomTkinter. La version livrée utilise un navigateur et un serveur Python. Les pages HTML et l’API JSON partagent les mêmes règles métier.

| Composant | Technologies | Responsabilité |
|---|---|---|
| Présentation | HTML, CSS, JavaScript, Jinja2 | Afficher les écrans et transmettre les formulaires. |
| Serveur | Python, FastAPI, Uvicorn | Recevoir les requêtes HTTP, rendre les pages et exposer les routes JSON sous `/api/v1`. |
| Métier | Contrôleurs Python et modèles Pydantic | Vérifier les données, traiter les déclarations, calculer les XP et gérer les archives. |
| Persistance | PostgreSQL, Psycopg 3 | Enregistrer les données du profil et protéger les mises à jour concurrentes. |
| Exécution locale | Docker Compose | Démarrer l’application et la base de données. |

Le diagramme entité-association représente les liens logiques entre identité, objectif, habitude et occurrence. Une occurrence est une séance prévue à une date donnée. Le schéma physique regroupe les données dans la table `habit_profile_records`, avec une clé `profile_id` de type UUID et un document `records` de type JSONB. Les liens métier sont contrôlés par l’application. Lors d’une mise à jour, le dépôt verrouille la ligne du profil dans une transaction.

Un identifiant d’opération permet au serveur de reconnaître une demande déjà traitée. Si une réponse réseau se perd, renvoyer la même demande avec le même identifiant évite de créditer les XP une seconde fois.

## 6. Tests et résultats

Depuis le dossier du prototype, ouvrir un second terminal et lancer les deux suites.

```bash
make test
make test-postgres
```

| Suite | Fichier | Dernier résultat consigné |
|---|---|---:|
| Règles métier | `tests/test_domains.py` | 18 sur 18 |
| Routes HTTP et pages HTML | `tests/test_http.py` | 7 sur 7 |
| Intégration PostgreSQL | `tests/postgres_integration.py` | 2 sur 2 |
| **Total** | | **27 sur 27** |

Les contrôles du 18 décembre 2026 ont été exécutés localement avec Python 3.12.16 et PostgreSQL 16.2. Ils couvrent notamment les corrections de séances, le calcul des XP, l’archivage, le traitement des doublons, la persistance et les écritures concurrentes. La configuration Docker prévoit Python 3.11 et PostgreSQL 17. Cette combinaison reste à vérifier séparément.

## 7. Limites et prochaines étapes

- **Rappels** — L’utilisateur peut enregistrer ses préférences. L’envoi effectif de notifications reste à développer.
- **Hors connexion** — Le serveur sait traiter une opération répétée. Le navigateur doit encore pouvoir conserver automatiquement les saisies hors ligne et les renvoyer à la reconnexion.
- **Profils** — La démonstration utilise un profil local unique. Une diffusion à plusieurs utilisateurs demanderait une gestion des comptes et des droits d’accès.
- **Évaluation** — Les tests vérifient des comportements du logiciel. Une étude d’usage devra déterminer si les utilisateurs comprennent les statuts, savent corriger une séance et reprennent une habitude après une interruption.

## 8. Contributions et utilisation de l’IA

Erik Mora León a conduit l’analyse des besoins, défini les règles fonctionnelles et préparé la conception avec l’aide de ChatGPT. Un collègue a pris en charge le développement et les tests avec Codex. ChatGPT a également aidé à regrouper les livrables, à vérifier les tests locaux et à rédiger ce rapport. Le journal distingue les extraits documentés, les dialogues pédagogiques reconstitués et les expériences réalisées sur des copies du code.

## 9. Index des livrables

Les liens ci-dessous supposent que les douze fichiers Markdown sont placés dans le même dossier. Ce fichier `README.md` occupe la deuxième place.

| Ordre | Document | Contenu |
|---|---|---|
| 01 | [Traces d’IA](01_Traces_IA.md) | Décisions, difficultés, corrections et sources |
| 02 | **README.md** | Rapport, lancement et démonstration |
| 03 | [Couche métier](03_Couche_metier.md) | Contrôleurs et modèles |
| 04 | [Tests](04_Tests.md) | Scénarios, code et résultats |
| 05 | [User Stories](05_User_Stories.md) | Besoins exprimés du point de vue de l’utilisateur |
| 06 | [Backlog](06_Backlog.md) | Priorités MoSCoW et critères d’acceptation |
| 07 | [Diagrammes C4](07_C4_Niveaux_1_et_2.md) | Contexte et conteneurs |
| 08 | [ADR](08_ADR.md) | Décisions d’architecture et conséquences |
| 09 | [Diagramme entité-association](09_Diagramme_EA.md) | Relations entre les objets métier |
| 10 | [Schéma SQL](10_Schema_SQL.md) | Structure physique PostgreSQL |
| 11 | [Spécification OpenAPI](11_Specification_OpenAPI.md) | Routes et modèles de données |
| 12 | [Maquette et prototype](12_Maquette_et_prototype.md) | Parcours illustré et code source |
