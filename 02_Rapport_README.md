# Habitudes · 02 — Rapport et instructions de lancement

Erik Mora León · M1 Sciences cognitives · Développement logiciel

Les douze documents Markdown doivent être conservés ensemble pour utiliser les liens. Les commandes de démarrage concernent la version exécutable du projet.

---

<a id="doc-003"></a>

# Habitudes · Suivi des habitudes à partir de l’identité souhaitée

Erik Mora León · M1 Sciences cognitives · Université de Lorraine, IDMC · Développement logiciel · 18 décembre 2026

Le prototype web aide une personne à commencer une habitude par un geste de deux minutes au maximum ou à suivre un comportement à réduire. Le calendrier permet de revenir sur les actions déclarées. Les points d’expérience rendent la progression visible.

**Contribution** — Erik a conduit le recueil des besoins et la conception. Un collègue a pris en charge le développement et les tests avec Codex. L’usage de ChatGPT et de Codex est détaillé dans le journal. Ce dossier regroupe le prototype, la documentation et le plan du questionnaire. Les réponses individuelles et les conversations brutes ne sont pas incluses.

## Ordre de lecture

Les douze dossiers suivent la liste du cours. Les documents rangés dans « Conception_initiale » retracent les choix de départ. Le rapport, les diagrammes SVG, les ADR de la version web et le SQL décrivent le prototype livré. Le journal complet distingue les citations et les reconstitutions. Les dossiers 03 et 04 présentent des copies des sources à examiner. Pour lancer le programme et exécuter les tests, conserver le dossier Habitudes du point 12 intact. Les fichiers de la maquette et du prototype sont indépendants.

## Démonstration

Ouvrir [la maquette interactive](12_Maquette_et_prototype.md#doc-081) dans un navigateur pour découvrir le parcours sans installation. Elle illustre trois écrans avec un exemple fictif. Elle a été reconstituée pour le dossier.

Pour le prototype persistant, installer Docker avec Compose et Make. Depuis le répertoire `12_Maquette_et_prototype/Habitudes/`, exécuter les commandes suivantes. Le premier lancement nécessite le téléchargement des images et des dépendances.

```bash
HABITS_TIME_ZONE=Europe/Paris make run
```

Ouvrir [l’application](http://127.0.0.1:8000/) et [la documentation OpenAPI](http://127.0.0.1:8000/docs). Si le port est occupé, utiliser `make run PORT=8080` et adapter les adresses. Le fuseau initial par défaut est America/Mexico_City. Les paramètres de connexion fournis sont destinés à une démonstration locale.

1. Dans **My identities**, créer une identité puis un objectif.
2. Ajouter une habitude de type **Build** avec un premier geste d’une minute et une fréquence quotidienne sans heure imposée.
3. Activer l’identité et ouvrir **Today**. Utiliser **Log habit** et valider le premier geste.
4. Consulter **Progress** puis **Calendar**. Le premier geste seul vaut 10 XP. Pour **Reduce**, déclarer un résultat quotidien.

Dans un autre terminal, lancer les vérifications, puis arrêter les services. Le volume de données est conservé.

```bash
make test
make test-postgres
make stop
```

## Contrôle des douze éléments du cours

Le journal distingue les échanges cités, les dialogues reconstitués et les expériences pédagogiques. La maquette et les schémas de la version web ont été préparés pour la documentation. Pour cette remise, ChatGPT a réorganisé les fichiers, contrôlé leur correspondance avec le prototype, exporté OpenAPI et relancé les tests locaux. Les résultats de cette dernière exécution figurent dans `docs/tests.txt`.

| Élément | Emplacement et vérification |
|---|---|
| 01 · Traces d’IA | [Journal des décisions](01_Traces_IA.md#doc-002) |
| 02 · Rapport | Ce rapport |
| 03 · Code de la couche métier | [Activité](03_Couche_metier.md#doc-004) et [XP](03_Couche_metier.md#doc-009) |
| 04 · Tests | [Métier](04_Tests.md#doc-014), [HTTP et HTML](04_Tests.md#doc-015), [PostgreSQL](04_Tests.md#doc-013), [résultats](04_Tests.md#doc-016) |
| 05 · User Stories | [14 récits utilisateurs](05_User_Stories.md#doc-018) |
| 06 · Backlog | [MoSCoW](06_Backlog.md#doc-019) et [critères](06_Backlog.md#doc-082) |
| 07 · C4 | [Niveau 1](07_C4_Niveaux_1_et_2.md#doc-020) et [niveau 2](07_C4_Niveaux_1_et_2.md#doc-021) |
| 08 · ADR | [Sept décisions et conséquences](08_ADR.md#doc-024) |
| 09 · Entité-association | [Modèle conceptuel](09_Diagramme_EA.md#doc-028) |
| 10 · Schéma DB | [SQL extrait du dépôt PostgreSQL](10_Schema_SQL.md#doc-029), créé automatiquement au démarrage |
| 11 · API | [Contrat OpenAPI généré par FastAPI](11_Specification_OpenAPI.md#doc-030) |
| 12 · Maquette et prototype | [Source de la maquette](12_Maquette_et_prototype.md#doc-081) et [application web](12_Maquette_et_prototype.md#doc-063) |

## Bilan et limites

Le contrôle du 18 décembre a réussi avec Python 3.12, FastAPI et PostgreSQL 16.2 local. Les 18 tests métier, 7 tests HTTP/HTML et 2 tests d’intégration PostgreSQL ont réussi. Les routes de départ, de progression et de documentation ont répondu en HTTP 200 avec TestClient. Les tests vérifient notamment le rejeu sans doublon, les corrections, l’archivage, la persistance et les écritures concurrentes. L’environnement Docker prévu utilise Python 3.11 et PostgreSQL 17. Sa relance et une démonstration visuelle de bout en bout n’ont pas été réalisées lors de ce contrôle.

Les préférences de rappel sont enregistrées. La livraison de notifications et la synchronisation automatique du navigateur restent à développer. Le serveur accepte le rejeu de saisies. Le profil est local et unique. Les choix de conception s’appuient sur le cadre théorique et les besoins formulés. Erik indique avoir recueilli 33 réponses via Google Forms. La correspondance avec le classeur de simulation est discutée dans le journal. Ce rapport ne tire aucune conclusion statistique de ce classeur. Une étude d’usage reste nécessaire pour évaluer l’effet sur la régularité.
