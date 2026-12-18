# Habitudes · 08 — Décisions d’architecture (ADR)

Erik Mora León · M1 Sciences cognitives · Développement logiciel

- [`Architecture`](#doc-024)
- [`Conception_initiale/13_Registre_ADR.pdf`](#doc-025)

---

<a id="doc-024"></a>

# Habitudes · Conception du prototype remis

## C4 · Niveau 1

[Contexte du système](07_C4_Niveaux_1_et_2.md#doc-020)

L’utilisateur local crée sa structure personnelle, consigne ses activités puis consulte son historique. Le prototype ne dépend d’aucun prestataire de notification ni de service de compte distant.

## C4 · Niveau 2

[Conteneurs et échanges](07_C4_Niveaux_1_et_2.md#doc-021)

Le navigateur reçoit des pages Jinja2 et envoie les formulaires en HTTP. Le même serveur expose les routes JSON de `/api/v1`. Les deux entrées appellent les mêmes contrôleurs. La base est accessible au serveur par le service interne `db`.

## Diagramme entité-association

[Entités et associations métier](09_Diagramme_EA.md#doc-028)

Le cercle indique zéro, la barre un et la patte d’oie plusieurs. Toutes les entités appartiennent au profil courant. Ce diagramme métier présente les principaux liens. Les associations multiples sont représentées par `IdentityGoal` et `GoalHabit`. Une configuration contient le titre, les étapes et la planification. Une occurrence conserve son contexte et le résultat. Les corrections peuvent produire plusieurs événements XP pour la même occurrence.

Le [schéma SQL physique](10_Schema_SQL.md#doc-029) contient une table. Chaque ligne associe un UUID de profil à un objet JSONB conforme à `ProfileRecords` dans [models.py](03_Couche_metier.md#doc-008). Les liens logiques sont validés par le code. PostgreSQL impose la clé primaire et le type objet. Le [dépôt](03_Couche_metier.md#doc-011) verrouille la ligne avec `FOR UPDATE` pendant la transaction.

## Registre ADR consolidé

Les identifiants ci-dessous concernent cette version de livraison. Les décisions antérieures sont documentées dans le journal IA.

| ADR | Problème et option examinée | Décision appliquée | Conséquence |
|---|---|---|---|
| WEB-01 | Distribuer un client CustomTkinter ou proposer une démo web locale | FastAPI et Jinja2, CSS et JavaScript | Un navigateur suffit côté utilisateur. Le serveur local doit tourner. |
| WEB-02 | Éviter de dupliquer la validation dans les routes HTML et JSON | Contrôleurs métier partagés, modèles Pydantic | Tests directs possibles. Les formulaires peuvent appeler le métier sans requête HTTP interne. |
| DB-01 | Plusieurs tables relationnelles ou un objet par profil | PostgreSQL, Psycopg et agrégat JSONB | Mise à jour atomique simple. Le coût des réécritures et les requêtes transversales seront à réévaluer si les profils grossissent. |
| ACT-01 | Une réponse réseau perdue peut entraîner une double récompense | Conserver la requête et le résultat par UUID | Même contenu rejoué sans effet supplémentaire. Un contenu différent avec le même UUID provoque un conflit. |
| XP-01 | Ne pas décourager une petite réussite | +10 au premier geste, +1 à +5 par étape facultative complète | Les gains supplémentaires dépendent du premier geste. Le barème reste à évaluer avec des utilisateurs. |
| XP-02 | Répartir sans gonfler le solde global | Registre unique, projections et rotation du reste entre identités | Les soldes d’objectifs ne sont pas additionnables. Une correction ajoute un événement. |
| RUN-01 | Éviter une installation manuelle différente par poste | Docker Compose, volume PostgreSQL et Makefile | Démarrage reproductible sous réserve des dépendances et du téléchargement des images. |

## Exemple d’intégration

1. L’écran du jour utilise le contrôleur d’activité. L’API offre aussi `GET /api/v1/today`.
2. Pour une occurrence, la personne choisit une étape. Le formulaire HTML et `POST /api/v1/occurrences/{occurrence_id}/logs` mènent à la logique de saisie.
3. Le contrôleur vérifie l’opération, la date, l’activité du lien et les étapes. Il calcule la différence avec la récompense antérieure.
4. Si la transaction réussit, le dépôt enregistre le profil modifié. Une erreur entraîne l’annulation de la transaction.
5. La personne consulte la progression. Les routes `GET /api/v1/progress` et `GET /api/v1/xp-events` exposent le solde et les événements. Le contrat complet est dans [openapi.json](11_Specification_OpenAPI.md#doc-030).

---

<a id="doc-025"></a>

# Registre ADR

PROJET HABITUDES / M1 SCIENCES COGNITIVES / ERIK MORA  
Version consolidée • 6 décembre 2026

> Document de conception initiale. La rubrique 08 décrit les choix du prototype web.

## Décisions et motifs

| ADR | Décision | Motif / conséquence |
| --- | --- | --- |
| ADR-001 | Architecture modulaire | Séparer UI, métier, persistance pour faciliter les tests |
| ADR-002 | Python | Prototype pédagogique |
| ADR-003 | PostgreSQL | Intégrité relationnelle ; serveur local |
| ADR-004 | Offline-first mobile | Continuité et synchronisation |
| ADR-005 | Registre XP | Source unique et historique |
| ADR-006 | Plus forts restes | Conservation des entiers, rotation des égalités |
| ADR-007 | Barèmes versionnés | Recalcul des niveaux sans réécriture du registre |
| ADR-008 | iOS puis Android | Limiter le périmètre initial |
| ADR-009 | Gains par étape et difficulté | Valoriser les étapes |
| ADR-010 | Pénalité 50 % | Sans dette XP |
| ADR-011 | Quadratique | Progression croissante |
| ADR-012 | Niveaux non plafonnés | Progression continue |
| ADR-013 | CustomTkinter | Interface Python |
| ADR-014 | Psycopg 3 | Connecteur proposé |
| ADR-015 | Archivage | Préserver historique et solde |

## Statut

ADR-014 proposé ; numérotation reconstruite. Les six décisions finales sont explicitement validées. Les alternatives écartées incluent SQLite/MySQL pour le prototype, Tkinter/PySide6, courbes linéaire/exponentielle et pénalités 25/100 %.
